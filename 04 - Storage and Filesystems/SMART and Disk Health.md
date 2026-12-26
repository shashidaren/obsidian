# SMART and Disk Health

## Concept

SMART (Self-Monitoring, Analysis and Reporting Technology) is the disk’s own health log: reallocated sectors, pending sectors, temperature, power-on hours, and (on many drives) a predicted failure flag.

`smartctl` (from smartmontools) reads it. It is not a replacement for monitoring I/O errors in `dmesg` or for filesystem checks, but it is the earliest signal that a drive is dying.

NVMe has its own health log (`nvme smart-log` / `smartctl -d nvme`); the ideas are the same.

## Why it matters

- A drive can return successful reads while quietly reallocating sectors. By the time the filesystem reports errors, the spare pool is often already exhausted.
- RAID and multipath hide single-drive degradation until a second failure or a rebuild.
- Temperature and “command timeout” counters explain intermittent latency that application metrics call “random”.
- Replacing a drive with rising reallocated or pending sectors during a maintenance window is cheaper than an emergency rebuild.

## Mental Model

```
drive firmware
  → SMART attributes / NVMe health log
      → smartctl / nvme-cli
          → you (or a monitoring agent)

Key attributes (spinning and many SSDs):
  Reallocated_Sector_Ct   already remapped
  Current_Pending_Sector  waiting to be remapped (or failed)
  Offline_Uncorrectable   unreadable
  Temperature_Celsius
  Power_On_Hours / Power_Cycle_Count

NVMe:
  percentage used, available spare, media errors, critical warning
```

A non-zero pending count that is climbing is more urgent than a stable reallocated count on an old drive.

## Key Commands

```bash
# Identify and basic health
sudo smartctl -i /dev/sda
sudo smartctl -H /dev/sda          # overall PASSED/FAILED
sudo smartctl -A /dev/sda          # attributes
sudo smartctl -a /dev/sda | less

# NVMe
sudo smartctl -d nvme -a /dev/nvme0
sudo nvme smart-log /dev/nvme0

# Start a short or long test (long can take hours)
sudo smartctl -t short /dev/sda
sudo smartctl -t long /dev/sda
sudo smartctl -l selftest /dev/sda

# All drives (if smartd is running)
sudo smartctl --scan
systemctl status smartd
```

`smartd` can email or log on attribute changes; many fleets instead scrape the attributes into their metrics system.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| SMART overall FAILED | Threshold exceeded | `-A`, which attribute |
| Rising Reallocated or Pending | Media wear or damage | trend the counters; plan replacement |
| Intermittent I/O errors in dmesg | Pending sectors or cable/HBA | SMART + `dmesg`, reseat if external |
| High temperature | Airflow, or drive in a bad slot | `-A` temp, chassis |
| `smartctl` open failed | USB bridge, hardware RAID, or NVMe needs `-d` | `--scan`, try `-d sat` or `-d nvme` |
| RAID “degraded” but no SMART alert | Controller hides the drive | check the controller’s own tool |
| Latency spikes, SMART looks fine | Not the disk (queue, filesystem, network) | iostat, [[Disk I/O and Latency]] |
| Test aborted | Drive busy or unsupported | `-l selftest`, try when idle |

## Investigation Tips

- Trend the counters. A single reallocated sector on a five-year-old drive is different from 50 new ones this week.
- Pending sectors that do not clear after a write (or a long test) are a replacement candidate.
- On hardware RAID, `smartctl` often needs `-d megaraid,N` or similar. The controller’s management tool is the source of truth for “which physical drive”.
- NVMe “percentage used” and “available spare” are the first two fields to read. Media errors > 0 deserve a ticket even if the drive still passes.
- Do not run a long self-test on a drive that is already the only copy of important data and is showing errors. Replace first, test the old drive later if you must.
- Correlate with `dmesg` (`I/O error`, `Sense Key`) and with filesystem errors. SMART can be clean while the HBA or cable is bad.

## Related Notes

- [[Block Devices and Partitions]]
- [[Disk Full Runbook]]
- [[Filesystem Check and Repair]]
- [[NVMe Operations]]
- [[Device Mapper Multipath]]
- [[Disk I/O and Latency]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A RAID-1 pair looked healthy to the controller. One drive had 200 pending sectors. The second drive failed during the rebuild of the first. We now alert on pending > 0 and replace before the controller marks the drive failed.
- `smartctl` failed on a USB dock with “device open failed”. The same drive in a proper SATA bay showed a FAILED health status. The dock had been hiding the problem for weeks.
