# nsswitch.conf and Name Services

## Concept

`/etc/nsswitch.conf` tells the C library which sources to consult for hosts, users, groups, services, and other databases. The order and the actions (`[SUCCESS=return]`, `[NOTFOUND=continue]`) decide whether a local file, DNS, SSSD, or LDAP answers first.

A wrong line turns “user not found” into a multi-second DNS timeout, or makes every login hit a dead LDAP server.

## Why it matters

- Login, sudo, and `id` hang or fail when the first source is unreachable and the action is not `continue`.
- `getent hosts` and application DNS lookups follow `hosts:` ; a missing `files` or wrong `dns` order breaks split-horizon or local overrides.
- Containers and chroots inherit the host nsswitch; a host that uses SSSD can make a minimal container unable to resolve anything.
- After SSSD or LDAP outages the local `files` fallback is the only thing that keeps root and system accounts working.

## Mental Model

```
getpwnam / getgrnam / gethostbyname
    → nsswitch.conf line for that database
    → try each source in order
    → SUCCESS=return stops
    → NOTFOUND=continue tries next
    → UNAVAIL / TRYAGAIN behaviour is configurable
```

Common lines:

```
passwd:     files sss
group:      files sss
hosts:      files dns myhostname
```

`files` = `/etc/passwd`, `/etc/hosts`, etc. `sss` = SSSD. `dns` = the resolver.

## Key Commands

```bash
# What is configured
grep -E '^(passwd|group|hosts|services|shadow):' /etc/nsswitch.conf

# Test resolution the same way applications do
getent passwd root
getent passwd someuser
getent hosts example.com
getent group sudo

# Timing
time getent passwd someuser

# SSSD status if used
systemctl status sssd
sssctl user-show someuser
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Login hangs 30s then fails | First source (sss/ldap) times out, no continue | nsswitch line, SSSD logs, `time getent` |
| Local user works, domain user does not | `files` only, or sss not listed | nsswitch, SSSD online status |
| `getent hosts` ignores /etc/hosts | `hosts: dns files` (dns first) | order |
| Container cannot resolve | Inherited nsswitch expects sss that is not in the image | host nsswitch vs container |
| sudo asks for password on NOPASSWD user | group lookup failed, fell through to wrong source | `getent group`, nsswitch group line |

## Investigation Tips

- Always `time getent` the failing lookup. A multi-second delay points at a dead remote source, not a missing local entry.
- After changing nsswitch, no daemon restart is required for most lookups; new processes pick it up.
- `files` should almost always be first for passwd/group so local recovery accounts work when the network is gone.
- In containers prefer a simple `hosts: files dns` and do not depend on host SSSD.
- SSSD can cache; a stale negative cache looks like “user does not exist” until the cache expires or is cleared (`sss_cache -E`).

## Related Notes

- [[SSSD and Central Identity]]
- [[LDAP Client Operations]]
- [[DNS Resolution]]
- [[Users Groups and Permissions]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A host that had `passwd: sss files` (sss first) became un-loginable for local accounts during an SSSD outage because the timeout was long and the action did not continue quickly. Putting `files` first and a short SSSD timeout fixed recovery.
- An application container copied the host nsswitch that listed `sss`. Inside the container `getent` hung. The image had no SSSD. A minimal nsswitch in the image was the fix.
