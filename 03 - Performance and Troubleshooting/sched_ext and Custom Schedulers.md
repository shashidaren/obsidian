# sched_ext and Custom Schedulers

## Concept

sched_ext is the kernel framework that lets a BPF program implement the CPU scheduler. The default CFS/EEVDF scheduler is replaced (or augmented) by a loadable BPF scheduler for the duration of the program. When the BPF scheduler exits or crashes, the kernel falls back to the built-in scheduler.

It is still relatively new. Production use is limited to environments that have a measured reason to replace the default scheduler and the operational maturity to handle a scheduler that lives in userspace/BPF.

## Why it matters

- Tail latency and fairness under mixed workloads sometimes improve with a purpose-built scheduler (scx_lavd, scx_rusty, scx_layered, etc.).
- A buggy or crashed BPF scheduler falls back; the machine does not hard-lock, but the fallback can still cause a latency spike.
- Debugging “the scheduler is wrong” now includes “which scheduler is loaded?” in addition to the usual CFS knobs.
- Not every latency problem is a scheduler problem. Confirm you are not just seeing steal time, cgroup throttling, or interrupt load first.

## Mental Model

```
sched_ext BPF program loaded
    → replaces pick_next_task / enqueue / dequeue for the CPUs it claims
    → kernel fallback if the program exits, faults, or is unloaded

Tools:
  scx_* binaries (from scx or distro packages)
  bpftool prog list
  /sys/kernel/sched_ext/ (status, enable, etc.)
```

The BPF scheduler can see runqueues, task priorities, and custom hints. It cannot magically fix a host that is overcommitted or whose interrupts are unbalanced.

## Key Commands

```bash
# Is sched_ext available?
grep CONFIG_SCHED_CLASS_EXT /boot/config-$(uname -r) || zgrep CONFIG_SCHED_CLASS_EXT /proc/config.gz

# Currently loaded scheduler (if any)
cat /sys/kernel/sched_ext/root/ops 2>/dev/null || echo "no sched_ext root"
ls /sys/kernel/sched_ext/ 2>/dev/null

# Example: load a simple scheduler (package-dependent)
# scx_simple &
# or
# scx_lavd &

# Inspect BPF programs
bpftool prog list | grep -i sched
bpftool map list

# Fallback / unload
# kill the scx_* process; kernel should return to EEVDF/CFS
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Latency worse after loading a custom scheduler | scheduler not suited to the workload, or bug | unload and compare, `perf sched` |
| Machine becomes unresponsive then recovers | BPF scheduler faulted and fell back | dmesg, journal for sched_ext messages |
| `sched_ext` sysfs missing | kernel built without CONFIG_SCHED_CLASS_EXT | config, kernel version |
| No change in behavior | scheduler did not claim the CPUs, or not loaded | /sys/kernel/sched_ext, bpftool |
| High CPU in the scheduler process itself | inefficient BPF program | `top`, `perf top` on the scx process |

## Investigation Tips

- Baseline with the default scheduler first. Record latency, throughput, and fairness numbers before you load anything.
- Unload the BPF scheduler and re-measure. If the problem disappears, you have a data point; if it does not, the scheduler was not the cause.
- Watch dmesg and the journal for “sched_ext” messages on load, unload, and fault. A silent fallback is still a fallback.
- Combine with [[CPU Scheduling and Load Average]], [[Pressure Stall Information]], and [[Steal Time and Hypervisor Accounting]] before you conclude the scheduler is the problem.
- Custom schedulers are not a substitute for cgroup isolation or proper capacity. An oversubscribed host will still be oversubscribed.

## Related Notes

- [[CPU Scheduling and Load Average]]
- [[Pressure Stall Information]]
- [[cgroups v2 Deep Dive]]
- [[bpftrace]]
- [[eBPF Deep Dive]]
- [[High CPU Runbook]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- We loaded scx_lavd on a latency-sensitive tier because a blog post showed better p99. Our workload was batch-heavy; p99 got worse and a few tasks starved. Unloading restored the previous behavior. The default scheduler was already good enough.
- A development kernel with an experimental scheduler faulted under memory pressure. The fallback was automatic and the machine recovered, but the latency spike was large enough to trip alerts. Treat experimental schedulers as something you can unload quickly.
