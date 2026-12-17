# Hardware Performance Counters

## Concept

Hardware performance counters (PMUs) count CPU events such as cycles, instructions retired, cache misses, and branch mispredictions. `perf stat` reads them. They answer “how efficiently is this CPU executing?” rather than “which function is on-CPU?”

They are free once the CPU supports them. They do not require sampling stacks.

## Why it matters

- A process at 100% CPU with a high IPC (instructions per cycle) is compute-bound. A low IPC with high cache misses is memory-bound. The fix is different.
- Front-end stalls vs back-end stalls tell you whether the problem is instruction fetch or data.
- They are the quickest way to decide whether a “high CPU” incident needs a flame graph or a memory/NUMA investigation.
- Containers and VMs can often still read a subset of counters even when full `perf record` is blocked.

## Mental Model

```
CPU PMU
  → fixed counters (cycles, instructions)
  → programmable counters (cache-misses, branch-misses, …)

perf stat
  → reads the counters over an interval
  → prints ratios (IPC, branch miss rate, cache miss rate)

High IPC + high cycles  = CPU-bound, look at code
Low IPC + high cache-misses = memory hierarchy, look at NUMA / working set
High branch-misses = unpredictable control flow
```

`kernel.perf_event_paranoid` still gates access. On many systems a normal user can run `perf stat` on their own processes.

## Key Commands

```bash
# Quick system-wide view
perf stat -a -- sleep 5

# One process
perf stat -p <PID> -- sleep 5

# More useful events
perf stat -e cycles,instructions,cache-misses,cache-references,branch-misses -p <PID> -- sleep 5

# Per-core (when you suspect imbalance)
perf stat -A -e cycles,instructions -a -- sleep 5

# List what this CPU actually supports
perf list | grep -E 'cache|branch|frontend|backend'
```

IPC ≈ instructions / cycles. Values above ~1.5 on modern cores are healthy for integer work; below ~0.5 usually means the CPU is waiting on memory or a lock.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `perf stat` permission denied | paranoid setting or container restriction | `sysctl kernel.perf_event_paranoid` |
| All zeros or `<not supported>` | Event not available on this CPU or in this VM | `perf list`, try basic cycles,instructions |
| Very low IPC during high CPU | Memory stalls, NUMA, or lock contention | cache-misses, [[NUMA and Memory Affinity]] |
| High branch-misses | Random data or interpreter | Flame graph or runtime profiler |
| Counters differ wildly across cores | Affinity, interrupt imbalance, or stolen time | `perf stat -A`, [[Steal Time and Hypervisor Accounting]] |
| Works on host, fails in container | perf_event not delegated | Run from host PID namespace |

## Investigation Tips

- Start with `perf stat` before `perf record`. Five seconds of counters often tells you whether a flame graph will be useful.
- IPC is the single most useful number. Record it in the ticket.
- Cache-miss rate = cache-misses / cache-references. High rates plus low IPC point at working-set or NUMA problems, not “the code is slow”.
- In VMs the counters may be virtualized or limited. Compare against the host if the numbers look impossible.
- Do not leave `perf stat -a` running for hours; it is cheap but the output is noisy. Short samples are enough.

## Related Notes

- [[perf and Flame Graphs]]
- [[NUMA and Memory Affinity]]
- [[CPU C-States and Latency]]
- [[High CPU Runbook]]
- [[Steal Time and Hypervisor Accounting]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A “CPU-bound” Java process had IPC of 0.3 and a high L3 miss rate. The flame graph was mostly GC and allocator. Fixing object churn dropped CPU more than any code change in the hot path.
- On a VM, `perf stat` showed cycles but no cache events. The host could see the real cache-miss rate. The guest numbers were lying by omission.
