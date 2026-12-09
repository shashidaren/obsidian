# tuned and Power Profiles

## Concept

tuned is a daemon that applies predefined or custom profiles to adjust CPU governor, disk scheduler, network buffers, and other sysctls for a workload. Power profiles (balanced, powersave, performance) are the user-facing layer on many desktop and some server distributions; tuned is the engine underneath on RHEL-family systems.

## Why it matters

- A “slow after reboot” server is often running the powersave or balanced profile instead of throughput-performance or latency-performance.
- Profiles change dozens of knobs at once. Debugging one sysctl without knowing the active profile wastes time.
- Virtual machines and containers inherit or ignore host profiles differently; the guest may still be throttled.
- Switching profiles is a reversible change you can test during an incident.

## Mental Model

```
tuned daemon
    → active profile (throughput-performance, latency-performance, powersave, …)
        → sets governor, elevator, sysctls, udev rules
            → visible in /sys and sysctl

powerprofilesctl / tuned-adm
    → selects the profile
        → tuned applies it
```

The profile is a bundle. Individual `sysctl` or `cpupower` changes can be overwritten on the next profile switch or reboot.

## Key Commands

```bash
# Active profile
tuned-adm active
tuned-adm list
powerprofilesctl get          # on systems that use it

# Switch (temporary until reboot unless made default)
tuned-adm profile throughput-performance
tuned-adm profile latency-performance
tuned-adm profile powersave

# Recommend based on detected hardware
tuned-adm recommend

# Verify what changed
cpupower frequency-info
cat /sys/block/sda/queue/scheduler
sysctl vm.swappiness net.core.somaxconn

# Logs
journalctl -u tuned -n 50 --no-pager
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Low clocks, high latency | powersave or balanced profile | `tuned-adm active`, `cpupower` |
| Disk scheduler not what you set | profile overwrote it | active profile, `/sys/block/*/queue/scheduler` |
| Changes lost after reboot | profile not set as default, or cloud-init reset | `tuned-adm active`, cloud-init logs |
| Guest still slow after host profile change | guest has its own tuned/governor | check inside the VM |
| Profile switch does nothing | tuned not running or masked | `systemctl status tuned` |
| Unexpected sysctl values | profile + manual override conflict | `tuned-adm active`, drop-ins |

## Investigation Tips

- Run `tuned-adm active` early in any performance incident. It explains a surprising number of “the sysctl I set is gone” tickets.
- `throughput-performance` and `latency-performance` are the usual server choices. powersave is rarely correct for production.
- After switching, confirm the governor and a couple of key sysctls actually changed before you declare victory.
- On cloud images, cloud-init or the hypervisor may re-apply a profile. Check both.
- Custom profiles live in `/etc/tuned`. A drop-in or a new profile is cleaner than fighting the active one with ad-hoc sysctls.

## Related Notes

- [[CPU Frequency Scaling]]
- [[CPU C-States and Latency]]
- [[I/O Schedulers and blk-mq]]
- [[sysctl and Resource Limits]]
- [[turbostat and Power]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A database host was “mysteriously slow” after a kernel update. `tuned-adm active` showed powersave. Switching to throughput-performance restored the expected clocks. The update had reset the profile.
- I spent an hour chasing a sysctl that kept reverting. It was part of the latency-performance profile. Once I knew the profile owned it, the fight ended.
