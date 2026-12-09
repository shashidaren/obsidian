# nice and ionice

## Concept

nice adjusts the CPU scheduling priority of a process (and its children). ionice sets the I/O scheduling class and priority. Both are hints to the kernel about how aggressively a process should compete for CPU or disk.

They are useful for background jobs that must not starve interactive or latency-sensitive work, and for temporarily lowering the impact of a runaway process.

## Why it matters

- A backup or find that runs at normal priority can push interactive latency or database query times into the alert range.
- ionice best-effort or idle class keeps bulk I/O from filling the request queue ahead of foreground reads.
- Changes are per-process and reversible. They do not require a reboot or a profile switch.
- Containers and systemd units have their own ways to set the same knobs (CPUWeight, IOWeight, Nice=, IOSchedulingClass=).

## Mental Model

```
nice -n 19 command     → lowest CPU priority (higher number = nicer = lower priority)
nice -n -20 command    → highest (requires root or cap)

ionice -c 3 command    → idle I/O class (only when disk is idle)
ionice -c 2 -n 7 command → best-effort, lowest priority
ionice -c 1 -n 0 command → realtime I/O (dangerous)
```

The kernel’s CFS scheduler and the I/O scheduler honour these values. They are not hard limits; a very busy system can still delay even a high-priority process.

## Key Commands

```bash
# Start a command with lower CPU priority
nice -n 19 rsync -a /data /backup

# Change a running process
renice -n 10 -p <PID>
renice -n 10 -u backupuser

# I/O class
ionice -c 3 -p <PID>          # idle
ionice -c 2 -n 7 -p <PID>     # best-effort low
ionice -p <PID>               # show current

# systemd unit
# Nice=10
# IOSchedulingClass=best-effort
# IOSchedulingPriority=7

# Verify
ps -eo pid,ni,comm | head
iotop -o
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Background job still impacts latency | nice/ionice not applied, or class ignored | `ps -o ni`, `ionice -p`, scheduler |
| ionice has no effect | mq-deadline or none scheduler, or cgroup | `/sys/block/*/queue/scheduler`, cgroup v2 |
| Cannot set negative nice | missing capability or non-root | `capsh`, run as root |
| Unit ignores Nice= | drop-in not loaded, or Type= wrong | `systemctl cat`, `daemon-reload` |
| Realtime I/O starves everything | -c 1 used on a busy disk | change to best-effort or idle |

## Investigation Tips

- Check the actual nice and ionice of the offending process before you assume the scheduler is broken.
- On blk-mq with none or mq-deadline, ionice classes have limited effect. The cgroup IO controller is more reliable on modern systems.
- For systemd services, set Nice= and IOSchedulingClass= in the unit (or a drop-in) rather than wrapping the ExecStart with nice/ionice.
- Combine with `timeout` or `RuntimeMaxSec=` so a low-priority job cannot run forever.

## Related Notes

- [[CPU Scheduling and Load Average]]
- [[I/O Schedulers and blk-mq]]
- [[systemd Units]]
- [[Processes and Threads]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A nightly rsync was pushing database p99 latency over the SLO. `nice -n 19` plus `ionice -c 3` on the rsync (and the same settings in its systemd unit) dropped the impact without changing the backup window.
- ionice appeared to do nothing until I noticed the device was using the none scheduler under blk-mq. Moving the job into a cgroup with IOWeight=10 was the fix that stuck.
