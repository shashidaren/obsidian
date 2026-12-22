# SSH Key Lifecycle and Rotation

## Concept

SSH keys are long-lived credentials. A key that is never rotated, never scoped, and never revoked is a standing ticket into every host that trusts it. Lifecycle covers generation, distribution, authorized_keys hygiene, rotation without lockout, and revocation.

## Why it matters

- A compromised laptop or CI runner with an unrestricted key is a fleet-wide incident.
- Shared team keys make attribution and revocation impossible.
- `authorized_keys` that grows forever eventually contains keys for people who left years ago.
- Rotation done badly (remove old key before new key is tested) is a self-inflicted outage.

## Mental Model

```
generate (ed25519, comment = user@host, passphrase or cert)
    → install to target authorized_keys (or sign with CA)
    → test from a second session
    → remove old key only after new key works
    → revoke / remove from all authorized_keys and CA
```

Prefer certificates over raw keys when the fleet is large enough that `authorized_keys` management becomes the outage. See [[SSH Certificates and CA]].

## Key Commands

```bash
# Generate a new key (do not reuse the old private key)
ssh-keygen -t ed25519 -C "user@$(hostname)-$(date +%Y%m%d)" -f ~/.ssh/id_ed25519_new

# Show fingerprints of installed keys
ssh-keygen -l -f ~/.ssh/authorized_keys
ssh-keygen -l -f /etc/ssh/ssh_host_ed25519_key.pub

# Test the new key without removing the old one
ssh -i ~/.ssh/id_ed25519_new -o IdentitiesOnly=yes user@host

# Find where a public key is trusted
grep -l 'AAAAC3NzaC1lZDI1NTE5' /home/*/.ssh/authorized_keys /root/.ssh/authorized_keys 2>/dev/null

# Certificate path (preferred at scale)
ssh-keygen -s ca_user -I user@example -n user,admin -V +52w id_ed25519.pub
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Permission denied after rotation | new key not in authorized_keys, or old key already removed | second session, `ssh -vvv -i`, authorized_keys |
| Key works on some hosts only | incomplete distribution | inventory of authorized_keys, Ansible/gitops |
| Agent offers too many keys | MaxAuthTries on server | `IdentitiesOnly yes` + specific `-i` |
| Certificate expired | validity window ended | `ssh-keygen -L -f id_ed25519-cert.pub` |
| Host key changed warning | reinstall or MITM | compare fingerprints, update known_hosts deliberately |
| CI job fails after key rotation | runner still has old private key | secrets store, pipeline cache |

## Investigation Tips

- Always test the new key from a second terminal or host before removing the old one.
- `ssh -vvv` shows which key was offered and which was rejected.
- For certificates, check both the cert validity and whether the CA is still in `TrustedUserCAKeys`.
- Inventory `authorized_keys` regularly; keys without a matching active user or ticket are debt.
- Passphrase-protected keys in an agent are fine; passphrase-protected keys in automation without ssh-agent or a hardware token become a locked box.

## Related Notes

- [[sshd_config Deep Dive]]
- [[SSH Certificates and CA]]
- [[SSH Hardening and Troubleshooting]]
- [[SSH Agent and Agent Forwarding]]
- [[Users Groups and Permissions]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- The fastest lockout is “remove the old key from authorized_keys, then discover the new key was never installed on the bastion.” Second session or console is non-negotiable.
- A shared “ops” key that had been copied to five laptops and two CI runners. Revocation required touching every authorized_keys file. Certificates would have been one CA change.
- Host key rotation during a rebuild produced a wave of “REMOTE HOST IDENTIFICATION HAS CHANGED” tickets. Publish the new fingerprint in the change ticket before the rebuild.
