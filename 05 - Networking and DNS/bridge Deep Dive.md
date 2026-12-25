# bridge Deep Dive

## Concept

A Linux bridge is a virtual switch. Interfaces enslaved to it (`master br0`) forward frames at L2. The bridge has its own MAC, can have an IP, and participates in STP unless you turn it off.

It is not a router. It does not look at IP addresses to forward. `br_netfilter` is the optional hook that lets iptables/nftables see bridged traffic. See [[br_netfilter]].

## Why it matters

- Containers, VMs, and `docker0` / `virbr0` are bridges. “The container cannot reach the network” is often a bridge port that is not forwarding, or hairpin mode that is off.
- STP on a bridge that should not run STP causes 30-second delays when a port comes up. That looks like a random network outage on boot.
- `br_netfilter` changes firewall behaviour for bridged packets. Rules you wrote for routed traffic may not apply, or may suddenly apply, depending on the sysctl.

## Mental Model

```
eth0 (slave) ──┐
               ├── br0 (bridge, may have an IP)
eth1 (slave) ──┘
veth-container ─┘

Forwarding decision: MAC table (FDB)
Learning: source MAC of frames that arrive
Flood: unknown unicast, broadcast, multicast
```

Hairpin (`hairpin_mode`) lets a frame that arrived on a port be sent back out the same port. Needed for some container and macvlan setups.

## Key Commands

```bash
# Bridges and their ports
bridge link
ip link show type bridge
bridge fdb show

# Create and enslave
ip link add name br0 type bridge
ip link set dev br0 up
ip link set dev eth0 master br0
ip link set dev eth0 up

# STP
ip link set dev br0 type bridge stp_state 0

# Hairpin on a port
bridge link set dev veth0 hairpin on

# br_netfilter
sysctl net.bridge.bridge-nf-call-iptables
cat /proc/sys/net/bridge/bridge-nf-call-iptables
```

Show the forwarding database:

```bash
bridge fdb show br br0
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Port up, no traffic across bridge | Not enslaved, or bridge DOWN | `bridge link`, `ip link` |
| 30s delay when a VM starts | STP learning/listening | `stp_state`, `bridge link` state |
| Container cannot reach other container on same bridge | Hairpin off, or iptables DROP | hairpin, `nft list ruleset` |
| Firewall rules ignored for bridged traffic | `br_netfilter` off (or on, unexpectedly) | sysctl `bridge-nf-call-*` |
| MAC flapping | Same MAC on two ports, or a loop | `bridge fdb`, STP |
| Bridge has an IP but slaves do not forward | IP is on the bridge (correct) but a slave also has an IP | `ip addr` |

## Investigation Tips

- `bridge link` shows the operational state of each port (forwarding, disabled, etc.). A port that is not forwarding is the problem.
- Turn STP off on a bridge that is not connected to another switch. The 30-second delay is not worth it for a host-local bridge.
- `br_netfilter` is a frequent source of “it works until I enable the firewall”. Know whether it is on before you write rules. See [[br_netfilter]].
- The FDB (`bridge fdb`) tells you which MAC the bridge has learned on which port. A missing entry means the bridge is flooding; a wrong port means a loop or a moved VM.
- In libvirt or Docker, the bridge is managed by them. Manual `ip link` changes may be overwritten on restart. Change the tool’s config, then verify with `bridge link`.

## Related Notes

- [[Bonds Bridges VLANs and ethtool]]
- [[Dummy VETH and Macvlan]]
- [[Network Namespaces]]
- [[ip link Deep Dive]]
- [[nftables Deep Dive]]
- [[systemd-networkd]]
- [[br_netfilter]]

## Personal Lessons Learned

- A KVM host had STP enabled on the bridge that faced the physical switch and on the isolated bridge used for VMs. Every VM boot paused the port for 30 seconds. Guests timed out their DHCP. `stp_state 0` on the VM bridge removed the delay. The physical bridge kept STP.
- Docker containers on the same bridge could not talk to each other after a firewall rollout. `br_netfilter` was on and the FORWARD chain dropped the traffic. The rule was written for routed packets and never matched the bridge case until we looked at the sysctl.
