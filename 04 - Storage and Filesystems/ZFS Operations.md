# ZFS Operations

## Concept

ZFS is a combined volume manager and filesystem. A pool (`zpool`) is built from vdevs (mirrors, raidz, single disks). Datasets (`zfs`) live on the pool and carry their own properties (compression, quotas, snapshots, mountpoints).

Most operational work is `zpool status`, `zfs list`, scrub, and snapshot/send. The ARC is the cache; it is covered in its own note.

## Why it matters

- A degraded pool that is still serving data is a ticking clock. The next disk failure during a resilver is how you lose the pool.
- Snapshots are cheap until they are not. A forgotten snapshot hold or a replication lag can fill the pool.
- `zfs send | zfs recv` is the standard replication path. Getting the flags wrong (or interrupting it) produces a destination you cannot trust.
- Scrub is the only way you know the checksums still match the data. SMART passing does not mean the pool is healthy.

## Mental Model

```
zpool
  vdev (mirror / raidz1 / raidz2 / disk)
    → datasets (filesystems, volumes, snapshots)

zpool status
  ONLINE / DEGRADED / FAULTED / UNAVAIL
  scan: scrub or resilver in progress

zfs list -t all
  datasets + snapshots + bookmarks
```

A pool is only as good as its current vdev redundancy. raidz1 with a failed disk is one failure away from death; a mirror is the same.

## Key Commands

```bash
zpool status -v
zpool list -v
zfs list -o name,used,avail,refer,mountpoint

# Scrub
zpool scrub tank
zpool status tank          # watch scan progress

# Snapshots
zfs snapshot tank/data@pre-change
zfs list -t snapshot
zfs destroy tank/data@old

# Replication
zfs send -R tank/data@snap | zfs recv -F backup/data

# Properties that bite people
zfs get compression,quota,reservation,readonly,mountpoint tank/data

# Import / export (maintenance)
zpool export tank
zpool import -d /dev/disk/by-id tank
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Pool DEGRADED | Disk failed or was removed | `zpool status -v`, replace the disk |
| Scrub finds checksum errors | Disk, cable, or controller | `zpool status -v`, SMART, cables |
| Pool full, writes fail | Snapshots or dataset growth | `zfs list -t snapshot`, `zfs list -o space` |
| `zfs recv` fails with "destination has been modified" | Someone wrote to the target | `-F` only if you mean to roll it back |
| Resilver slow or stuck | Scrub running, or disk dying harder | `zpool status`, pause scrub if needed |
| Dataset not mounted after reboot | canmount=off or pool not imported | `zfs get canmount`, `zpool import` |
| High latency, pool healthy | ARC pressure or vdev too wide | ARC note, `zpool iostat -v 1` |

## Investigation Tips

- `zpool status` first, always. The scan line and the error counters tell you whether you are in a normal state or an incident.
- Replace failed disks promptly. Do not leave a raidz1 degraded over a weekend.
- Before a large `zfs send`, confirm the destination has space and that you understand whether `-F` will destroy newer snapshots on the target.
- Scrub regularly. Monthly is common. Watch for the scrub to finish and for the error count to stay zero.
- Snapshots are not backups until they have been sent somewhere else. A snapshot on the same pool dies with the pool.
- On root-on-ZFS systems, know how the pool is imported at boot (initramfs, cachefile). An export you did for maintenance can leave the machine unbootable if you forget to re-import.

## Related Notes

- [[ZFS ARC and Memory Pressure]]
- [[SMART and Disk Health]]
- [[Filesystem Check and Repair]]
- [[LVM Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A raidz1 pool lost a second disk during a slow resilver of the first. The pool was unrecoverable. The post-incident change was "no raidz1 for anything we care about" and faster disk replacement.
- Replication had been failing for three weeks because the destination filled up with old snapshots that the recv side never pruned. `zfs list -t snapshot` on the target would have shown it on day two.
- I exported a pool for a controller firmware update and the machine did not come back cleanly because the initramfs expected the pool to be already imported via the cachefile. We now test the import path after any boot-related change.
