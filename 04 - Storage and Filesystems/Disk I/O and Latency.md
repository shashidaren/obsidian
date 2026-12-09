# Disk I/O and Latency

## Concept

Disk I/O latency is the time from a request being issued until it completes. High latency with low throughput usually means the device is saturated, the queue is deep, or the underlying storage (SAN, cloud volume, RAID rebuild) is slow. High throughput with high latency means the application is issuing large or many requests and waiting.

iostat, sar, and blktrace show different views of the same path: application → page cache or direct I/O → block layer → device.

## Why it matters

- “The disk is 100 % busy” is not the same as “the application is waiting”. await and aqu-sz tell you about queuing.
- Cloud volumes and multipath devices hide the real device. You must look at the right device node.
- A RAID rebuild or snapshot can raise latency for everything on the same spindles or SSD without the application changing.
- Direct I/O bypasses the page cache; buffered I/O can look fast until memory pressure appears.

## Mental Model

```
application read/write
    → VFS / page cache (or O_DIRECT)
        → block layer (request queue, scheduler)
            → device (or multipath / md / dm)
                → physical disk / SAN / cloud volume
```

`await` is average time in the queue + service time. A sudden rise in await with steady throughput usually means the device got slower or the queue got deeper.

## Key Commands

```bash
# Live view
iostat -x 1
iostat -xdm 1          # device mapper / multipath aware on some versions
sar -d 1 10

# Historical
sar -d -f /var/log/sa/sa$(date +%d)

# Per-process
iotop -o
pidstat -d 1

# Block layer detail (when iostat is not enough)
blktrace -d /dev/sda -o - | blkparse -i -
# or iowatcher for a visual

# Device queue and scheduler
cat /sys/block/sda/queue/scheduler
cat /sys/block/sda/queue/nr_requests
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| High await, low %util | device slow or deep queue | iostat await, aqu-sz; dmesg for errors |
| High %util, low throughput | small I/Os or random pattern | iostat rkB/s, rareq-sz |
| Latency spikes every few hours | RAID scrub, snapshot, or backup | mdadm, LVM, cloud console |
| Only one mount slow | wrong device, or that filesystem | df, lsblk, iostat on the right dev |
| Buffered writes fast, then stall | dirty writeback | vm.dirty_*, [[Dirty Writeback and vm.dirty]] |
| Multipath device slow, path fine | one path degraded | multipath -ll, [[Device Mapper Multipath]] |

## Investigation Tips

- Start with `iostat -x 1`. Look at await, svctm (or aqu-sz), and %util together. High await + high aqu-sz = queuing.
- Identify the real device. `lsblk -o NAME,TYPE,MOUNTPOINT,PKNAME` and multipath maps. iostat on the wrong node lies.
- Compare to a known-good period with sar. A sudden change after a deploy or a storage event is a clue.
- For application-level waits, pair with `pidstat -d` or `iotop` to see which process is issuing the I/O.
- Cloud and SAN latency often requires the provider’s metrics. Host iostat shows the symptom; the array shows the cause.

## Related Notes

- [[I/O Schedulers and blk-mq]]
- [[iostat Deep Dive]]
- [[sar and sysstat]]
- [[Device Mapper Multipath]]
- [[Dirty Writeback and vm.dirty]]
- [[fio and Storage Benchmarking]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A “random 200 ms stalls” ticket was a cloud volume whose IOPS limit had been hit. iostat showed high await and aqu-sz while %util stayed moderate. The provider graph confirmed the throttle.
- I kept looking at /dev/sda while the database was on /dev/mapper/mpatha. The real device was fine; the multipath layer had one degraded path. `multipath -ll` ended it.
