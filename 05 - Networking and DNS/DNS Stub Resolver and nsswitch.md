# DNS Stub Resolver and nsswitch

## Concept

Most applications do not talk to a recursive resolver directly. They call `getaddrinfo()` (or older `gethostbyname()`), which consults `/etc/nsswitch.conf` and then a resolver library. On systemd systems the common path is `nss-resolve` → `systemd-resolved` (listening on 127.0.0.53) or a classic `/etc/resolv.conf` pointing at a remote resolver.

The stub is the local cache and policy point; nsswitch decides the order of sources.

## Why it matters

- “DNS works in dig but not in the application” is almost always nsswitch or a different resolver path (application hard-coded, or NSS module order).
- `systemd-resolved` as a stub can cache negative answers, apply per-link DNS, and do DNSSEC validation. A direct `/etc/resolv.conf` to 8.8.8.8 bypasses all of that.
- Search domains, single-request vs search, and the distinction between `resolve` and `dns` in nsswitch change what names succeed.
- Containers often have a different nsswitch and a different resolv.conf than the host. “It works on the host” does not mean it works in the pod.

## Mental Model

```
application
  → getaddrinfo()
       → nsswitch.conf hosts: line
            → files (/etc/hosts)
            → resolve (systemd-resolved) or dns (classic)
            → mymachines, mdns, etc.
       → if dns: read /etc/resolv.conf (nameserver, search, options)
       → if resolve: talk to 127.0.0.53 (or the resolved socket)
```

`resolvectl status` shows what the stub is actually using. `cat /etc/resolv.conf` shows what classic clients see.

## Key Commands

```bash
# What the system is configured to use
cat /etc/nsswitch.conf | grep hosts
ls -l /etc/resolv.conf
resolvectl status
resolvectl query example.com

# Classic tools (may bypass resolved)
dig example.com
host example.com

# Force a query through the stub
resolvectl query --type=A example.com

# Flush the stub cache
resolvectl flush-caches

# Per-link DNS (common with NetworkManager or systemd-networkd)
resolvectl dns
resolvectl domain
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| dig works, application fails | nsswitch missing `resolve` or `dns`, or application uses its own resolver | nsswitch, strace -e trace=network |
| Intermittent failures after link change | Stale per-link DNS or negative cache | resolvectl status, flush-caches |
| Short names fail | Search domain not set, or ndots too high | resolvectl domain, resolv.conf options |
| DNSSEC validation failures | Stub is validating and the upstream is broken or unsigned | resolvectl status, DNSSEC |
| Container cannot resolve | Different nsswitch or no resolved socket mounted | nsenter, cat /etc/nsswitch.conf inside |
| 127.0.0.53 not listening | systemd-resolved stopped or not installed | systemctl status systemd-resolved |

## Investigation Tips

- Start with `resolvectl status` and `resolvectl query`. If those work and the application does not, the problem is in the application or in nsswitch order.
- `strace -e trace=network,file -p PID` on the failing process shows whether it is talking to 127.0.0.53, to a remote resolver, or reading `/etc/hosts`.
- Negative caching in the stub can hide a just-fixed upstream problem. `resolvectl flush-caches` is cheap and often the first safe action.
- Search domains are powerful and dangerous. A short name that resolves via search can suddenly hit the wrong host after a domain change.
- In containers, check both the nsswitch and whether `/run/systemd/resolve` or the stub is available. Many minimal images only have `files dns`.
- Do not put `systemd-resolved` and a static `/etc/resolv.conf` in conflict. Either use the stub or point resolv.conf at a real resolver and disable the stub.

## Related Notes

- [[systemd-resolved]]
- [[DNS Resolution]]
- [[nsswitch.conf and Name Services]]
- [[Network Namespaces]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- An application “could not resolve its database” while `dig` on the same host worked. nsswitch had `files resolve` but the application was statically linked against an old glibc that ignored nss-resolve. The process was talking to whatever was in resolv.conf at startup.
- A negative cache entry for a newly created record survived for minutes. Flushing the stub cache made the name appear; waiting would have worked eventually but the incident clock was running.
- A container with only `hosts: files dns` and a resolv.conf pointing at the host’s stub failed because the stub was not reachable from the container network namespace. Mounting the resolved socket or using the host network was the fix.
