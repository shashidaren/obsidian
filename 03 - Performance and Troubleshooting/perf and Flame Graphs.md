# perf and Flame Graphs

## Concept

`perf` is the kernel's profiling and tracing front-end. It samples instruction pointers, records hardware performance counters, and can capture call stacks so you can see *where* CPU time is spent rather than just that a process is busy.

A flame graph turns a stack-trace profile into a visualization: width is time spent in that function (and its callees), order is not chronological. Flat tops are the hot spots. The tool that produces the SVG is usually Brendan Gregg's `flamegraph.pl` (or the Rust `inferno` equivalent).

## Why it matters

- `top` and `pidstat` tell you *which process* is burning CPU. They do not tell you whether it is in a lock, a hash, a regex, or a library you do not control.
- Guessing and adding more cores is how you buy a larger bottleneck. A 10-second `perf record` often ends the guessing.
- Flame graphs survive the meeting. A shared SVG is harder to argue with than a verbal "I think it's the allocator".
- Production databases and latency-sensitive services can be profiled safely if you limit duration, frequency, and who you attach to. Blind high-frequency profiling of a busy database is how you create the incident you were investigating.

## Mental Model

```
perf record -F 99 -g -p PID -- sleep 10
    → samples instruction pointer + user/kernel stack at 99 Hz
    → writes perf.data

perf script | stackcollapse-perf.pl | flamegraph.pl > out.svg
    → one line per sample, collapsed to unique stacks with counts
    → SVG: x = time in that stack, y = stack depth

On-CPU vs off-CPU
    on-CPU: flame graph of what is running
    off-CPU: what threads are blocked on (requires different events or eBPF)
```

Sampling is statistical. A function that appears wide was on-CPU for a large fraction of samples. It is not a call-graph of every invocation.

## Key Commands

```bash
# Quick system-wide sample (10 s, 99 Hz, call graphs)
perf record -F 99 -a -g -- sleep 10

# One process / thread
perf record -F 99 -g -p $(pgrep -n mysqld) -- sleep 15

# Report in the terminal
perf report --stdio --no-children | head -40
perf report -n --stdio   # show sample counts

# Generate flame graph (after installing flamegraph scripts or inferno)
perf script | stackcollapse-perf.pl | flamegraph.pl --title "on-CPU" > flame.svg

# Hardware events (if available and not restricted)
perf stat -e cycles,instructions,cache-misses,branch-misses -p PID sleep 5

# List what you can actually use
perf list
cat /proc/sys/kernel/perf_event_paranoid
```

Common safe defaults: 49 or 99 Hz, 10–30 seconds, `-g` (or `--call-graph dwarf` when frame pointers are missing), never on a production primary database without a maintenance window or a replica.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `perf record` permission denied | `perf_event_paranoid` too high or missing capabilities | `sysctl kernel.perf_event_paranoid`, CAP_PERFMON / CAP_SYS_ADMIN |
| Empty or tiny flame graph | No symbols, stripped binary, or process idle | `file` on binary, debuginfo packages, confirm CPU usage first |
| Missing kernel stacks | No `kernel.kptr_restrict` access or no vmlinux | `sysctl kernel.kptr_restrict`, debug kernel or System.map |
| Huge `perf.data`, host slowed | Frequency too high or duration too long | Lower `-F`, shorter sleep, record to tmpfs |
| Call graph looks flat / broken | No frame pointers, needs dwarf | `--call-graph dwarf` (higher overhead) |
| "It was the JVM" but graph shows kernel | On-CPU in softirq, lock, or page fault | Look at the top frames; cross-check with `perf top` |
| Graph changes every run | Short sample on bursty workload | Longer duration or multiple runs; look for stable wide bars |

## Investigation Tips

- Confirm the process is actually on-CPU before you profile. `perf` of an idle or I/O-bound process produces a boring graph and wastes the incident.
- Start with a short sample on a single PID. System-wide `-a` on a busy host produces a graph that is hard to read and a large `perf.data`.
- Install matching debuginfo or ensure the binary is not fully stripped if you need application symbols. Without them you only see hex and library names.
- On containers, profile from the host with the correct namespace or from inside with the right capabilities. The PID you see in `top` inside the container is not the host PID.
- Off-CPU time (threads waiting) does not appear in a normal on-CPU flame graph. If latency is high and CPU is low, you need a different tool (`perf` with sched events, or eBPF off-CPU tracers).
- Delete `perf.data` when you are done. It can be hundreds of MB and contains stack traces that sometimes include arguments.

## Related Notes

- [[Performance Investigation Framework]]
- [[High CPU Runbook]]
- [[bcc and eBPF Tools]]
- [[ftrace Deep Dive]]
- [[Hardware Performance Counters]]
- [[top Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A Java service was at 400% CPU after a deploy. The flame graph showed 60% of samples in a single regex that the new code called on every request. We reverted the pattern; CPU dropped immediately. `top` had only said "java".
- I once ran `perf record -F 999 -a` on a production database host "just to see". The profiling itself pushed load high enough that the primary started lagging. 99 Hz for 15 seconds on a replica would have been enough.
- Frame-pointer-less binaries produced useless graphs until we switched to `--call-graph dwarf`. The overhead was noticeable; we only did it on a canary.
