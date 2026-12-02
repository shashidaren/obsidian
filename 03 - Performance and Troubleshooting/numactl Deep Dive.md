# numactl Deep Dive

## Concept

`numactl` is the userspace tool that queries NUMA topology and launches a process with a specific CPU and memory binding policy. It reads the same `/sys/devices/system/node` data that the kernel uses and can force local allocation, interleave, or a strict preferred node.

It is the operational counterpart to [[NUMA and Memory Affinity]] and [[numastat Deep Dive]].

## Why it matters

- A multi-socket host with remote memory access pays a latency tax that looks like “the database is slow” until you bind it.
- Automatic NUMA balancing can migrate pages under load and create jitter; an explicit `numactl` policy removes the surprise.
- Containers and VMs frequently hide topology; `numactl -H` on the host is the ground truth.
- Wrong binding (memory on node 1, CPUs on node 0) is worse than no binding.

## Mental Model

```
numactl -H          → topology, distances, free memory per node
numactl --membind=0 --cpunodebind=0 -- command
    → process and its children allocate only on node 0
    → scheduled only on CPUs of node 0

--interleave=all   → round-robin pages across nodes (sometimes better for large shared caches)
--preferred=0      → prefer node 0, fall back if exhausted
--localalloc       → allocate on the node of the CPU that faults the page
```

Policy is inherited across fork/exec unless the child resets it. systemd can set the same policy with `NUMAPolicy=` and `NUMAMask=` without wrapping the binary.

## Key Commands

```bash
# Topology first
numactl -H
numactl --hardware
lscpu | grep -i numa

# Where does this process live?
numastat -p $(pidof postgres)
numactl -s <PID>          # show policy of a running process (if supported)

# Launch bound
numactl --cpunodebind=0 --membind=0 postgres -D /var/lib/pgsql
numactl --interleave=all java -jar app.jar

# systemd drop-in equivalent
# [Service]
# NUMAPolicy=bind
# NUMAMask=0
```

Confirm with `numastat -p` after start. A policy that is set but ignored (cgroup v2, container runtime) shows up immediately as remote pages.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Remote memory still high after numactl | Policy not applied, or cgroup overrides | `numastat -p`, systemd `NUMAPolicy`, container topology |
| Process OOM on one node while others have free RAM | Strict `--membind` and that node is full | `numactl -H`, `numastat -m` |
| Latency worse after binding | Bound to the wrong node relative to the NIC or disk | topology, IRQ affinity, storage NUMA |
| Works from shell, fails under systemd | Unit does not pass the wrapper or uses different policy | `systemctl cat`, `NUMAPolicy=` |
| Cloud VM shows one node | Hypervisor presents flat topology | `numactl -H`; do not force multi-node policy |

## Investigation Tips

- Always run `numactl -H` before any binding change. Distances and free memory per node decide whether binding is worth it.
- Measure with `numastat -p` before and after. If remote drops and latency improves, keep the policy. If not, revert.
- Prefer systemd `NUMAPolicy=` / `CPUAffinity=` for long-running services so the setting is visible in the unit file and survives package updates.
- Interleave is sometimes better for large in-memory caches that are accessed evenly; bind is better for workloads with a clear hot node.
- On Kubernetes, the topology manager and static CPU manager must be enabled before pod-level NUMA requests mean anything. `numactl` inside a pod only sees the cpuset it was given.

## Related Notes

- [[NUMA and Memory Affinity]]
- [[numastat Deep Dive]]
- [[CPU Isolation and Affinity]]
- [[Memory Management]]
- [[Performance Investigation Framework]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A Postgres instance on a two-socket box was 40 % remote. `numactl --membind=0 --cpunodebind=0` plus a matching systemd drop-in cut p99 latency in half. `numastat -p` was the before/after proof.
- I once set `--membind=1` on a host where the NIC IRQs and the storage controller lived on node 0. The database got local memory and remote I/O. Topology first, then bind.
