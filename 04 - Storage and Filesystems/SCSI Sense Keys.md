# SCSI Sense Keys

## Concept

When a SCSI command fails, the target returns a sense key, additional sense code (ASC), and additional sense code qualifier (ASCQ). These are the structured error codes that `dmesg`, `multipath`, and `sg_logs` turn into English.

Sense key is the broad category (0x3 = Medium Error, 0x4 = Hardware Error, 0x6 = Unit Attention, …). ASC/ASCQ give the specific reason.

## Why it matters

- “I/O error” in the application log is useless. The sense key tells you whether to replace a disk, reseat a cable, or wait for a path to recover.
- Unit Attention (0x6) is common after a path failover, a LUN resize, or a power event. It is not always a failure.
- Medium Error (0x3) on a disk is usually a bad sector. On a RAID or multipath setup it may be correctable; on a single disk it is a ticket to the vendor.
- Ignoring sense data leads to replacing the wrong component or missing a firmware bug.

## Mental Model

```
command → target
         → CHECK CONDITION
         → sense buffer: key / ASC / ASCQ

Common keys:
0x0  No Sense
0x1  Recovered Error
0x2  Not Ready
0x3  Medium Error
0x4  Hardware Error
0x5  Illegal Request
0x6  Unit Attention
0xB  Aborted Command
```

ASC 0x3F / ASCQ 0x0E is a common “reported LUNs data has changed” after a storage reconfiguration.

## Key Commands

```bash
# Recent SCSI errors
dmesg -T | grep -i -E 'sense|scsi|sd |nvme'
journalctl -k -b | grep -i sense

# Decode a specific device
sg_inq /dev/sdX
sg_logs --page=0x2f /dev/sdX   # or vendor pages

# Multipath view
multipath -ll
multipathd show paths

# smartctl still useful for the underlying disk
smartctl -a /dev/sdX
```

Look for lines like:

```
sd 2:0:0:0: [sda] tag#0 Sense Key : Medium Error [current]
Add. Sense: Unrecovered read error
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Application I/O error, dmesg Medium Error | Bad sector or failing disk | sense key 0x3, smartctl |
| Paths flapping, Unit Attention | Storage event, failover, resize | sense 0x6, multipath -ll |
| Illegal Request after firmware update | Command not supported | sense 0x5, vendor notes |
| Not Ready after power-on | Device still spinning up or locked | sense 0x2, wait or unlock |
| Aborted Command under load | Queue full, timeout, or cable | sense 0xB, latency, link errors |
| All paths show same sense | Target-side problem, not HBA | multipath paths, storage logs |

## Investigation Tips

- Capture the full sense line from dmesg before the ring buffer wraps. `journalctl -k --since "1 hour ago"` is better than scrolling.
- Unit Attention is often transient. If it repeats on the same LUN, look at the storage array’s event log, not just the Linux host.
- Medium Error on a multipath device may be masked by the array. Check the array’s own health before you fail a Linux path.
- `sg_decode_sense` (from sg3_utils) turns a raw sense buffer into text when dmesg is truncated.
- Correlate the SCSI host/channel/id/lun with `lsscsi` or `multipath -ll` so you know which physical path or LUN is involved.

## Related Notes

- [[SCSI Error Handling]]
- [[Device Mapper Multipath]]
- [[SMART and Disk Health]]
- [[dmesg Deep Dive]]
- [[iSCSI Operations]]
- [[Fibre Channel and FCoE]]

## Personal Lessons Learned

- A database reported “disk error”. dmesg showed Unit Attention 0x6 / ASC 0x3F after a storage firmware upgrade. No disk was bad. The array had sent a LUN inventory change. The application retry succeeded; the ticket was closed with a note to expect the sense key after storage changes.
- Medium Error on one path of a multipath device. The other path was clean. Replacing the HBA cable fixed it. The disk itself was fine; the sense key pointed at the transport, not the media.
