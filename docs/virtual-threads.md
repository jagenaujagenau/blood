# Virtual threads

Status: phases 1 and 2 implemented on macOS arm64 (branch `virtual-threads`); phases 3 and 4 open.

## Why

Blood functions already have no color. `ch.recv()`, `Mutex.with` and `std.sys.Clock.sleep` block
in the same way at every call site, and a helper that waits needs `std.sys.Clock`, not `Tasks`
(see `w3_task` in `bench/scheduler-eval/blood/w3_mixed_blocking.blood`).
[What Color is Your Function?](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/)
argues for keeping that, as Go does by making a blocked call cheap.

Blood keeps the property, but under `PoolTasks` a blocked task still costs an OS thread: the pool
hands its runnable token to another 8 MiB-reserved OS thread, up to `Tasks.carrier_limit()`.
`bench/scheduler-eval` shows the cost: `w3` needs a thread per sleeping task, and `w5` times out:
blocked shards hold every slot.

Virtual threads fix the cost and leave the language alone, as Java 21's Loom did.

## Usage

Task code does not change. A program picks the layer by name:

```rust
pub fn main() -> u8 {
    provide { std.tasks.VirtualTasks } {
        scope {
            for i in 0..100_000 {
                fork { serve_one(i) }        // a vthread, not an OS thread
            }
        }
    }
    0
}

fn serve_one(i: u64) needs { std.sys.Clock } {
    std.sys.Clock.sleep(std.time.millis(10))  // parks the vthread; the carrier runs others
}
```

## Shape

| Piece | Where | What it does |
|---|---|---|
| vthread record | `std/rt/vthread.blood` | One mmap: header, saved registers, start context, guard page, stack (256 KiB reserved, committed on touch) |
| Switch | `std/rt/vthread.blood` | libc `makecontext` to start, `_setjmp`/`_longjmp` to switch; no compiler change |
| Carriers | `std/rt/vthread.blood` | `W` OS threads (CPU count, at most 64), each with a run queue, a timer list and an idle futex word |
| Wait table | `std/rt/vthread.blood` | 1,024 buckets of parked vthreads keyed by futex address, on one page at `ROOT_VT_PAGE` |
| Park hook | `std.rt.park_u32`, `std.rt.park_u32_timeout` | On a vthread, parks the vthread instead of the OS thread |
| Wake hook | `std.rt.wake_one_u32`, `std.rt.wake_all_u32` | Wakes parked vthreads on that address, then OS waiters when any are counted there |
| Sleep hook | `std.sys.Clock.sleep` | On a vthread, a timed park |
| Layer | `std.tasks.VirtualTasks` in `std/tasks.blood` | `OffPoolTasks`' scope, box, join and cancel machinery, with `std.rt.vt_fork` in place of `std.rt.blocking_fork` |

`std/sync/atomic.blood` keeps `park_u32_raw`, `wake_one_u32_raw` and `wake_all_u32_raw` as the
unhooked futex primitives. Every `std.sync` type, `park_point`, `blocking_wait` and the channel
waits go through the hookable `park_u32` / `wake_*_u32` wrappers.

The hooks do not call the vthread runtime directly. They leave a request in `RtTls` words and
call `std.rt.enter_blocking`, which calls the hook stored on the `ROOT_VT_PAGE` page. The compiler
treats `enter_blocking` as a runtime boundary, so a package with `caps: []` can still lock
a `Mutex` or provide `Tasks.Deterministic`, pure tests stay on VM fibers, and a binary that never
forks a vthread does not link the runtime. A direct call failed all three (measured:
`std/tasks_tests.blood` refused `Tasks.Deterministic` for lack of `.Scheduler`).
`shortcut: requests ride enter_blocking, give them their own RT_PROCESS_BOUNDARIES entry once a release carries one.`

Outside a vthread the park hook costs one thread-local load. The wake hook costs one load until
the first vthread is forked, and a `SeqCst` fence plus the waiter counts after that.

