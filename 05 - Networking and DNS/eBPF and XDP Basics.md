# eBPF and XDP Basics

## Concept

eBPF allows running sandboxed programs in the kernel for networking, tracing, and security. XDP (eXpress Data Path) is an eBPF hook at the earliest point in the NIC driver for high-performance packet processing (drop, redirect, modify).

## Why it matters

- XDP can drop DDoS traffic or load-balance before the packet hits the full network stack, saving CPU.
- eBPF tools provide low-overhead observability without strace's impact.
- Modern firewalls, load balancers, and observability stacks use eBPF.
- Misconfigured XDP can blackhole traffic silently.

## Mental Model

```
NIC driver → XDP hook (eBPF program) → drop/pass/redirect/tx
    → if pass, normal stack (tc, netfilter, etc.)

eBPF verifier ensures safety; maps for state.
```

XDP requires driver support (most modern NICs).

## Key Commands

```bash
# Check XDP support
ip link show dev eth0 | grep xdp

# Simple drop example (with bpftool or custom)
# bpftool prog show
# bpftool net show

# Common tools
sudo xdp-loader status
```

For production, use packaged tools like those from Cilium, Cloudflare, or BCC.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Packets dropped unexpectedly | XDP program dropping | `bpftool net`, driver logs |
| High CPU on softirq | XDP not offloaded or inefficient program | ethtool -S, XDP mode |
| Program fails to load | Verifier reject or no support | dmesg, `bpftool` |
| Traffic not hitting XDP | Wrong interface or mode (native vs generic) | `ip link` |
| Map full | Too many flows | Increase map size or GC |

## Investigation Tips

- Start with existing tools before writing custom XDP.
- Use `bpftool` to inspect loaded programs and maps.
- Test XDP in generic mode first (slower but wider support).
- Monitor for verifier errors in journal after load attempts.
- XDP and traditional firewalls can coexist; order matters.

## Related Notes

- [[bcc and eBPF Tools]]
- [[eBPF Deep Dive]]
- [[bpftrace]]
- [[NIC Offloads TSO GSO GRO]]
- [[Troubleshooting Methodology]]
- [[Performance Investigation Framework]]

## Personal Lessons Learned

- An XDP drop program for a DDoS saved the host, but we forgot to unload it after the attack; legitimate traffic from the same range was blackholed until we checked `bpftool`.
- Generic XDP worked in testing but native mode on the production NIC required a driver update.
