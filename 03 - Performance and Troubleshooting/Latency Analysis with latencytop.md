# Latency Analysis with latencytop

## Concept

latencytop is a tool that shows what is causing latency in the system by tracking scheduler delays, I/O waits, and other stalls. It uses kernel tracepoints to attribute time spent waiting.

It is useful when load average is high but CPU is not saturated, or when applications feel slow without obvious resource exhaustion.

## Why it matters

- High load with low CPU often means processes are waiting; latencytop names the wait.
- It distinguishes between I/O, locks, and other delays better than `vmstat` alone.
- Helps prioritize which subsystem to investigate next during an incident.
- Complements `perf` and `strace` by giving a system-wide view of latency sources.

## Mental Model

```
kernel tracks delay reasons (scheduler, block, etc.)
    → latencytop aggregates per-process or global
         → shows percentage of time spent in each cause

Causes: scheduler delay, block I/O, page fault, etc.
```

It requires the kernel latency accounting to be enabled (usually default on modern kernels).

## Key Commands

```bash
# Install
sudo dnf install latencytop   # or apt

# Run interactively
sudo latencytop

# One-shot or scripted
sudo latencytop -d 10 -o /tmp/latency.txt
```

Look at the top processes and the reasons for their latency.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| No output or empty | Kernel config missing CONFIG_LATENCYTOP | `zgrep LATENCYTOP /proc/config.gz` |
| High "scheduler delay" | CPU contention or affinity | [[CPU Isolation and Affinity]], `taskset` |
| High "block I/O" | Storage slow | [[iostat Deep Dive]] |
| Only shows for some processes | Running as non-root or filtered | Run as root |
| High CPU in latencytop | Too many events | Shorter duration |

## Investigation Tips

- Run it during the incident for a short window, not continuously.
- Cross-check with `perf sched` or `pidstat -w` for scheduler delays.
- If it shows high page fault latency, look at memory pressure and THP.
- Combine with `strace -T` on the specific process for syscall-level waits.
- On VMs, distinguish guest latency from hypervisor steal.

## Related Notes

- [[Performance Investigation Framework]]
- [[High Load Low CPU]]
- [[vmstat Deep Dive]]
- [[iostat Deep Dive]]
- [[strace Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- latencytop quickly showed that a "slow database" was mostly waiting on scheduler delays due to noisy neighbors on the same CPU cores. Isolating the CPUs fixed it.
- I once ignored high block I/O latency because `iostat` util was low; latencytop made the queueing obvious.
