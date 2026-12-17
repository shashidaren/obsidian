# DNS Negative Caching and TTL

## Concept

DNS resolvers cache positive answers for the TTL and negative answers (NXDOMAIN, NODATA) for a separate, usually shorter, negative TTL. A client or intermediate resolver that has cached “this name does not exist” will keep returning that answer until the negative TTL expires, even after you create the record.

`systemd-resolved`, `dnsmasq`, unbound, and glibc’s nscd all do this.

## Why it matters

- “I just added the DNS record and it still fails” is almost always negative caching, not propagation.
- A low positive TTL does not help if the negative answer is still cached.
- Load balancers and service discovery that rely on fast DNS updates break when negative caches are long.
- Split-horizon or search-domain mistakes produce NXDOMAIN that then sticks.

## Mental Model

```
Query
  → positive cache (TTL from the record)
  → negative cache (SOA minimum or explicit negative TTL)

NXDOMAIN / NODATA
  → cached for the negative TTL (often 300–3600 s)
  → subsequent queries never leave the resolver until that expires

Flush points:
  resolvectl flush-caches
  rndc flush
  systemctl restart systemd-resolved   # blunt
```

The TTL you set on the new A record does not override an existing negative cache entry.

## Key Commands

```bash
# What does this host think right now?
resolvectl query example.com
dig +norecurse example.com @127.0.0.53   # if resolved is local

# Negative caching evidence
dig example.com
# status: NXDOMAIN, then look at the SOA MINIMUM in the AUTHORITY section

# Flush
resolvectl flush-caches          # systemd-resolved
rndc flush                       # BIND
systemctl restart dnsmasq        # if that is the cacher

# See what resolved has cached (limited)
resolvectl statistics
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| New record exists but clients still fail | Negative cache | `dig` from the client, SOA MINIMUM, flush |
| Works from one host, fails from another | Different resolvers / different cache state | Query the same upstream from both |
| Intermittent NXDOMAIN after a delete/recreate | Negative TTL still live | Wait or flush, check negative TTL |
| Search domain produces NXDOMAIN for short names | nsswitch / search list order | [[DNS Stub Resolver and nsswitch]] |
| TTL looks low but changes are slow | Intermediate resolver or negative cache | Trace the actual resolver chain |

## Investigation Tips

- When a record “does not exist” but you just created it, check the negative TTL before you touch the authoritative server again.
- `dig` the name and look at the AUTHORITY SOA. The MINIMUM field is the classic negative TTL.
- Flush the local resolver first (`resolvectl flush-caches`). Then test again. If it still fails, the negative answer is further upstream.
- Do not restart `systemd-resolved` on a busy host just to clear one name if a targeted flush exists.
- Applications that cache DNS themselves (Java, some connection pools) add another layer. The OS flush is not enough for those.

## Related Notes

- [[DNS Resolution]]
- [[systemd-resolved]]
- [[DNS Stub Resolver and nsswitch]]
- [[DNSSEC Operations]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A service discovery change was “not working” for 15 minutes. The negative TTL on the zone was 900 seconds. Flushing the local resolved caches and waiting out the upstream negative cache fixed it. No authoritative change was required.
- An application kept failing after the DNS record was corrected because it had its own negative cache. The OS-level flush was necessary but not sufficient.
