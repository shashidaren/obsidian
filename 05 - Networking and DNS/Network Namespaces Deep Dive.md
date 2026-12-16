# Network Namespaces Deep Dive

## Concept

A network namespace gives a process its own network stack: interfaces, routing table, iptables/nftables rules, sockets, and `/proc/net`. The host has the initial namespace; containers, `ip netns`, and some systemd services create additional ones.

Traffic does not cross namespaces unless you explicitly connect them (veth pairs, macvlan, or by moving a physical device).

## Why it matters

- “The service is listening but I cannot connect from the host” is often a namespace mismatch. `ss` on the host does not see sockets in another namespace.
- Debugging a container network problem from the host without entering the namespace shows the wrong routes, the wrong firewall, and the wrong DNS.
- veth pairs and bridges are the usual way to plumb a namespace to the outside world. A missing or down veth end looks like a routing problem.
- `ip netns` namespaces persist until deleted; a leftover namespace can hold addresses or rules that surprise you later.

## Mental Model

```
host (init netns)
  ├── physical/bond/bridge interfaces
  ├── host routing table
  └── veth-host  ←——→  veth-ns   (namespace)
                           ├── namespace routing table
                           ├── namespace firewall
                           └── application sockets
```

`nsenter -t PID -n` or `ip netns exec NAME` runs a command inside the target namespace. `ip -n NAME` is the short form for many ip commands.

## Key Commands

```bash
# List persistent namespaces
ip netns list

# Run a command inside a namespace
ip netns exec myns ip addr
ip netns exec myns ss -lntp
ip netns exec myns ping -c 3 8.8.8.8

# Enter via a process (works for containers)
nsenter -t $(docker inspect -f '{{.State.Pid}}' mycontainer) -n ip route

# Create / delete
ip netns add testns
ip netns del testns

# Move an interface into a namespace
ip link set eth1 netns testns
ip netns exec testns ip link set eth1 up
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `ss` on host shows nothing, container is listening | Different namespace | nsenter or ip netns exec + ss |
| Cannot ping from namespace | No route, down interface, or firewall in the namespace | ip route, ip link, nft list ruleset inside |
| veth one end up, other down | Peer not brought up, or moved incorrectly | ip link show, both ends |
| DNS fails only inside namespace | resolv.conf or nsswitch different, or no route to resolver | cat resolv.conf inside, resolvectl |
| Address conflict after restart | Leftover namespace or interface | ip netns list, ip addr |
| `ip netns exec` fails “No such file” | Namespace not mounted in /var/run/netns | ls /var/run/netns, ip netns list |

## Investigation Tips

- Always confirm which namespace you are looking at. `ip route` and `ss` are namespace-local.
- For containers, `nsenter -t PID -n` is more reliable than assuming `ip netns` knows about them (Docker/Podman often do not register with `ip netns`).
- Check both ends of a veth. One end can be up while the other is down or has no address.
- Firewall rules inside the namespace are independent. A host `nft` allow does not affect the namespace.
- DNS: the namespace may have its own `/etc/resolv.conf` bind-mounted. What the host resolver does is irrelevant.
- Clean up test namespaces. They survive logout and can exhaust resources or hold IP addresses.

## Related Notes

- [[Network Namespaces]]
- [[Dummy VETH and Macvlan]]
- [[Bonds Bridges VLANs and ethtool]]
- [[DNS Stub Resolver and nsswitch]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A container “could not reach the database”. From the host, the database port was open and routes looked fine. Inside the container namespace there was no default route; the veth peer on the bridge was down. `nsenter` showed it in ten seconds.
- I spent twenty minutes debugging `nft` rules on the host. The drop was happening in the container’s own table. Namespaces have their own netfilter.
- A leftover `ip netns` from a test held the only free address in a small subnet. New containers failed to start with “address already in use”. `ip netns del` fixed it.
