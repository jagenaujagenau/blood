# Virtual threads

Status: design, phase 1 in progress (branch `virtual-threads`).

## Why

Blood functions already have no color. `ch.recv()`, `Mutex.with` and `std.sys.Clock.sleep` block
in the same way at every call site, and a helper that waits needs `std.sys.Clock`, not `Tasks`
(see `w3_task` in `bench/scheduler-eval/blood/w3_mixed_blocking.blood`). Bob Nystrom's
[What Color is Your Function?](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/)
argues that this is the property worth keeping, and that Go keeps it by making a blocked call cheap
instead of making it `async`.

Blood keeps the property, but under `PoolTasks` a blocked task still costs an OS thread. The pool
hands the blocked thread's runnable token to another carrier, which means another 8 MiB-reserved
OS thread, up to `Tasks.carrier_limit()` (about 254 on a laptop). `bench/scheduler-eval` shows the
cost: `w3` needs a thread per sleeping task, and `w5` times out because blocked shards hold every
slot.

Virtual threads fix the cost and leave the language alone. This is what Java 21 did with Loom:
the same `Thread` API, a different runtime under it.

## Usage

Nothing changes in task code. A program picks the layer by name:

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
| vthread record | `std/rt/vthread.blood` | One mmap: header, carrier context, own context, guard page, stack (256 KiB reserved, committed on touch) |
| Switch | `std/rt/vthread.blood` | libc `makecontext`/`swapcontext`; no compiler change |
| Carriers | `std/rt/vthread.blood` | `W` OS threads (CPU count), each with a run queue, a timer list and an idle futex word |
| Park hook | `std.rt.park_u32`, `std.rt.park_u32_timeout` | On a vthread, parks the vthread instead of the OS thread |
| Wake hook | `std.rt.wake_one_u32`, `std.rt.wake_all_u32` | Wakes parked vthreads on that address, then OS waiters |
| Sleep hook | `std.sys.Clock.sleep` | On a vthread, a timed park |
| Layer | `std.tasks.VirtualTasks` in `std/tasks.blood` | `OffPoolTasks`' scope, box, join and cancel machinery, with `std.rt.vt_fork` in place of `std.rt.blocking_fork` |

The park and wake wrappers already exist for this purpose. `std/sync/atomic.blood` keeps
`park_u32_raw`, `wake_one_u32_raw` and `wake_all_u32_raw` as "unhooked futex primitives", and every
`std.sync` type, `park_point`, `blocking_wait` and the channel waits go through the hookable
`park_u32` / `wake_*_u32` wrappers.

### Records

A record is one mapping, so a vthread costs one `mmap` and one `mprotect`:

```
0          job words: code, env copy (JOB_INLINE bytes), pay, live, state, home carrier
           queue link, wait link, wait address, timer deadline, pin baselines
           saved task TLS words (the list below)
1024       carrier ucontext_t   (6 KiB: Linux arm64's is 4,560 bytes)
7168       vthread ucontext_t
16384      guard page (16 KiB, PROT_NONE)
32768      stack, growing down from the end
```

### Rules

1. **A started vthread never migrates.** It runs only on its home carrier, the first carrier that
   resumed it. LLVM treats `llvm.threadlocal.address` as `readnone`, so a frame that read a TLS
   address before a park may reuse it after. On the home carrier that address is still right.
   Unstarted vthreads may go to any carrier.
   `shortcut: no work stealing of started vthreads, revisit once the compiler reloads TLS after a suspend point (compiler/bir/suspends.blood already finds them).`
2. **Only the home carrier resumes a vthread.** A waker marks the vthread runnable and pushes it to
   the home queue. The home carrier is busy running the parking vthread until the switch
   completes, so a wake that races the switch cannot run the vthread on two stacks.
