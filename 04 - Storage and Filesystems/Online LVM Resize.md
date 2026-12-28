# Online LVM Resize

## Concept

Growing a filesystem online is a four-step operation: the underlying block device must present more capacity, the PV must be resized, the LV must be extended, and the filesystem must be grown. Skipping any step leaves `df` unchanged. Shrinking is the reverse order and is far more dangerous; XFS cannot shrink at all.

## Why it matters

- Cloud and virtualization platforms can enlarge a disk in seconds. The guest does not automatically grow LVM or the filesystem.
- Disk-full incidents on LVM-rooted systems are solved by `pvresize` + `lvextend` + `xfs_growfs`/`resize2fs` far more often than by deleting files.
- Doing the steps out of order (or shrinking the LV before the filesystem) is one of the few commands that can destroy data with a single keystroke.
- `lvextend -r` combines the LV and filesystem steps; it is convenient once you trust the environment and dangerous until you do.

## Mental Model

```
Provider / hypervisor disk size
  → guest sees new size (lsblk, /sys/block/*/size)
    → pvresize          (PV claims the new bytes)
      → vgs shows free space
        → lvextend        (LV consumes free extents)
          → xfs_growfs / resize2fs   (filesystem claims the LV)
            → df agrees
```

Shrink path (ext4 only, offline preferred):

```
filesystem shrink first → lvreduce → (optional) pvmove / vgreduce
```

## Key Commands

```bash
# Confirm the guest sees the larger disk
lsblk
cat /sys/block/sda/size          # or nvme0n1, vda, etc.

# Rescan if the kernel has not noticed (SCSI/virtio)
echo 1 > /sys/class/block/sda/device/rescan
# NVMe usually appears automatically; check dmesg

# Grow the PV (whole-disk or partition)
pvresize /dev/sda                # or /dev/sda2
vgs                              # VG free must increase

# Grow the LV
lvextend -L +50G /dev/vg00/var
# or consume everything:
lvextend -l +100%FREE /dev/vg00/var

# Grow the filesystem (online)
xfs_growfs /var                  # XFS — by mount point
resize2fs /dev/vg00/var          # ext4 — by device (can be mounted)

# Combined (review the LV name twice)
lvextend -r -L +50G /dev/vg00/var

# Verify
df -h /var
lvs -o lv_name,lv_size,vg_name
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `lvextend` insufficient free space | PV not resized after disk grow | `pvs`, `vgs`, `pvresize` |
| `df` unchanged after lvextend | filesystem not grown | `xfs_growfs` or `resize2fs` |
| Guest does not see new disk size | rescan needed or hypervisor action incomplete | `lsblk`, dmesg, rescan |
| `xfs_growfs` “not a mounted XFS” | wrong path or not XFS | `findmnt`, `xfs_info` |
| resize2fs refuses | filesystem has errors or is too new | `e2fsck -f` (offline), tune2fs |
| Root filesystem full, cannot run commands | grow from emergency/live media | vgchange -ay, then the same steps |
| lvextend -r grew the wrong LV | name typo or shell completion | always `lvs` first; quote the path |

## Investigation Tips

- Print `lsblk`, `pvs`, `vgs`, `lvs`, and `df` before and after. The four numbers must move in order.
- On cloud instances the rescan step is the one most often forgotten. `pvresize` on a PV that the kernel still sees at the old size does nothing useful.
- Prefer explicit `lvextend` then `xfs_growfs`/`resize2fs` until the change is routine. `-r` is fine once the LV name is confirmed.
- Never shrink XFS. If an XFS LV is oversized, create a new LV, migrate data, and switch mount points.
- Root-on-LVM full-disk recovery: boot emergency or live media, activate the VG, mount, then grow. Practice once.
- Record the exact device names and sizes in the ticket. The next disk-full will be the same procedure with different names.

## Related Notes

- [[LVM Deep Dive]]
- [[LVM Operations]]
- [[XFS Operations]]
- [[ext4 Operations]]
- [[Disk Full Runbook]]
- [[Block Devices and Partitions]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- Grew the cloud volume, saw the new size in `lsblk`, closed the ticket. `df` was still 100 %. The PV had never been resized. The four-step checklist is now written on the runbook.
- Used `lvextend -l +100%FREE` on the wrong LV during an incident. Every spare extent disappeared. The next service that needed space had to wait for a new disk. Say the LV name out loud before Enter.
- Attempted to shrink an XFS LV “just a little.” There is no shrink. The recovery was a new LV and an rsync. XFS growth is easy; shrinkage is a migration.
