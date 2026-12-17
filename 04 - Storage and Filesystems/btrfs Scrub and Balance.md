# btrfs Scrub and Balance

## Concept

`btrfs scrub` reads every allocated extent and verifies checksums, repairing from a redundant copy when one exists. `btrfs balance` moves extents between chunks to free unallocated space, change RAID profiles, or reclaim space after heavy deletion.

Scrub is a health check. Balance is a space and layout operation. They are not the same command.

## Why it matters

- Checksums only help if you actually read the data. Scrub is the scheduled way to do that before a disk fails.
- ENOSPC with `df` showing free space is usually metadata or unallocated chunks. A filtered balance fixes it; a full balance on a full disk makes it worse.
- Device replace and profile conversion (single → RAID1) require balance. Doing it without free space is a classic outage.
- A scrub that reports uncorrectable errors is a disk or RAM problem, not a filesystem bug.

## Mental Model

```
Allocated chunks (data / metadata / system)
  → scrub walks them, verifies csum, repairs if redundant
  → balance relocates them to new chunks, then frees the old ones

Filtered balance:
  -dusage=N   only data chunks less than N% full
  -musage=N   only metadata chunks less than N% full
  → much safer when free space is low
```

Always cancel a balance that is making free space worse. `btrfs balance cancel` is safe.

## Key Commands

```bash
# Status and history
btrfs scrub status /mnt
btrfs balance status /mnt
btrfs device stats /mnt

# Start (background)
btrfs scrub start /mnt
btrfs balance start -dusage=50 -musage=30 /mnt

# Cancel if it is hurting
btrfs balance cancel /mnt
btrfs scrub cancel /mnt

# Space reality
btrfs filesystem df /mnt
btrfs filesystem usage /mnt
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| ENOSPC, `df` shows space | Metadata or unallocated exhaustion | `btrfs filesystem df`, filtered balance |
| Scrub reports uncorrectable | Failing disk or bad RAM | `btrfs device stats`, [[SMART and Disk Health]] |
| Balance never finishes / free space drops | Disk too full to allocate new chunks | Cancel, free space, retry filtered |
| Scrub is extremely slow | Large filesystem, competing IO, or many errors | `iotop`, scrub status, device errors |
| “No space left” during balance | No unallocated chunks left | `usage`, delete snapshots, filtered only |
| Device stats show errors after scrub | The scrub found them; the disk is dying | Replace the device before the next failure |

## Investigation Tips

- Run scrub on a schedule (weekly is common). Do not wait for the first checksum error in dmesg.
- Prefer filtered balance (`-dusage` / `-musage`) over a full balance unless you are converting profiles.
- Watch free space and load while a balance runs. If free space is falling, cancel it.
- `btrfs device stats` after a scrub tells you which physical device is accumulating errors.
- Snapshots increase the amount of data scrub and balance must touch. Clean old snapshots first if the operation is painful.
- Never start a full balance on a filesystem that is already >90% full.

## Related Notes

- [[btrfs Operations]]
- [[SMART and Disk Health]]
- [[Disk Full Runbook]]
- [[RAID Resync and Rebuild]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A production volume hit ENOSPC at 35% `df` free. Metadata was exhausted. `-musage=20` recovered it in minutes. A full balance would have taken the box offline.
- Scrub found uncorrectable errors on a disk that SMART still called healthy. The disk was replaced the same day. Waiting for SMART would have lost data.
