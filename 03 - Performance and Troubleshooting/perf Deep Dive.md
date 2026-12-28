# perf Deep Dive

## Concept

`perf` is the kernel's performance counter and tracing interface. It samples CPU, records stack traces, measures hardware events, and can produce flame graphs. It is the right tool when you need to know *where* CPU time is going inside the kernel or a process, not just that the process is busy.

Unlike strace, perf is sampling-based by default and can run with acceptable overhead on production if you keep the rate and duration short.

## Why it matters

- `top` and `pidstat` tell you which process is hot. `perf` tells you which function inside that process or the kernel is hot.
- Off-CPU time (waiting on I/O, locks, or the scheduler) is invisible to a pure on-CPU sample; `perf` can record it with the right events.
- A 10-second `perf record` on a busy host is often enough to stop a multi-hour "is it the app or the kernel?" argument.

## Mental Model

```
perf record -g -F 99 -p PID -- sleep 10
    samples the process (and kernel) at 99 Hz
    captures call stacks (-g)
    writes perf.data

perf report / perf script
    turns the samples into a profile or a flame graph input

Hardware counters (cycles, instructions, cache-misses)
    require the right permissions and a recent enough kernel
```

`perf` needs `CAP_SYS_ADMIN` or `kernel.perf_event_paranoid` set low enough. On many distros the default is 2 (only user-space sampling without kernel stacks unless root).

## Key Commands

```bash
# Short on-CPU sample of one process
perf record -g -F 99 -p <PID> -- sleep 10
perf report --stdio --no-children | head -40

# Whole system, 5 seconds (use carefully)
perf record -g -F 49 -a -- sleep 5

# Summary without writing a file
perf stat -p <PID> -- sleep 10

# Off-CPU (sched) — higher overhead, shorter run
perf record -e sched:sched_stat_sleep,sched:sched_switch -g -p <PID> -- sleep 5

# Check paranoid setting
cat /proc/sys/kernel/perf_event_paranoid
# -1 = almost no restrictions, 0 = kernel, 1 = CPU, 2 = user only (common default)
```

Flame graph workflow (after `perf script`):

```bash
perf script | ./stackcollapse-perf.pl | ./flamegraph.pl > flame.svg
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `perf_event_open` permission denied | `perf_event_paranoid` too high | the sysctl, or run as root |
| No kernel stacks | paranoid=2 or missing `-g` / dwarf | `perf_event_paranoid`, `--call-graph` |
| `perf.data` huge | Long run or high frequency | shorter sleep, lower `-F` |
| Host slows during record | Too high rate on a busy box | drop to 49 Hz or less, shorter window |
| Empty report | Process exited or wrong PID | confirm PID still alive during the sample |
| Missing symbols | Stripped binary or no debuginfo | `perf report` shows addresses; install debuginfo if needed |
| Container cannot use perf | Missing capabilities or seccomp | host perf, or privileged + the right caps |

## Investigation Tips

- Start with a 5–10 second, 49–99 Hz sample on the single hottest PID. That is usually enough.
- `-g` (or `--call-graph dwarf`) is required for useful stacks. Without it you only see the top frame.
- On production, prefer `perf stat` first if you only need a high-level counter summary.
- After you have the flame graph, stop. Do not leave `perf record` running.
- Hardware counter access on VMs is often limited; software events (`cpu-clock`, `task-clock`) still work.
- Correlate with `pidstat -t` or `top -H` so you know whether the hot thread is the one you sampled.

## Related Notes

- [[strace Deep Dive]]
- [[High CPU Runbook]]
- [[Hardware Performance Counters]]
- [[perf and Flame Graphs]]
- [[bcc and eBPF Tools]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A "high CPU" Java process was 40% in a single native method. A 10-second perf sample ended a day of heap-dump arguments.
- I once ran `perf record -a -g -F 999` on a production web tier for two minutes. Softirq latency rose and the load balancer started failing nodes. 49 Hz for 10 seconds would have been fine.
