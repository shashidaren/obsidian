# CPU C-States and Latency

## Concept

C-states are CPU idle power states. C0 is running; deeper states (C1, C1E, C3, C6, C7…) gate clocks and power domains. Wake-up from a deep C-state costs microseconds to tens of microseconds. On a latency-sensitive core that is the difference between a p99 that meets SLO and one that does not.

The OS (intel_idle / acpi_idle) and the BIOS both decide which states are available. A core that looks 90 % idle in `top` can still be spending most of its time in a deep C-state.

## Why it matters

- Network packet processing, database latch spins, and soft-real-time threads see wake-up latency as jitter even when average CPU is low.
- Disabling deep C-states raises idle power and temperature. On a dense VM host that can be the right trade-off; on a laptop or a cold-storage box it is not.
- After a BIOS update or a `tuned` profile change, the available C-states can change without any kernel package update. The latency regression appears with no obvious software change.
- In guests the host’s C-state policy and steal time dominate. Guest `cpupower` rarely helps.

## Mental Model

```
core idle → idle governor chooses deepest allowed C-state
    → deeper state = more power saved, longer exit latency

exit latency (rough order of magnitude)
  C1 / C1E     < 2 µs
  C3 / C6      10–200 µs (platform dependent)
  package C-states (PC3/PC6) can be longer still

What controls it
  BIOS: C-states enable, C1E, package C-state limit
  kernel: intel_idle.max_cstate= , processor.max_cstate=
  runtime: /sys/devices/system/cpu/cpuN/cpuidle/stateM/disable
  tools: tuned latency-performance, cpu-partitioning
```

`turbostat` or `/sys/devices/system/cpu/cpu0/cpuidle/state*/name` + `usage` + `time` shows which states are actually entered.

## Key Commands

```bash
# Available states and residency
ls /sys/devices/system/cpu/cpu0/cpuidle/state*/name
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/name
cat /sys/devices/system/cpu/cpu0/cpuidle/state*/disable
grep . /sys/devices/system/cpu/cpu0/cpuidle/state*/usage

# Disable C6+ on all cores (until reboot)
for i in /sys/devices/system/cpu/cpu*/cpuidle/state*/name; do
  [[ $(cat "$i") =~ C[6-9]|C1E ]] && echo 1 > "${i%/*}/disable"
done

# Or via kernel cmdline (persistent)
# intel_idle.max_cstate=1   or processor.max_cstate=1

# Measure (if turbostat is installed)
turbostat -q -S -i 1
# look at C1/C6 residency and core clocks

# Latency profile
tuned-adm profile latency-performance   # or cpu-partitioning
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Low average CPU, high p99 latency / jitter | Deep C-state exit latency | `cpuidle` residency, `turbostat`, BIOS C-states |
| Latency fine after reboot, degrades later | Idle governor or thermal C-state change | compare state usage before/after |
| Only some cores slow | Per-core C-state or affinity to a deep-idle package | `taskset`, package C-state |
| Guest latency high, host looks idle | Host C-states or steal | host metrics, do not trust guest governor |
| Power or thermals worse after “fix” | Deep C-states disabled everywhere | limit the change to latency cores |
| `state*/disable` does nothing | BIOS locked or intel_idle ignored | cmdline `max_cstate`, BIOS |

## Investigation Tips

- Capture C-state residency *while* the latency problem is happening. A snapshot taken after the spike has passed is useless.
- Pair with [[CPU Frequency Scaling]]. A core in a deep C-state also has to ramp frequency on wake; both contribute.
- On bare metal, `latency-performance` or `cpu-partitioning` tuned profiles are the usual first knob. Confirm they actually disabled the deep states (`cat …/disable`).
- Package C-states (PC6) affect more than one core. Isolating one core is not enough if the package still sleeps.
- In VMs, change the host first. Guest C-state settings are mostly cosmetic.
- After a BIOS or microcode update, re-measure. Vendors quietly change default C-state limits.

## Related Notes

- [[CPU Frequency Scaling]]
- [[CPU Scheduling and Load Average]]
- [[CPU Isolation and Affinity]]
- [[High CPU Runbook]]
- [[Performance Investigation Framework]]
- [[turbostat and Power]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- An API p99 of 8 ms with 4 % CPU turned out to be C6 exit latency on the network softirq cores. Disabling C-states deeper than C1 on those cores dropped p99 to 1.2 ms. Power draw rose 18 W; we accepted it only for that NUMA node.
- A “latency-performance” tuned profile was applied but the BIOS still allowed package C6. The profile only touched the OS view. We had to set the BIOS package C-state limit as well.
