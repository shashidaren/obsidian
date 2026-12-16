# dm-integrity and Data Integrity

## Concept

`dm-integrity` (used by `integritysetup`) provides a device-mapper target that stores a checksum (or other tag) for every block and verifies it on read. It is the building block behind `integritysetup` and is also used internally by LUKS2 with integrity and by some RAID configurations.

It detects silent data corruption that RAID or a filesystem checksum would otherwise miss until too late.

## Why it matters

- A disk can return the wrong data without raising a media error. RAID 1/5/6 will not notice if both sides (or the parity) are wrong in the same way.
- Filesystem checksums (btrfs, ZFS) catch it at the filesystem layer; dm-integrity catches it below the filesystem, useful for raw devices, databases, or when you do not want to change the filesystem.
- The journal mode trades performance for crash consistency. The right mode depends on whether you can afford a rebuild after a crash.
- Enabling it on an existing device requires a full rewrite of the data (or a careful migration). It is not a free online feature.

## Mental Model

```
write path
  → compute tag for the block
  → write data + tag (and optionally journal)
  → on crash, journal is replayed

read path
  → read data + tag
  → recompute tag
  → mismatch → EIO to the upper layer (and usually a log message)
```

Modes:

- journal: safest, slower
- bitmap: faster, less protection on crash
- none: fastest, no crash protection for the tags themselves

## Key Commands

```bash
# Create an integrity device (example, destroys data)
integritysetup format /dev/sdX
integritysetup open /dev/sdX myintegrity

# Status
integritysetup status myintegrity
dmsetup table myintegrity

# Close
integritysetup close myintegrity

# LUKS2 with integrity (modern cryptsetup)
cryptsetup luksFormat --integrity hmac-sha256 /dev/sdX
cryptsetup open /dev/sdX myluks
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Reads return EIO after a period of success | Checksum mismatch; corruption or bit-rot | dmesg, integritysetup status |
| Severe write performance drop | Journal mode on a busy device | status, consider bitmap or none if acceptable |
| “Device is not an integrity device” | Wrong device or not opened | lsblk, dmsetup ls |
| Format fails | Device busy or not empty of signatures | wipefs -n, umount, multipath |
| LUKS open fails after integrity enabled | Missing integrity metadata or wrong options | cryptsetup luksDump |
| Rebuild or resync takes forever | Integrity device under a RAID that is rebuilding | separate the layers; plan capacity |

## Investigation Tips

- Capture `dmesg` and `integritysetup status` when EIO appears. The kernel usually logs the sector and the mismatch.
- Journal mode is the default for a reason. Only switch to bitmap/none after measuring and accepting the crash window.
- dm-integrity is not a substitute for backups. It tells you the data is wrong; it does not repair it.
- When stacking with LUKS, use the built-in LUKS2 integrity support rather than layering dm-integrity yourself unless you have a specific reason.
- Performance testing with `fio` before and after is mandatory. The overhead is real on spinning disks and on small-block random writes.
- Cloud volumes and many hardware RAID controllers already provide their own integrity. Adding dm-integrity on top can be redundant or harmful.

## Related Notes

- [[LUKS and Disk Encryption]]
- [[RAID Concepts]]
- [[SMART and Disk Health]]
- [[btrfs Operations]]
- [[ZFS Operations]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A database on a RAID-5 array started returning intermittent EIO. dm-integrity (added later on a test copy) showed checksum failures on sectors that SMART still called healthy. The disk was replaced; the array had been serving bad data for days.
- Journal mode on a 10k IOPS workload dropped throughput by more than half. Bitmap mode was acceptable for that workload once we confirmed the crash window was covered by other means.
- Enabling integrity on an existing LUKS volume required a full re-encrypt/migrate. There is no “turn it on later” for the data that is already written.
