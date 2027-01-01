# Memory Reclaim and kswapd

## Concept

When free pages drop, the kernel reclaims. Background reclaim is done by `kswapd` (one per node). Direct reclaim is done by the allocating task itself when the watermark is already breached — that task stalls until pages are freed.

Reclaim targets are ordered roughly: clean file pages (easy), dirty file pages (need writeback), then anonymous pages (need swap). Slab, dentries, and inodes have their own shrinkers.

## Why it matters

- Direct reclaim shows up as latency in the application that is allocating, not as high `%wa` or a busy kswapd in `top`.
- A host that is constantly in direct reclaim is thrashing even if `MemFree` looks non-zero and CPU is idle.
- Databases and caches that fight the page cache under pressure produce the classic “slow but not OOMing” incident.
- kswapd priority and watermarks decide whether background reclaim keeps up or the allocating task has to help.

## Mental Model

```
free pages fall below watermark_low
    → kswapd wakes, scans, reclaims in background
free pages fall below watermark_min (or kswapd cannot keep up)
    → allocating task enters direct reclaim
    → stalls until enough pages are free
    → if still not enough → OOM path

reclaim sources (simplified)
    clean file / page cache     → drop
    dirty file                  → writeback then drop
    anonymous                   → swap out
    slab / dentry / inode       → shrinker
```

`/proc/zoneinfo` and `vmstat` `pswpin/pswpout`, `pgscan_*`, `pgsteal_*` are the evidence. PSI memory is the user-visible stall.

## Key Commands

```bash
# Are we reclaiming right now?
vmstat 1 5                 # si/so, free, cache, bi/bo
cat /proc/pressure/memory  # some avg10/60/300
sar -B 1 5                 # pgscan_kswapd, pgscan_direct, pgsteal

# Watermarks and zone state
cat /proc/zoneinfo | grep -E 'Node|zone|min|low|high|free|nr_free|nr_inactive|nr_active'

# Who is causing pressure?
ps -eo pid,user,rss,vsz,comm --sort=-rss | head -10
cat /proc/meminfo | grep -E 'MemAvailable|AnonPages|Cached|Dirty|Writeback|SReclaimable'

# kswapd activity
ps -eo pid,comm,pri,ni | grep kswapd
# or from /proc/<kswapd-pid>/stat
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Latency spikes, CPU idle, no swap | Direct reclaim on page cache or dirty | PSI memory, `pgscan_direct`, Dirty/Writeback |
| High `si/so`, kswapd busy | Anonymous pressure | AnonPages, swappiness, top RSS |
| `MemAvailable` healthy but stalls | Cgroup limit or zone imbalance | cgroup memory.events, zoneinfo |
| Dirty pages high, reclaim slow | Writeback cannot keep up | Dirty, Writeback, iostat |
| Slab growing, free low | Dentry/inode cache or leak | slabtop, SReclaimable |
| kswapd at high priority constantly | Watermarks or working set too large | zoneinfo, sustained AnonPages |

## Investigation Tips

- Start with PSI `/proc/pressure/memory` and `MemAvailable`. If both are fine, reclaim is not the problem.
- `pgscan_direct` rising while `pgscan_kswapd` is low means background reclaim is losing the race — the allocating tasks are paying the cost.
- High Dirty + slow reclaim is often storage latency, not “not enough RAM”. Check the device that is receiving the writeback.
- On NUMA, one node can be in reclaim while another has free pages. Look at per-node zoneinfo and `numastat`.
- `vm.swappiness` only biases anonymous vs file. It does not stop reclaim.
- After you identify the consumer, the fix is usually the process (or its cgroup limit), not a sysctl that makes reclaim more aggressive.

## Related Notes

- [[Memory Management]]
- [[Swap and OOM Killer]]
- [[Memory Pressure Runbook]]
- [[Pressure Stall Information]]
- [[Page Cache and Drop Caches]]
- [[vmstat Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A Java service was “randomly slow” with CPU under 20 %. `pgscan_direct` and PSI memory avg10 were the only smoking guns. The JVM was allocating faster than kswapd could reclaim the page cache that a backup job had filled. Capping the backup’s memory and lowering Dirty ratio ended it.
- I once raised `vm.vfs_cache_pressure` to “fix” a dentry problem. It made reclaim more expensive and the stalls worse. The real issue was a process opening millions of short-lived files.
