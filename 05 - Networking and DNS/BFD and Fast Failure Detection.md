# BFD and Fast Failure Detection

## Concept

Bidirectional Forwarding Detection (BFD) is a lightweight protocol that two systems use to confirm the path between them is still alive. It runs over UDP (or sometimes encapsulated) and fails much faster than the hello timers of BGP, OSPF, or a simple ping. When BFD declares the session down, the routing protocol or the application can withdraw routes or fail over without waiting for a multi-second or multi-minute timeout.

## Why it matters

- A link that is up at L2 but black-holes L3 traffic (bad optic, wrong MTU after a change, ACL that drops only large packets) will not fail a BGP hold timer quickly. BFD notices in tens or hundreds of milliseconds.
- Anycast and ECMP setups rely on fast detection so that a dead path is removed before clients time out.
- Slow failure detection turns a brief blip into a prolonged outage because the control plane still believes the peer is reachable.
- BFD itself can flap if the thresholds are tighter than the real jitter or if the control CPU is overloaded. Aggressive timers on a busy router create their own incidents.

## Mental Model

```
two peers agree on
    detection multiplier × desired min tx/rx interval
        → failure time ≈ multiplier × interval

BFD packets (small UDP)
    → if N consecutive packets missing
        → session Down
            → routing protocol tears down adjacency / withdraws
            → or an application script fails over

Async mode is the common one: each side sends at its rate and expects the other to do the same.
```

BFD does not carry routes. It only answers “is this neighbor still there?”. The routing protocol (or FRR, or a custom health check) decides what to do with that answer.

## Key Commands

```bash
# FRR / common Linux
sudo vtysh -c "show bfd peers"
sudo vtysh -c "show bfd peers details"

# Kernel / iproute2 BFD (where present)
ip link show type bfd 2>/dev/null || true

# Packet view — confirm the UDP is actually flowing
sudo tcpdump -ni any udp port 3784 or udp port 3785 -c 20

# Routing protocol side
sudo vtysh -c "show ip bgp neighbors <peer> | include BFD"
sudo vtysh -c "show ip ospf neighbor detail"
```

Typical desired intervals are 50–300 ms with a multiplier of 3. Sub-50 ms is usually reserved for controlled environments with dedicated forwarding hardware.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| BGP/OSPF drops the moment BFD is enabled | Timer too aggressive, or BFD packets filtered | `tcpdump` on 3784/3785, raise interval |
| Session stays Up while traffic is black-holed | BFD not actually enabled on that neighbor, or single-hop only | `show bfd peers`, confirm the protocol is using it |
| Constant flaps | Control-plane CPU, or path jitter > timer | `top`, interface errors, raise multiplier |
| Works on one side only | Asymmetric filtering or TTL security | Capture on both ends |
| No BFD packets at all | Firewall, VRF, or wrong source address | `ss -ulpn`, `ip route get` to the peer |
| Failover still slow | BFD is Up but the protocol is not configured to use it | neighbor config, `show ... | include BFD` |

## Investigation Tips

- Capture first. If you do not see BFD packets in both directions, the session cannot be healthy no matter what the CLI says.
- Compare the configured interval with the observed packet spacing in the capture. A “50 ms” session that is actually sending every 500 ms will fail the multiplier.
- When a routing adjacency drops, check BFD status at the same timestamp in the logs. Many “BGP hold timer expired” events are really BFD having already gone Down.
- On a Linux host that is also doing a lot of softirq or conntrack work, BFD can be starved. Look at `softirqs` and CPU before you blame the network.
- Multi-hop BFD needs explicit configuration and usually a higher interval. Treating it like single-hop is a common source of flaps.
- After you change timers, confirm both sides agreed. One side at 50 ms and the other at 1 s produces confusing behavior.

## Related Notes

- [[FRR and Dynamic Routing]]
- [[Routing]]
- [[Policy Based Routing]]
- [[TCP IP Troubleshooting Model]]
- [[Path MTU Discovery and Blackholes]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- Enabling BFD with 50 ms / multiplier 3 on a pair of VMs that shared a busy hypervisor made the BGP session flap every few minutes under load. Raising it to 300 ms stopped the flaps and the failover was still far faster than the old 180 s hold timer.
- A “link is up” ticket was a one-way ACL that dropped UDP 3784. OSPF hellos (multicast) still worked for a while; BFD did not. The capture on the wire was the only thing that showed the asymmetry.
- We had BFD configured but the BGP neighbor statement did not reference it. The session stayed up for the full hold time after a fiber cut. The config looked correct until someone compared it to a working peer.
