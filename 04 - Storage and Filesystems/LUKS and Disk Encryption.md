# LUKS and Disk Encryption

## Concept

LUKS (Linux Unified Key Setup) is the standard on-disk format for full-disk encryption on Linux. `cryptsetup` creates a mapped device (`/dev/mapper/name`) that presents the decrypted block device; the filesystem lives on the mapper, not on the raw partition.

Keys can be passphrases, key files, or tokens (TPM2, FIDO2 via systemd). The header stores the key slots; losing every slot means the data is gone.

systemd integrates via `/etc/crypttab` and `systemd-cryptsetup@`. See [[systemd-cryptsetup]].

## Why it matters

- A missing or wrong key at boot turns into an emergency shell or a volume that never appears.
- `discard`/`allow-discards` on SSDs is a performance and wear feature that also leaks some usage patterns; know why you enabled it.
- Header backup is the only practical recovery if the header is overwritten. There is no “forgot password” flow.
- Performance overhead is usually small on modern CPUs with AES-NI, but a missing AES-NI flag or a software-only cipher shows up as high system CPU on I/O.

## Mental Model

```
raw device (partition or LV)
  → LUKS header (key slots, cipher, UUID)
      → cryptsetup open → /dev/mapper/name
          → filesystem / LVM PV / …

crypttab:
  name  UUID=...  keyfile-or-none  options

Root: usually unlocked in initramfs (rd.luks.uuid)
Non-root: systemd-cryptsetup after switch_root
```

Key slots are independent. You can add a recovery key without re-encrypting.

## Key Commands

```bash
# Status and header
sudo cryptsetup status <name>
sudo cryptsetup luksDump /dev/disk/by-uuid/<uuid>
lsblk -f

# Open / close
sudo cryptsetup open /dev/disk/by-uuid/<uuid> <name>
sudo cryptsetup close <name>

# Add a key (recovery) — do this before you need it
sudo cryptsetup luksAddKey /dev/disk/by-uuid/<uuid>

# Backup header (store offline, encrypted)
sudo cryptsetup luksHeaderBackup /dev/disk/by-uuid/<uuid> --header-backup-file header.img

# crypttab
cat /etc/crypttab
systemctl status systemd-cryptsetup@<name>.service

# Benchmark (shows whether AES-NI is in use)
sudo cryptsetup benchmark
```

Typical crypttab options: `luks`, `discard` (or `allow-discards`), `nofail`, `x-systemd.device-timeout=...`.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Boot hangs asking for passphrase | Key file missing, wrong UUID, or console required | crypttab, initramfs, journal |
| Volume missing after boot | `nofail`, generator skip, or key file not yet available | `systemctl status systemd-cryptsetup@…` |
| `Failed to activate` but manual open works | Ordering or permissions on key file | unit After/Requires, `ls -l` key |
| High CPU on encrypted volume | No AES-NI, or wrong cipher | `cryptsetup benchmark`, `/proc/cpuinfo` flags |
| SSD performance worse than expected | discard not enabled (or TRIM not passed) | crypttab options, `lsblk -D` |
| Header damaged | Overwrite, bad sector | luksDump fails; restore from header backup |
| “Wrong passphrase” after keyboard change | Layout (initramfs vs installed) | try both layouts; check initramfs keymap |

## Investigation Tips

- `cryptsetup luksDump` and `lsblk -f` first. Confirm the UUID in crypttab matches the header.
- Key files must be available at the moment the unit runs (mode 0400/0600, correct SELinux context, filesystem already mounted).
- Root unlock problems are almost always initramfs / `rd.luks`. Non-root problems are crypttab + systemd-cryptsetup.
- Take a header backup when you create the volume and again after you add a recovery key. Store it offline.
- `discard` is safe on SSDs for wear; understand the modest metadata leak before you enable it on a high-security volume.
- After any crypttab change, `daemon-reload` and preferably a test reboot in a maintenance window. The generator is correct more often than the options are.

## Related Notes

- [[systemd-cryptsetup]]
- [[Block Devices and Partitions]]
- [[initramfs]]
- [[Linux Boot Process]]
- [[dm-integrity and Data Integrity]]
- [[Troubleshooting Methodology]]
- [[Filesystem Check and Repair]]

## Personal Lessons Learned

- We lost a test volume because the only key slot used a key file that lived on the encrypted volume itself. Obvious in hindsight; now every volume has a second slot with an offline recovery key and a header backup.
- A “slow disk” ticket on an older VM was software AES. `cryptsetup benchmark` showed ~80 MB/s; the same cipher with AES-NI on the host was 2 GB/s. The fix was a CPU flag, not a faster disk.
