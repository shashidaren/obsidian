# Filesystem Freeze for Consistent Backups

## Concept

A filesystem freeze (`fsfreeze`, `xfs_freeze`, or the `FIFREEZE` ioctl) suspends new writes and flushes dirty data so that a snapshot or block-level copy sees a consistent image. It is the userspace side of what LVM, ZFS, and storage arrays do when they take a crash-consistent snapshot.

Freeze does not make the filesystem quiescent from the application’s point of view; it only stops the filesystem from accepting new writes until thaw.

## Why it matters

- A snapshot taken while the application is mid-write can contain torn pages or a half-written journal. Freeze + application flush (or database backup mode) is how you get a recoverable image.
- A freeze that is never thawed freezes the filesystem forever. Processes block in D state, the host looks hung, and the only recovery is thaw or reboot.
- Freeze is not a substitute for application-level consistency. A database still needs its own backup mode or crash recovery to be usable.
- Nested freezes (filesystem freeze + LVM snapshot + array snapshot) can deadlock if the order is wrong.

## Mental Model

```
application flush / backup mode
    → fsfreeze -f /mount          (or xfs_freeze -f)
        → kernel flushes and blocks new writes
            → take snapshot / dd / array snap
        → fsfreeze -u /mount          (thaw)
    → application resumes
```

The freeze is per-mount. Freezing `/` freezes the root filesystem and everything that writes to it. Prefer freezing the data mount that actually needs consistency.

## Key Commands

```bash
# Freeze and thaw (generic)
fsfreeze -f /data
# ... take snapshot ...
fsfreeze -u /data

# XFS-specific (same ioctl)
xfs_freeze -f /data
xfs_freeze -u /data

# Check if frozen (processes in D state writing to that fs)
ps aux | awk '$8 ~ /D/ {print}'
cat /proc/fs/xfs/stat   # or look for freeze count in sysfs on some kernels

# LVM snapshot after freeze
lvcreate -L 10G -s -n data-snap /dev/vg/data
```

Always thaw in a `trap` or `finally` block. A script that freezes and then exits on error leaves the filesystem frozen.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Entire mount hangs, processes in D | Freeze without thaw | `fsfreeze -u` or `xfs_freeze -u` on the mount |
| Snapshot contains torn data | No freeze, or application not flushed | backup mode, freeze order |
| Freeze fails with “Device or resource busy” | Open files that cannot be flushed, or nested freeze | `lsof +f -- /mount`, existing freeze count |
| Root filesystem frozen by accident | Script targeted `/` | thaw immediately; fix the path |
| Thaw appears to succeed but writes still block | Another freeze holder (array agent, backup software) | `lsof`, vendor tools, reboot as last resort |

## Investigation Tips

- Before any freeze, confirm the mount point with `findmnt`. Freezing the wrong filesystem (or `/`) is an outage.
- Put the thaw in a trap: `trap 'fsfreeze -u /data' EXIT`. A failed snapshot must still thaw.
- For databases, use the vendor’s backup mode or `pg_start_backup` / equivalent in addition to the filesystem freeze. Freeze alone is not enough for crash-consistent recovery of every engine.
- Nested snapshots: freeze the filesystem, then take the LVM or array snapshot, then thaw. Do not freeze while an array snapshot is already in progress on the same volume.
- After thaw, verify with a write and a `sync`. If processes remain in D state, another holder still has the freeze.

## Related Notes

- [[Thin Provisioning and Snapshots]]
- [[LVM Deep Dive]]
- [[Backup Strategy]]
- [[XFS Operations]]
- [[Write Barriers and Ordered Data]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A backup script froze `/var` and then hit an error before the thaw. The host stopped writing logs and eventually filled the journal with blocked tasks. Adding a trap and never freezing a system mount fixed the class of incident.
- An array-level snapshot taken without a filesystem freeze produced a PostgreSQL data directory that required crash recovery and still lost the last few transactions. Freeze plus `pg_start_backup` made the next restore clean.
