# Memory Management

## Concept

Linux manages memory as pages. Applications see virtual address spaces; the kernel maps those to physical pages (or to swap, or to nothing yet). The page cache holds file data and metadata. Anonymous memory is process heap/stack that has no file backing. Reclaim is the kernel deciding what to throw out when free memory gets low.

`MemAvailable` in `/proc/meminfo` is the number you actually want. `MemFree` is almost useless on a modern system because the kernel deliberately uses free RAM for cache.

## Why it matters

- Operators who watch `MemFree` and panic when it is low waste time and sometimes add swap that only adds latency.
- The OOM killer is the last resort. By the time it runs, latency has already been bad and something is about to die.
- Databases, JVMs, and page cache all compete for the same RAM. Without a mental model of what is reclaimable you will tune the wrong knob.
- A host that is reclaiming while an application is allocating is the difference between "the box has 64 GB" and "the box is slow".

## Mental Model

```
Virtual address space (per process)
    → page tables
    → physical pages or swap or not-yet-faulted

RAM consumers
    page cache (file-backed, usually easy to reclaim)
    anonymous (process memory, harder; may go to swap)
    slab / kernel (some reclaimable, some not)
    huge pages (often pinned)

Pressure
    free + reclaimable cache drops
    → kswapd wakes
    → direct reclaim (the allocating task waits)
    → OOM if still not enough
```

`MemAvailable` already estimates how much can be freed without pushing the system into heavy reclaim.

## Key Commands

```bash
free -h
awk '/MemTotal|MemFree|MemAvailable|Buffers|Cached|Swap|Dirty|Writeback|AnonPages|Slab|SReclaimable/ {print}' /proc/meminfo

# Per-process
ps -eo pid,user,rss,vsz,comm --sort=-rss | head -15
smem -rs rss 2>/dev/null | head   # better accounting if installed

# Reclaim activity
vmstat 1 5          # si/so columns
sar -B 1 5          # pgscan, pgsteal
cat /proc/pressure/memory

# What is the cache holding?
slabtop -s c
cat /proc/sys/vm/swappiness
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `MemFree` near 0, system fine | Normal page cache | `MemAvailable`, no PSI, no si/so |
| High `si/so`, latency spikes | Swapping under pressure | `vmstat`, `MemAvailable`, top RSS processes |
| OOM kills, `MemAvailable` was low | Working set larger than RAM | `dmesg` OOM, `/proc/meminfo` before the kill |
| Database slow, cache huge | Page cache competing with DB buffer pool | `Cached` vs DB memory settings |
| `Slab` growing without bound | Kernel leak or heavy dentries/inodes | `slabtop`, `cat /proc/slabinfo` |
| Application RSS grows forever | Leak in the process | `ps` over time, heap profiler |
| Huge pages allocated, ordinary allocs fail | Static huge pages reserved | `/proc/meminfo` HugePages_Total |

## Investigation Tips

- Read `MemAvailable` first. If it is healthy and PSI memory is near zero, stop blaming RAM.
- Distinguish cache from anonymous. High `Cached` with low `AnonPages` is usually fine; the reverse under load is not.
- Watch `si/so` and PSI together. Swap activity with no PSI can be background; PSI rising means tasks are stalled.
- For a single process, RSS over time beats a one-shot `ps`. A leak is a slope.
- On cgroup v2 hosts the container or slice limit is the real ceiling, not the node's `MemTotal`. Check the cgroup memory.current / memory.max.
- Dropping caches is a diagnostic, not a fix. If the problem returns immediately, you only proved the cache was hot.

## Related Notes

- [[Swap and OOM Killer]]
- [[Memory Pressure Runbook]]
- [[Page Cache and Drop Caches]]
- [[Pressure Stall Information]]
- [[Memory Reclaim and kswapd]]
- [[ZFS ARC and Memory Pressure]]
- [[procfs for Troubleshooting]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A team added 32 GB of swap because `free` showed almost no free memory. The host was fine; it was page cache. The swap then caused latency spikes under load. We removed the swap and watched `MemAvailable` instead.
- An OOM kill on a database host was preceded by ten minutes of rising PSI and falling `MemAvailable`. The alert on `MemFree` never fired because free had been low for days. The useful alert was on `MemAvailable` and PSI.
- A container was OOM-killed while the node had 40 GB free. The cgroup memory.max was 2 GB and the JVM heap was set to 1.8 GB plus off-heap. Node-level `free` was the wrong place to look.