### Records

A record is one mapping, so a new one costs one `mmap` and one `mprotect`:

```
0          job words: code, env, live, state, home carrier
           queue link, wait links, wait address, timer deadline and links, pin baselines
           saved task TLS words (the list below)
1024       carrier jmp_buf, vthread jmp_buf (512 bytes each)
7168       start ucontext_t     (6 KiB: Linux arm64's is 4,560 bytes)
16384      guard page (16 KiB, PROT_NONE)
32768      stack, growing down from below the env area at the end
```

One state word per record, moved only by CAS, says who owns the vthread: `New`, `Runnable`,
`Running`, `Parked`, `Done`. A waker, a timer and the parker's own re-read all race for a parked
vthread with a CAS out of `Parked`, so it is queued once.

A carrier keeps up to 64 finished records for the jobs it starts next (no system call, warm
pages) and unmaps the rest.

### Placement

`vt_fork` pushes a job, unstarted, onto the inbox of the forker's carrier (the first one for a
thread that is not a vthread) with one CAS. The carrier that starts it gives it a record and keeps it (rule 1). An idle
carrier takes unstarted jobs only: half of those behind a running vthread, or a lone one after
that run has lasted 100 us, so a pair that talks over a channel shares a carrier and trades the
thread by handoff (rule 2). A carrier that hosts a vthread offers a burst (three forked jobs
or more) to empty carriers for 100 us: two vthreads that both want to run would share it for
good. An idle carrier naps 100 us and looks again before it sleeps. Nobody wakes a thief while
one naps, and at most half as many carriers look for jobs as are awake.

### Rules

1. **A vthread never migrates.** It runs only on the carrier that started it. LLVM treats `llvm.threadlocal.address` as `readnone`, so a frame that read a TLS
   address before a park may reuse it after. On the home carrier that address is still right.
   `shortcut: no work stealing of started vthreads, revisit once the compiler reloads TLS after a suspend point (compiler/bir/suspends.blood already finds them).`
2. **Only the home carrier's thread resumes a vthread.** A waker marks the vthread runnable and
   pushes it to the home queue (a sibling on that carrier: to a list only that thread touches).
   That thread is busy with the parking vthread until the switch completes, so a
   wake that races the switch cannot run the vthread on two stacks. A park switches straight to
   the next runnable sibling when the carrier would pick it anyway (no job, queued wake or timer
   waits there): 203 to 130 ns a `w4` pingpong round trip.
3. **A switch saves the task's TLS words and restores the carrier's.** The list (`vt_tls_exchange`) is
   what the blocking worker sets around `JobSys.run` (`std/rt/blocking.blood`), plus
   `STATE_ACTIVE_SCOPE`, and `TLS_STACK_LO`/`TLS_STACK_HI` preset to the vthread's own stack so
   a backtrace walks it. Per-thread `@budget` cells are not in the list.
4. **A vthread that cannot switch safely pins its carrier.** The park falls through to the OS
   futex. It pins when it is inside an `@export` frame it entered itself
   (`TLS_EXPORT_DEPTH` above its baseline, or a `Mutex` linked there in `TLS_HELD_MUTEX`), or has
   live arena memory (`STATE_ARENA_WM` above its baseline). `std.rt.vt_pinned_parks()` counts these parks.

   Holding a `Mutex` does not pin. `TLS_HELD_MUTEX` is linked only inside `@export` frames, so a
   pin on it missed an ordinary held `Mutex`, and a sibling on the carrier trapped as a
   same-thread deadlock (measured). A `std.sync` lock taken on a vthread is owned by the vthread
   record, not the OS thread, so a sibling that wants it parks behind the holder. The runtime's
   own locks keep the OS thread as owner and always park it.
