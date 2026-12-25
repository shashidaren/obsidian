# br_netfilter

## Concept

`br_netfilter` is the kernel module that makes bridged frames visible to the iptables/nftables hooks. Without it, a bridge forwards frames at L2 and the netfilter hooks never see them. With it, bridged packets are processed by the FORWARD chain (or the equivalent nft hook) as if they were routed.

It is controlled by sysctls under `/proc/sys/net/bridge/`.

## Why it matters

- Docker, libvirt, and many container setups rely on it (or explicitly disable it). A firewall rule that “should” block traffic between containers does nothing if the module is unloaded.
- Enabling it unexpectedly can make existing FORWARD policy DROP start killing bridge traffic that previously passed.
- The opposite is also true: traffic you thought was firewalled is not, because the bridge never hit netfilter.
- Conntrack entries for bridged flows only appear when `br_netfilter` is active.

## Mental Model

```
frame arrives on bridge port
    → FDB lookup
    → if br_netfilter loaded AND call-iptables=1
         → run through netfilter FORWARD
         → conntrack
    → otherwise pure L2 forward
```

Sysctls:

- `net.bridge.bridge-nf-call-iptables`
- `net.bridge.bridge-nf-call-ip6tables`
- `net.bridge.bridge-nf-call-arptables`

Default after loading the module is usually 1.

## Key Commands

```bash
# Is the module loaded?
lsmod | grep br_netfilter
modprobe br_netfilter

# Current behaviour
sysctl net.bridge.bridge-nf-call-iptables
sysctl net.bridge.bridge-nf-call-ip6tables

# Persist
echo 'net.bridge.bridge-nf-call-iptables=1' > /etc/sysctl.d/99-br-netfilter.conf
sysctl --system

# Confirm conntrack sees bridge flows
conntrack -L | head
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Containers on same bridge cannot talk | FORWARD DROP + br_netfilter on | `sysctl`, `nft list ruleset`, `bridge link` |
| Firewall rules do not apply to bridged traffic | Module not loaded or call-*=0 | `lsmod`, sysctl |
| Sudden breakage after enabling firewall | br_netfilter now active | journal, sysctl before/after |
| Conntrack empty for local bridge flows | br_netfilter off | `conntrack -L`, module |
| Hairpin + netfilter interaction | Unexpected DROP on same-port | hairpin mode, logs |

## Investigation Tips

- Always check `lsmod | grep br_netfilter` and the three sysctls before assuming a bridge is “unfirewalled”.
- Docker sets these via its own daemon.json or iptables. Changing the sysctl under Docker can be overwritten.
- On a pure L2 bridge that must not be filtered, explicitly set the call-* sysctls to 0 and do not load the module if you can avoid it.
- After changing the sysctl, existing conntrack entries remain. Flush only if you understand the impact.
- Compare `bridge fdb` (L2) with `conntrack -L` (L3/L4) to see whether netfilter is in the path.

## Related Notes

- [[bridge Deep Dive]]
- [[Bonds Bridges VLANs and ethtool]]
- [[nftables Deep Dive]]
- [[firewalld Deep Dive]]
- [[nf_conntrack and Connection Tracking]]
- [[Dummy VETH and Macvlan]]

## Personal Lessons Learned

- A Kubernetes node had `br_netfilter` loaded by kube-proxy. A new FORWARD policy of DROP broke pod-to-pod traffic on the bridge until we added explicit allow rules. The previous “it just works” was because the module was not loaded on the old image.
- Disabling `bridge-nf-call-iptables` “to make the bridge faster” removed the only place the security team’s rules were enforced. The change was rolled back after a vulnerability scan flagged open container ports.
