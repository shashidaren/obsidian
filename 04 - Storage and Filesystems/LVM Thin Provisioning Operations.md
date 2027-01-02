# LVM Thin Provisioning Operations

## Concept

Operational patterns for LVM thin pools: monitoring the two scarce resources (data and metadata), extending the pool before it fills, managing short-lived snapshots, and avoiding the double-overcommit trap of cloud thin disks plus LVM thin.

A thin pool full of data or metadata causes I/O errors on every thin LV in the pool. Extending a thin LV does not extend the pool.

## Why it matters

- Snapshots look free until the origin changes. Leaving them around is how pools fill at 03:00.
- Metadata can fill while data space remains. The failure mode is identical.
- Auto-extend via dmeventd only helps if it is configured and the VG has free extents. Do not assume it will save you.
- On a database host that must never pause, thick LVs are usually safer unless auto-extend is tested and paged.

## Mental Model

```
VG free extents
  └── thin pool LV (data + metadata)
        ├── thin LV (virtual size vs allocated)
        └── thin snapshot (COW, also thin)

Pool full → I/O errors on every thin LV
Extend the pool, not only the LV
```

`data_percent` and `metadata_percent` are the numbers that matter. The virtual size of a thin LV is a lie until the pool can back it.

## Key Commands

```bash
# Pools and children
lvs -a -o lv_name,vg_name,lv_size,data_percent,metadata_percent,pool_lv,origin

# Extend the pool before it fills
lvextend -L +20G vg00/pool0
lvextend --poolmetadatasize +256M vg00/pool0

# Snapshot (temporary)
lvcreate -s -n data_snap vg00/data

# Activate after restore
vgchange -ay
lvs -a
```

Auto-extend is controlled by `thin_pool_autoextend_threshold` in lvm.conf and dmeventd. Confirm it is enabled and that the VG has free space.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Sudden I/O errors on multiple LVs | pool data or metadata full | `lvs -a` percent columns |
| Snapshot “did nothing” then pool filled | COW growth not monitored | origin write rate, snapshot age |
| `lvextend` on thin LV succeeds, writes still fail | pool itself is full | extend the *pool* |
| Metadata percent climbs, data looks fine | many small extents or long-lived snapshots | metadata_percent |
| After restore, thin LVs missing | pool not activated | `vgchange -ay`, `lvs -a` |
| Double thin (cloud + LVM) both full | two independent overcommits | provider console and `lvs` |

## Investigation Tips

- Alert on pool `data_percent` and `metadata_percent`, not on the virtual size of the thin LV.
- Name snapshots with a date and delete them. A snapshot left “until the backup finishes” is a future outage.
- Extending a thin LV does not extend the pool. If the pool is the constraint, extend the pool first.
- Metadata can fill while data space remains. Check both columns.
- On a database host prefer thick LVs unless auto-extend is tested and paged.
- `lvs -a` shows the hidden pool data and metadata LVs.
- For consistent snapshots of a live filesystem, freeze first. See [[Filesystem Freeze for Consistent Backups]].

## Related Notes

- [[Thin Provisioning and Snapshots]]
- [[LVM Deep Dive]]
- [[LVM Operations]]
- [[Disk Full Runbook]]
- [[Filesystem Freeze for Consistent Backups]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A CI farm left a “quick test” snapshot. It filled the pool during a Friday deploy. Every builder stalled. We now delete snapshots older than 24 h by timer and page at 80 % pool.
- I extended the thin LV and declared victory. The pool was already at 99 %. Writes continued to fail until the pool itself was extended.
- Metadata exhaustion on a pool with hundreds of small thin volumes looked like random ENOSPC. `metadata_percent` was 100; `data_percent` was 40. The fix was a larger metadata LV.