3. **A switch saves the task's TLS words and restores the carrier's.** The list is what the
   blocking worker sets around `JobSys.run` (`std/rt/blocking.blood`): `TLS_POOL_RUN_HEAD`,
   `TLS_PENDING_BOX`, `TLS_PENDING_DROP`, `TLS_CANCEL_CELL`, `TLS_CANCEL_HUB`, `TLS_MASK_DEPTH`,
   `TLS_CONT_STATE`, `TLS_JOB_ID`, `TLS_POOL_ROOT_TAG`, `TLS_CANCEL_WAIT`, plus
   `STATE_ACTIVE_SCOPE`.
4. **A vthread that cannot switch safely pins its carrier.** The park falls through to the OS
   futex, exactly as today. It pins when it holds a `Mutex` (`TLS_HELD_MUTEX`), is inside an
   `@export` frame it entered itself (`TLS_EXPORT_DEPTH` above its baseline), or has live arena
   memory (`STATE_ARENA_WM` above its baseline). Loom pins on `synchronized` and native frames for
   the same reasons.
5. **Park and wake follow futex rules.** A park registers in a bucket of the wait table under the
   bucket lock, bumps the global waiter count (`SeqCst`), then re-reads the word and returns at
   once if it changed. A wake issues a `SeqCst` fence and reads the waiter count before it looks
   at a bucket. A spurious return is allowed, as with a futex.
   A pinned park blocks every vthread homed on that carrier until it returns. `m.with { ch.recv() }`
   deadlocks if the sender is homed on the same carrier. Loom has the same hazard with
   `synchronized`.
6. **Blocking system calls pin the carrier.** File and socket calls keep their carrier, as under
   `PoolTasks` without a handoff.
   `shortcut: no carrier handoff on a blocking syscall, add one through enter_blocking when a benchmark shows a starved carrier.`

### Join and scope exit

`VirtualTasks` tags task ids with `TASK_ID_SCHED_BLOCKING`, so `Task.join` and scope exit go
through `blocking_wait`, and a finished vthread reports through `blocking_done` or
`blocking_done_trap`. `blocking_wait` parks with `park_point`, which reaches the hooked
`park_u32`. A joiner on a vthread parks its vthread, and a joiner on the main thread parks the OS
thread. Nothing in the scope, box or cancel code changes.

## Alternatives

| Design | Why not now |
|---|---|
| Retrofit `PoolTasks` so every job runs on a vthread | The pool's token lending, helping joins and 12k lines of `std/rt/sync.blood` assume a job runs to completion on its thread. A separate layer measures the idea first. If it wins on `bench/scheduler-eval`, it replaces `PoolTasks` and the pool is deleted (one canonical scheduler). |
| Stackless continuations (`compiler/bir/suspends.blood`, `WAIT_BACKEND_CONT`) | The suspend inference exists; the lowering does not. It is compiler work on every backend and on the BIR VM. Stackful vthreads need none, and can later switch to it where it lands. |
| A compiler intrinsic for the switch (inline asm, about 5 ns) | `std` must build with the pinned release compiler, so a new intrinsic waits a release. `swapcontext` costs about 450 ns per switch on an M-series Mac, because it saves the signal mask with a system call. An OS thread park and wake costs more. `shortcut: swapcontext switch, replace with an intrinsic once a release carries one.` |
| Per-vthread arena | Arena memory exists only inside `provide { std.mem.Arena }` blocks, so pinning there (rule 4) is rare. |

## Phases

1. Stack switch: `vt_new`, `vt_resume`, `vt_suspend`. Done; `std/rt/vthread_tests.blood`.
2. Carriers, run queues, park, wake and sleep hooks, `vt_fork`, and the `VirtualTasks` layer.
   Tests: many blocked vthreads on channels, sleeps that overlap on few carriers, joins from a
   vthread and from the main thread, nested scopes, cancel waking a parked `recv`, and a `Mutex`
   held across a park (pinned).
3. A `blood-virtual` variant in `bench/scheduler-eval` for `w3`, `w4`, `w5` and `w8`, measured
   against `blood-pool` and Go.
4. Linux (arm64 and x86-64 under Docker) layout check and tests.
