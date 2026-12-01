# XFS Allocation Groups

## Concept

XFS splits the filesystem into allocation groups (AGs). Each AG has its own free-space B+ trees, inode B+ trees, and allocation locks. Parallel allocation across AGs is why XFS scales on multi-threaded workloads; lock contention inside a single AG is why a badly laid-out volume can still stall.

`xfs_info` shows the AG count and size. The number is chosen at `mkfs` time and is not trivial to change later.

## Why it matters

- Too few AGs on a large multi-threaded database or build host produces allocation lock contention (`xfs_buf` or AG lock waiters) even when the disk is not full.
- Too many tiny AGs wastes memory and can slow `xfs_repair` and metadata operations.
- Growing an XFS volume adds AGs (or extends the last one, depending on version and options). The original AG geometry still dominates the first part of the filesystem.
- `xfs_repair` time is roughly proportional to the number of AGs and the amount of metadata. A 40 TB volume with thousands of AGs is a long outage.

## Mental Model

```
filesystem
  ├─ AG 0   (free space btree, inode btree, locks)
  ├─ AG 1
  ├─ …
  └─ AG N

allocation request
  → pick AG (round-robin or preferred)
  → lock that AG
  → update free-space tree
  → unlock

Many threads + few AGs = lock queue
Many AGs + small AG size = more metadata, longer repair
```

Typical modern `mkfs.xfs` chooses AG size around 1 TiB or less and enough AGs to keep parallelism without excessive count. Older defaults or manual `agcount=` can be far from ideal.

## Key Commands

```bash
# Geometry
xfs_info /mountpoint
# or
xfs_info /dev/mapper/vg-lv
# look for agcount, agsize

# Runtime stats (allocation, locks)
cat /proc/fs/xfs/stat
# or xfs_stats if available

# During an incident
iostat -x 1 5
# and
cat /proc/fs/xfs/stat | grep -E 'alloc|lock'

# mkfs (new volume only)
mkfs.xfs -f -d agcount=32 /dev/mapper/vg-lv
# or let mkfs choose; override only with a reason
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| High CPU in xfs or many threads in D-state on allocation | AG lock contention, too few AGs | `xfs_info` agcount, `/proc/fs/xfs/stat`, `perf` |
| `xfs_repair` takes many hours | High agcount or large metadata | `xfs_info`, plan window, snapshot first |
| Free space uneven, some AGs full | Allocation bias or old geometry | `xfs_db` freelist (expert), or just monitor |
| After grow, performance still poor | Original AGs still small or few | geometry did not change for existing space |
| Inode exhaustion in one AG | Inode32 or unbalanced create | `df -i`, `xfs_info`, inode64 |

## Investigation Tips

- `xfs_info` is the first command when an XFS volume “feels slow” under parallel create/delete and the disks are not saturated.
- Compare agcount to the number of allocation threads you expect. A 16-core build host with 4 AGs will contend.
- Repair time is a capacity-planning item. Capture `xfs_info` into the runbook for every large volume so the next person knows the outage length.
- Growing is safer than shrinking (XFS cannot shrink). Plan AG geometry at `mkfs` if you know the workload.
- `inode64` (default on modern mkfs) avoids the inode32 AG imbalance. Confirm it is on if you see inode pressure in early AGs.
- Do not experiment with `xfs_db` freelist surgery on production. Snapshot or image first.

## Related Notes

- [[XFS Repair and Metadata]]
- [[XFS Operations]]
- [[Filesystem Check and Repair]]
- [[Disk I/O and Latency]]
- [[LVM Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A CI volume with 4 AGs on a 32-core host showed 40 % of samples in AG locks under `perf`. Recreating with a higher agcount (after a data migration) removed the stall. The disks had never been the bottleneck.
- We budgeted 4 hours for `xfs_repair` on a 20 TB volume. It took 11. The agcount was 2048. Now every large XFS `xfs_info` is stored with the backup documentation.
