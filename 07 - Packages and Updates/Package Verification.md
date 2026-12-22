# Package Verification

## Concept

Package managers verify signatures and checksums before installing. Skipping that check (or pointing at an unsigned mirror) turns a routine update into a supply-chain incident. Verification is the difference between “we installed what the distro signed” and “we installed whatever was on the mirror that day.”

## Why it matters

- A compromised mirror or a MITM on HTTP delivers packages that the package manager will happily install if signature checking is disabled.
- Local package caches and third-party repos are common places where verification is accidentally turned off.
- Rollback is useless if the package that was installed was never the one the vendor signed.

## Mental Model

```
mirror / repo metadata
    → signature check (gpg/rpm/apt key)
    → package checksum against signed metadata
    → install only if both pass

--nogpgcheck / AllowUnauthenticated / gpgcheck=0
    = the check is off; do not do this in production
```

## Key Commands

```bash
# RPM / DNF
rpm -K package.rpm                 # verify signature and payload
dnf repolist -v | grep -E 'gpg|Repo-id'
rpm -q --qf '%{NAME} %{SIGPGP:pgpsig}\n' package

# APT
apt-key list                       # legacy; prefer /etc/apt/trusted.gpg.d
apt-cache policy package
gpg --verify Release.gpg Release   # manual check of a downloaded Release file

# After install, confirm what is actually on disk
rpm -V package                     # verify installed files against rpm database
debsums -c package                 # Debian equivalent
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `NOKEY` or signature error on update | missing or expired repo key | `dnf repolist -v`, apt keyring |
| Packages install from HTTP mirror with no warning | gpgcheck=0 or AllowUnauthenticated | repo files, sources.list |
| `rpm -V` shows changed files | package was modified post-install or wrong package installed | compare to known-good host |
| Third-party repo unsigned | vendor ships no key or key not imported | repo config, vendor docs |
| Update “succeeds” but binary is unexpected | local cache or proxy cache poisoning | clear cache, re-verify |

## Investigation Tips

- Never disable signature checking to “make the update work.” Fix the key or the repo.
- `rpm -V` / `debsums` after an incident tells you whether the on-disk files still match the package database.
- Third-party repos are higher risk; pin versions and keep their keys separate from distro keys.
- If a mirror is suspected, switch to another official mirror and re-verify before declaring the host clean.

## Related Notes

- [[RPM and DNF]]
- [[APT and dpkg]]
- [[dnf History and Rollback]]
- [[Repository Troubleshooting]]
- [[AIDE and Integrity Checking]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A “quick” `dnf install --nogpgcheck` during an outage installed a package from a stale internal mirror that had been partially overwritten. The signature check would have failed. The flag is now banned in change procedures.
- An expired repo key caused every host to fail updates on the same morning. The fix was importing the new key, not disabling gpgcheck. Document the key fingerprint in the runbook.
