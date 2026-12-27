# KSM and Memory Deduplication

## Concept

Kernel Same-page Merging (KSM) scans memory for identical pages and merges them into a single copy-on-write page. It is most useful on hosts that run many similar virtual machines or containers whose guest kernels and libraries are nearly identical. The trade-off is CPU spent scanning and the risk that a write storm (or an attacker) forces the pages to split again, producing a sudden memory spike.

## Why it matters

- On a dense VM host, KSM can reclaim tens of percent of RAM that would otherwise be duplicated. That is real capacity.
- The same mechanism can hide a memory leak until the pages diverge, then the host OOMs with little warning.
- KSM scanning is not free. On a CPU-constrained box it shows up as system time in `ksmd`.
- Some security-sensitive workloads disable KSM because shared pages can be a side-channel concern. Know whether your policy allows it before you turn it on.

## Mental Model

```
ksmd (kernel thread)
    → scans pages marked MADV_MERGEABLE (or all, if configured)
    → finds identical content
        → replaces with one shared COW page
    → a write to any sharer
        → break the share, allocate a private copy

/sys/kernel/mm/ksm/
    → run, pages_to_scan, sleep_millisecs, pages_sharing, pages_shared
```

QEMU/KVM usually advises pages with `MADV_MERGEABLE`. Plain processes do not participate unless they opt in or you change the sysfs defaults.

## Key Commands

```bash
# Is it even running?
cat /sys/kernel/mm/ksm/run
# 0 = stop, 1 = run, 2 = unmerge

# Current savings and activity
grep -E 'pages_shared|pages_sharing|pages_unshared|pages_volatile|full_scans' /sys/kernel/mm/ksm/*

# How hard is it working?
ps -eo pid,comm,pcpu | grep ksmd
cat /proc/$(pidof ksmd)/status | grep -E 'voluntary|nonvoluntary'

# Turn it on (and make it persistent via a unit or sysctl-equivalent script)
echo 1 > /sys/kernel/mm/ksm/run

# Emergency unmerge
echo 2 > /sys/kernel/mm/ksm/run
```

`pages_sharing` is the interesting number: how many pages are currently backed by a shared copy.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Memory suddenly jumps, OOM | Many pages unshared at once (patch storm, attack, or workload change) | ksm pages_*, `dmesg`, recent deploys |
| High system CPU, `ksmd` visible | Scan rate too aggressive | `pages_to_scan`, `sleep_millisecs` |
| No savings on a VM host | Guests not advising mergeable, or KSM stopped | `run`, QEMU version, `pages_sharing` |
| Latency blips every few seconds | Scanner walking large regions | lower `pages_to_scan` |
| Security finding flags KSM | Policy or side-channel concern | confirm with the security owner before enabling |

## Investigation Tips

- Baseline `pages_sharing` and free memory with KSM off, then on, under the real VM mix. A lab with one VM will show almost nothing.
- If the host OOMs, check whether `pages_sharing` dropped sharply in the same window. That is the unmerge signature.
- Do not enable KSM on a host that is already CPU-saturated. The scanner will make the saturation worse.
- After a mass guest update (all VMs pull the same new kernel), expect a temporary unmerge followed by re-merge. Plan capacity for the dip.
- Persist the `run` setting. A reboot that leaves KSM off looks like a mysterious capacity regression.
- For pure container hosts with highly diverse images, the win is usually smaller than on a KVM fleet of similar guests. Measure before you rely on it.

## Related Notes

- [[Memory Management]]
- [[Swap and OOM Killer]]
- [[NUMA and Memory Affinity]]
- [[Steal Time and Hypervisor Accounting]]
- [[Pressure Stall Information]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A KVM host that had been stable for months OOMed the night a configuration-management run updated every guest kernel. KSM unshared tens of GB in a few minutes. We now stage those updates and watch `pages_sharing` during the window.
- I enabled KSM on a build host that ran completely different container images. `ksmd` used a core and `pages_sharing` stayed near zero. Turning it back off was the correct fix.
- A security review asked us to disable KSM on a multi-tenant hypervisor. The capacity plan had quietly depended on the 20% savings. We had to add RAM before we could turn the scanner off without risking the existing VMs.
