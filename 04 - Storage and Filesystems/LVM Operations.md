# LVM Operations

## Concept

LVM sits between physical disks (or partitions, or multipath devices) and the filesystems or raw devices that applications use. Physical volumes (PVs) are grouped into volume groups (VGs); logical volumes (LVs) are carved from the VG and can be extended, snapshotted, or moved while the system is running.

The common operational tasks are extending an LV (and the filesystem on it), creating a snapshot for a consistent backup, and recovering when a PV is missing.

## Why it matters

- Running out of space on an LV is one of the most frequent storage incidents. Extending it online is usually safe if you have free extents in the VG.
- A snapshot that is never removed fills the VG and can stall writes.
- Missing PVs after a disk failure or a multipath change make the VG incomplete; some LVs may still be usable, others not.

## Mental Model

```
physical disk / partition / multipath
    → pvcreate → PV
        → vgcreate / vgextend → VG (pool of extents)
            → lvcreate → LV
                → mkfs / mount (or raw device)

Free extents in the VG are what let you lvextend without adding disks.
Snapshots consume extents from the same VG.
```

`lvs`, `vgs`, `pvs` are the three views you need.

## Key Commands

```bash
# Current state
pvs
vgs
lvs -a -o +devices,seg_monitor

# Extend LV and filesystem (XFS example)
lvextend -L +10G /dev/vgdata/lvapp
xfs_growfs /mnt/app

# Or in one step on recent LVM
lvextend -L +10G -r /dev/vgdata/lvapp

# Snapshot (for backup)
lvcreate -L 5G -s -n lvapp-snap /dev/vgdata/lvapp
# ... backup ...
lvremove /dev/vgdata/lvapp-snap

# Activate / deactivate
lvchange -ay /dev/vgdata/lvapp
vgchange -ay
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `lvextend` fails, no space | VG has no free extents | `vgs` (VFree) |
| Filesystem still full after extend | Forgot to grow the filesystem | `df`, `xfs_growfs` / `resize2fs` |
| Snapshot full, writes stall | Snapshot not monitored or removed | `lvs` (Data% or snap%) |
| VG incomplete after reboot | Missing PV | `pvs`, `vgs` attributes, multipath |
| Cannot activate LV | Missing PV or filter | `lvchange -ay`, `/etc/lvm/lvm.conf` filter |
| Thin pool full | Over-provisioned thin LVs | `lvs` on the pool, `thin_ls` |

## Investigation Tips

- `vgs` first. If VFree is 0 you cannot extend without adding a PV.
- Always grow the filesystem after (or with) the LV. `df` lying after an `lvextend` is a classic.
- Snapshots are not free. Monitor their usage and remove them when the backup is done.
- After a disk replacement, confirm the new PV is in the VG and the LV is active before you tell the application it is fixed.
- `lvs -a` shows hidden snapshot and thin volumes that a plain `lvs` can hide.

## Related Notes

- [[Online LVM Resize]]
- [[Thin Provisioning and Snapshots]]
- [[Device Mapper Multipath]]
- [[Filesystem Check and Repair]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- An application "disk full" ticket was an LV that had been extended but the XFS filesystem had not been grown. `xfs_growfs` took seconds; the previous hour had been spent looking at inodes and quotas.
- A snapshot left over from a failed backup filled the VG overnight. Writes to the origin LV started returning ENOSPC even though `df` on the filesystem still showed space. Removing the snapshot restored service.
