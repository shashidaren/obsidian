# Lock Contention and lockstat

## Concept

Kernel locks (spinlocks, mutexes, rwsems) serialize access to shared data. Contention means threads spend time waiting for a lock instead of doing work. `lockstat` (and `perf lock`) measures hold times and wait times so you can see which lock is the bottleneck rather than guessing from a high system CPU percentage.

User-space locks (pthread mutex, futex) show up differently — often as high voluntary context switches or as `futex` in strace — and need different tools.

## Why it matters

- A process at 100% system time with low user time is often spinning on a lock or in a softirq, not “the CPU is busy with useful work”.
- Adding more threads or CPUs makes pure lock contention worse. The flame graph gets wider in the lock function and latency goes up.
- Database, filesystem, and networking code paths all have hot locks. Knowing which one (inode, dentry, nf_conntrack, etc.) decides whether you tune, patch, or redesign.
- Blindly raising `nr_open` or thread counts when the real problem is a contended lock just multiplies the waiters.

## Mental Model

```
thread wants lock
    → if free, take it (hold time starts)
    → if taken, wait (spin or sleep)
        → wait time accumulates
    → work under the lock
    → release

lockstat / perf lock
    records acquire/release/contention events
    → report: which lock, how many contentions, avg/max hold and wait
```

Spinlocks burn CPU while waiting (visible in perf as the lock function). Sleeping locks (mutex) show as the task in D or S state with high voluntary switches. Both can be the cause of “high load, low useful CPU”.

## Key Commands

```bash
# Is lockstat available? Needs CONFIG_LOCK_STAT and the lockstat module
ls /proc/lock_stat
modprobe lockstat 2>/dev/null || true

# Snapshot
cat /proc/lock_stat | head -40

# Clear and re-measure under load
echo 0 > /proc/lock_stat
# ... reproduce ...
cat /proc/lock_stat

# Modern alternative — often already usable
perf lock record -a -- sleep 10
perf lock report

# See who is spinning right now
perf top -g -e cycles:k
# look for _raw_spin_lock, mutex_lock, etc.
```

`/proc/lock_stat` columns are version-dependent. Focus on the lock name, contention count, and the hold/wait times rather than memorizing every field.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| High system CPU, flame graph is one lock | Contended kernel lock | `perf top -g`, `/proc/lock_stat` or `perf lock` |
| Many threads in `futex` / high voluntary csw | User-space lock or condvar | `strace -c -p`, `perf sched` |
| Latency rises when you add workers | Lock (or cache line) is the limit | Profile before and after the scale-up |
| `lock_stat` empty or missing | Config not set, or module not loaded | `zcat /proc/config.gz | grep LOCK_STAT` |
| Everything looks fine in lockstat | The wait is off-CPU (IO, network) | PSI, `vmstat` b, iostat |
| Soft lockup messages | A spinlock held too long, or NMI watchdog | `dmesg`, Magic SysRq `l` |

## Investigation Tips

- Start with a short on-CPU profile (`perf top` or `perf record -g -a -- sleep 10`). If a lock function is wide, then dig into lockstat. Do not start with lockstat on a box that is idle or IO-bound.
- Reproduce under the failing load. A quiet snapshot of `/proc/lock_stat` is almost always uninteresting.
- Compare hold time vs wait time. Long hold means the critical section is too big. High wait with short hold means too many contenders.
- User-space vs kernel: if the stacks are in libc `pthread_mutex` or the app’s own lock, the kernel lockstat will not show it. Use the app’s own metrics or a user-space profiler.
- Do not enable lockstat permanently on a production host that is already CPU-bound. The instrumentation has a cost.
- Save the `perf lock` data and the flame graph before you restart anything. The restart clears the evidence.

## Related Notes

- [[perf and Flame Graphs]]
- [[High CPU Runbook]]
- [[strace Deep Dive]]
- [[CPU Scheduling and Load Average]]
- [[Softirqs and NAPI]]
- [[Pressure Stall Information]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A “we need more cores” request was a single `inode_hash_lock` that was 40% of system time under a metadata-heavy workload. Moving the hot files to a different filesystem (or reducing the metadata rate) fixed it; the extra cores would have made the spin worse.
- I spent an hour in `perf lock` on a host that was actually in heavy iowait. The lock numbers were tiny. `vmstat` and PSI would have sent me to the disks in two minutes.
- A soft lockup after a kernel upgrade traced to a new lock ordering in a filesystem. The lockstat numbers were ugly only under the specific parallel create pattern the app used. The ticket needed the reproduction steps, not just “CPU high”.
