# ZFS ARC and Memory Pressure

## Concept

The Adaptive Replacement Cache (ARC) is ZFS’s in-memory cache of recently and frequently used blocks. It grows aggressively to use most free RAM, then shrinks when the system is under memory pressure. On a dedicated storage host this is desirable. On a host that also runs databases, VMs, or other large caches it becomes the reason “free memory is zero” and the OOM killer starts making bad choices.

## Why it matters

- Operators see `free` near zero and panic, or they set `vm.swappiness` and add swap, neither of which fixes an unbounded ARC.
- A database that expected most of the RAM for its own buffer pool ends up competing with ARC. Both caches thrash.
- ARC that cannot shrink fast enough (or is pinned by a workload) can still push the host into reclaim and latency spikes even when the pool itself is healthy.
- Limits are set via module parameters (`zfs_arc_max`, `zfs_arc_min`) and take effect on module load or via the live sysfs/kstat interface on recent versions. Changing them after the fact without a plan leaves the old behavior until reboot.

## Mental Model

```
application reads
    → ARC hit? return from RAM
    → miss → read from pool (disk/SSD)
        → insert into ARC

ARC size
    → grows toward a target (often most of RAM)
    → under pressure, shrinks by evicting
    → zfs_arc_max is the hard ceiling you should set on mixed hosts

arcstats (kstat)
    → size, target, hits, misses, evicts
```

ARC is not the page cache. Dropping caches (`echo 3 > /proc/sys/vm/drop_caches`) does not empty the ARC. You have to ask ZFS.

## Key Commands

```bash
# Current ARC numbers (paths vary slightly by distro / version)
cat /proc/spl/kstat/zfs/arcstats | grep -E 'size|target|c_max|hits|misses|evict'
# or
arc_summary 2>/dev/null || true

# Module parameters
cat /sys/module/zfs/parameters/zfs_arc_max
cat /sys/module/zfs/parameters/zfs_arc_min

# Set a ceiling (bytes) — example 16 GiB
echo $((16*1024*1024*1024)) > /sys/module/zfs/parameters/zfs_arc_max

# Persistent (RHEL-style)
# echo "options zfs zfs_arc_max=17179869184" > /etc/modprobe.d/zfs.conf
# then rebuild initramfs if ZFS is needed at boot

# Force a shrink (incident use)
echo 3 > /proc/sys/vm/drop_caches   # does not touch ARC
# better: lower zfs_arc_max temporarily
```

Watch `size` vs `c_max` / `target`. A size that sits at the max while the host is in reclaim is the smoking gun.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `free` near 0, ARC size huge | Default unbounded ARC on a mixed host | arcstats `size`, `zfs_arc_max` |
| Database buffer pool cannot grow | ARC took the RAM first | Compare DB memory settings to ARC size |
| Latency spikes under memory pressure | ARC evict + reclaim at the same time | PSI, arcstats evict counters |
| Limit “does not stick” | Set after module load, or overridden by udev/script | Check parameter after boot, modprobe.d |
| OOM kills despite “lots of cache” | ARC not reclaimable fast enough, or pinned | arcstats, `/proc/meminfo` Anon vs file |
| arc_summary missing | Package not installed | Use the raw kstat path |

## Investigation Tips

- On any ZFS host that is not a pure storage appliance, set `zfs_arc_max` to a deliberate fraction of RAM (commonly 25–50% depending on the other workloads) before you declare the host “memory hungry”.
- Confirm the limit is active after reboot. A modprobe.d change that is not in the initramfs does nothing for a root-on-ZFS system until you rebuild it.
- Correlate ARC size with application latency and with PSI memory some. A large ARC is not automatically a problem; an ARC that refuses to shrink while the app is reclaiming is.
- Do not solve this by adding swap. Swap hides the pressure and adds latency. Cap the ARC.
- When you lower `zfs_arc_max` live, watch the size drop. If it does not, something is pinning buffers (a scrub, a send, a snapshot-heavy workload).
- Document the chosen max in the same place you document the database `shared_buffers` or the VM memory reservation. They are one budget.

## Related Notes

- [[ZFS Operations]]
- [[Memory Management]]
- [[Swap and OOM Killer]]
- [[Pressure Stall Information]]
- [[Page Cache and Drop Caches]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A 128 GB host running both ZFS and a large PostgreSQL instance had `free` at a few hundred MB and occasional query latency spikes. Capping ARC at 32 GB and raising the database’s effective cache made both graphs boring. Nobody had set `zfs_arc_max`.
- I told a team “drop_caches will free it” during an incident. It did not. The ARC stayed large until we wrote a lower value to the parameter. The runbook now lists the kstat path first.
- After a kernel update the modprobe.d option was ignored because the initramfs still had the old module options. The ARC grew to 90 GB again on the next boot. Rebuilding the initramfs is part of the ZFS memory change, not an optional extra.
