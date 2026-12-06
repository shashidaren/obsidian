# sshd_config Deep Dive

## Concept

`sshd_config` (and its `Include` fragments) is the server-side policy for authentication, exposure, and session behavior. `sshd -T` shows the effective configuration after all includes and Match blocks. The running daemon only picks up changes on reload (`systemctl reload sshd` or `kill -HUP`).

## Why it matters

- PasswordAuthentication no is the single highest-leverage hardening change on an internet-facing host.
- MaxStartups and MaxAuthTries turn a brute-force campaign or a misbehaving monitoring script into a self-DoS for legitimate users.
- AllowUsers / AllowGroups and Match blocks are how you stop a compromised key from being useful on every host.
- A syntax error in an included file can leave sshd running the previous config until the next restart, or fail the restart entirely.

## Mental Model

```
/etc/ssh/sshd_config
  ├── global directives
  ├── Include /etc/ssh/sshd_config.d/*.conf   (order matters)
  └── Match User/Group/Address/LocalAddress
        └── overrides that apply only to that match

sshd -T          # effective config, sorted, after includes and defaults
reload           # applies most changes without dropping existing sessions
restart          # required for Port, ListenAddress, some cryptographic changes
```

Match blocks are evaluated in order; the first match wins for overlapping settings. Put the most specific Match last if you want it to override.

## Key Commands

```bash
# Effective config (the only source of truth)
sshd -T | grep -E 'passwordauthentication|permitrootlogin|pubkeyauthentication|allowusers|allowgroups|maxstartups|maxauthtries|port|listenaddress|usepam|challengeresponseauthentication'

# Syntax check before reload
sshd -t && systemctl reload sshd

# What is listening and who is connected
ss -tlnp | grep sshd
ss -tnp | grep ':22'

# Client-side confirmation of what the server offered
ssh -vvv -o PreferredAuthentications=publickey user@host

# Recent auth failures
journalctl -u sshd --since '1 hour ago' | grep -E 'Failed|Invalid|MaxStartups|Connection closed'
```

Typical hardened fragment (`/etc/ssh/sshd_config.d/99-hardening.conf`):

```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin prohibit-password
PubkeyAuthentication yes
MaxAuthTries 3
MaxStartups 10:30:100
AllowGroups ssh-users
UseDNS no
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Permission denied (publickey) after hardening | PasswordAuthentication no and no key offered | `ssh -vvv`, `sshd -T`, client IdentitiesOnly |
| Connection refused after edit | syntax error; sshd failed to start | `sshd -t`, journalctl -u sshd |
| Changes ignored | forgot reload, or Include order, or Match | `sshd -T`, `systemctl reload`, ls sshd_config.d |
| Too many authentication failures | MaxAuthTries hit by many keys | client IdentitiesOnly yes + IdentityFile |
| MaxStartups dropped connections | brute force or connection storm | journalctl, fail2ban, raise only as temporary |
| Works from console, fails remote | AllowUsers/AllowGroups or firewall | `sshd -T`, `id`, nft/firewalld |
| Root login still works | PermitRootLogin yes or Match exception | `sshd -T | grep permitroot` |
| Hang after password prompt | UseDNS yes and reverse DNS slow/missing | UseDNS no, then reload |

## Investigation Tips

- Always run `sshd -t` before reload. A bad include leaves the old config running.
- `sshd -T` is the effective view. Reading the main file misses Include fragments and compiled-in defaults.
- Keep a second session or console open while testing. Lockouts from AllowUsers or a failed restart are common.
- Client `IdentitiesOnly yes` prevents the client from offering every key in the agent and tripping MaxAuthTries.
- After changing authentication methods, test both the expected success path and the expected failure path from a second host.
- Match blocks can silently override globals. If a setting “doesn’t stick”, look for a Match that applies to the user or source IP.

## Related Notes

- [[SSH Hardening and Troubleshooting]]
- [[SSH Key Lifecycle and Rotation]]
- [[SSH Certificates and CA]]
- [[fail2ban Operations]]
- [[Users Groups and Permissions]]
- [[PAM]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- The most common post-hardening outage is PasswordAuthentication no plus a user who never had a key loaded in the agent. `-vvv` shows “no mutual signature algorithm” or simply no publickey offered.
- An Include file with a syntax error was ignored on reload; the daemon kept the previous good config. The next full restart failed and locked remote access until console recovery. `sshd -t` is now mandatory in the change procedure.
- A monitoring probe opened dozens of connections per second and tripped MaxStartups. Raising the limit hid the probe bug. Fix the probe, then tune MaxStartups.