5. **Park and wake follow futex rules.** A park registers in a bucket of the wait table under the
   bucket lock, bumps the global waiter count (`SeqCst`), then re-reads the word and returns at
   once if it changed. A wake issues a `SeqCst` fence and reads the waiter count before it looks
   at a bucket. A spurious return is allowed.
   `wake_one` wakes a parked vthread if there is one, else an OS waiter. `wake_all` wakes both.
   An OS futex wait counts itself per table slot, so a wake with no OS waiter skips the system
   call. With two or more carriers a vthread spins briefly for a channel peer before it parks,
   unless its own carrier has work queued.
   A timed park also sits on its carrier's timer list. An idle carrier spins briefly, then sleeps
   three quarters of the way to the nearest deadline at a time: macOS ends a timed wait 15% to
   26% late (1 ms sleep: 237 us before, 15 us now).
   A pinned park blocks every vthread homed on that carrier until it returns. Inside an `@export`
   frame or an arena block, a `recv` deadlocks if the sender is homed on the same carrier.
6. **Blocking system calls pin the carrier.** File and socket calls keep their carrier, as under
   `PoolTasks` without a handoff.
   `shortcut: no carrier handoff on a blocking syscall, add one through enter_blocking when a benchmark shows a starved carrier.`

### Join and scope exit

`VirtualTasks` tags task ids with `TASK_ID_SCHED_BLOCKING`, so `Task.join` and scope exit go
through `blocking_wait`, and a finished vthread reports through `blocking_done` or
`blocking_done_trap`. `blocking_wait` parks with `park_point`, which reaches the hooked
`park_u32`. A joiner on a vthread parks its vthread, and a joiner on the main thread parks the OS
thread. Nothing in the scope, box or cancel code changes.

### Limits and fallbacks

- Windows and Wasm have no vthreads. `VirtualTasks` behaves like `OffPoolTasks` there, and also
  when a record or the first carrier cannot be created. Under the BIR VM it runs forks as VM
  fibers, like `Tasks.Deterministic`.
- `Tasks.width()` and `Tasks.carrier_limit()` are the carrier count. The vthread count is bounded
  by memory and, on Linux, by `vm.max_map_count` (two mappings per vthread).
- `shortcut: carriers never retire and are not charged to the shared OS-thread budget, fix both when a program needs to shut the runtime down or runs it beside a full PoolTasks pool.`
- A trap in a vthread job reports like a trap in a blocking-pool job. An `@export` frame entered
  on a vthread in a `Library` build keeps its jump frame on the vthread stack, which is untested.

## Alternatives

| Design | Why not now |
|---|---|
| Retrofit `PoolTasks` so every job runs on a vthread | The pool's token lending, helping joins and 12k lines of `std/rt/sync.blood` assume a job runs to completion on its thread. A separate layer measures the idea first; if it wins, it replaces the pool. |
| Stackless continuations (`compiler/bir/suspends.blood`, `WAIT_BACKEND_CONT`) | The suspend inference exists; the lowering does not. It is compiler work on every backend and the BIR VM. |
| A compiler intrinsic for the switch (inline asm, about 5 ns) | `std` must build with the pinned release compiler, so a new intrinsic waits a release. `_setjmp`/`_longjmp` save registers only; `swapcontext` also saved the signal mask, four system calls a switch on macOS. `shortcut: libc setjmp switch, replace with an intrinsic once a release carries one.` |
| Per-vthread arena | Arena memory exists only inside `provide { std.mem.Arena }` blocks, so pinning there (rule 4) is rare. |

## Phases

1. Stack switch: `vt_new`, `vt_resume`, `vt_suspend`. Done; `std/rt/vthread_tests.blood`.
2. Carriers, run queues, park, wake and sleep hooks, `vt_fork`, and the `VirtualTasks` layer.
   Done; `std/tasks_virtual_tests.blood`, `std/rt/vthread_tests.blood`.
3. A `blood-virtual` variant in `bench/scheduler-eval` for `w3`, `w4`, `w5` and `w8`, measured
   against `blood-pool` and Go.
4. Linux (arm64 and x86-64 under Docker) layout check and tests.
