# SSH Key Lifecycle and Rotation

## Concept

SSH public-key authentication relies on a private key that stays on the client (or in an agent/HSM) and a public key that is authorized on the server (`authorized_keys` or a certificate). Lifecycle covers generation, distribution, rotation, revocation, and the operational difference between raw keys and SSH certificates.

Raw keys are simple but painful at scale. Certificates (signed by an SSH CA) let you set short lifetimes and avoid touching every `authorized_keys` file on rotation.

## Why it matters

- A compromised private key is a permanent credential until every authorized copy is removed. Long-lived keys make that window large.
- Lost or untracked keys become orphaned access after an employee leaves or a laptop is rebuilt.
- Certificate-based SSH reduces the blast radius of a rotation and makes expiry automatic.
- Agent forwarding and unlocked agents turn a single compromised workstation into access to every host the agent can reach.

## Mental Model

```
Client private key (or CA-signed cert)
    → presented during SSH handshake
    → server checks authorized_keys or TrustedUserCAKeys
    → session established

Rotation paths:
  Raw keys: generate new key → update every authorized_keys → remove old
  Certificates: issue short-lived cert from CA → old cert expires by itself
```

`ssh-agent` holds decrypted keys. `SSH_AUTH_SOCK` points at it. Forwarding (`-A` or `ForwardAgent`) exposes that agent to the remote host.

## Key Commands

```bash
# Generate an ed25519 key (preferred)
ssh-keygen -t ed25519 -a 100 -f ~/.ssh/id_ed25519 -C "user@host-$(date +%Y%m%d)"

# Fingerprint and comment
ssh-keygen -l -f ~/.ssh/id_ed25519.pub

# Test which key is offered
ssh -v user@host 2>&1 | grep -E 'Offering|Authentications'

# Agent
ssh-add -l
ssh-add -D          # clear agent (careful)
echo $SSH_AUTH_SOCK

# Certificates (if using an SSH CA)
ssh-keygen -s ca_key -I user-2026-01 -n user -V +1d ~/.ssh/id_ed25519.pub
# then the .pub-cert.pub is presented automatically

# Server side
grep -E '^(AuthorizedKeysFile|TrustedUserCAKeys|RevokedKeys)' /etc/ssh/sshd_config
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| “Permission denied (publickey)” after rotation | new key not in authorized_keys, or old key removed too early | server auth logs, `ssh -v` |
| Key works from one host, fails from another | agent has the key on one machine only | `ssh-add -l`, `SSH_AUTH_SOCK` |
| Certificate rejected | expired, wrong principals, or CA not trusted | cert `-V`, server `TrustedUserCAKeys` |
| Access continues after “revocation” | raw key still in authorized_keys somewhere | grep the key fingerprint fleet-wide |
| Agent forwarding surprises | `ForwardAgent yes` or `-A` used | ssh config, remote `SSH_AUTH_SOCK` |

## Investigation Tips

- Prefer ed25519. Avoid RSA-1024 or DSA. If you must use RSA, 3072+ and modern algorithms only.
- For raw keys, the rotation runbook must include a search for the old public key fingerprint on every host before you declare the old key dead.
- Certificates with a 1-day or 8-hour lifetime make “forgot to rotate” a non-event. See [[SSH Certificates and CA]].
- Never leave an unlocked agent on a shared or jump host. Use `ssh-add -c` (confirm) or hardware-backed keys (FIDO2) when the risk justifies it.
- `authorized_keys` options (`from=`, `command=`, `restrict`) are part of the lifecycle. A key that can only run one command is less dangerous than a full shell key.
- Log the key fingerprint that was accepted (`sshd` LogLevel VERBOSE or the right auth facility) so you can answer “which key was used?” after an incident.

## Related Notes

- [[SSH Hardening and Troubleshooting]]
- [[SSH Certificates and CA]]
- [[SSH Agent and Agent Forwarding]]
- [[FIDO2 SSH Keys]]
- [[sudoers Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- An engineer left and we removed their key from the central jump host. They still had access to three application hosts where the key had been copied manually years earlier. A fleet-wide fingerprint search would have caught it.
- We moved a tier to short-lived SSH certificates. The first week had a few “cert expired mid-session” complaints from long-running tools. Sessions that were already open stayed up; only new connections failed. Documenting that behavior reduced the tickets.
- Agent forwarding was enabled by default in a shared `ssh_config`. A compromised laptop became access to every production host the user could reach. We turned forwarding off by default and required an explicit per-host exception.
