# systemd-boot

## Concept

systemd-boot (formerly gummiboot) is a simple UEFI boot manager. It reads Boot Loader Specification (BLS) entries from the EFI System Partition and presents a menu. It does not parse GRUB scripts. Kernel and initramfs updates are usually handled by kernel-install or a package hook that drops a new `.conf` into `/boot/loader/entries`.

It is common on Fedora, Arch, and some cloud images. It is not a replacement for GRUB on legacy BIOS systems.

## Why it matters

- “The new kernel is not in the menu” is usually a missing BLS entry or a wrong path, not a failed GRUB regenerate.
- Secure Boot and measured boot interact differently with systemd-boot than with GRUB.
- Recovery is often “boot the previous entry” rather than editing a GRUB command line.
- Dual-boot or multi-disk setups need explicit loader entries; there is no os-prober equivalent by default.

## Mental Model

```
UEFI firmware
  → systemd-bootx64.efi (on the ESP)
    → /boot/loader/loader.conf (timeout, default)
    → /boot/loader/entries/*.conf (one per kernel)
      → linux + initrd paths relative to the ESP or /boot
```

Each entry is a small text file. The default is set in `loader.conf` or by the highest version / explicit default.

## Key Commands

```bash
# What is installed
bootctl status
bootctl list

# Install or update the EFI binary
bootctl install
bootctl update

# Entries
ls /boot/loader/entries/
cat /boot/loader/loader.conf

# After a kernel install (distro-specific)
kernel-install add $(uname -r) /boot/vmlinuz-$(uname -r)   # example
```

A typical entry:

```
title   Fedora (6.x)
linux   /vmlinuz-6.x
initrd  /initramfs-6.x.img
options root=UUID=... ro
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| New kernel missing from menu | BLS entry not written or wrong path | `ls /boot/loader/entries`, `bootctl list` |
| Boots old kernel forever | default= not updated or sort order | `loader.conf`, entry filenames |
| “Failed to open file” on initrd | Path in the .conf is wrong relative to ESP | cat the entry, ls the file |
| Menu does not appear | timeout=0 | `loader.conf` |
| Secure Boot rejects the binary | shim / signed binary mismatch | `bootctl status`, sbverify |
| Works in BIOS mode, fails in UEFI | systemd-boot is UEFI-only | `[ -d /sys/firmware/efi ]` |

## Investigation Tips

- `bootctl status` first. It shows the current entry, the ESP, and whether the bootloader binary matches the package.
- Entries are just text. You can copy a working one and edit the version when you are recovering.
- Keep at least one known-good entry. Do not delete the previous kernel’s `.conf` until the new one has booted successfully.
- On systems that also have GRUB, confirm which one the firmware is actually launching (`efibootmgr -v`).
- After changing `loader.conf` or adding an entry, no separate “regenerate” step is required. The next boot reads the files.

## Related Notes

- [[Linux Boot Process]]
- [[GRUB and Kernel Parameters]]
- [[initramfs]]
- [[systemd-analyze]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A kernel update “failed” because the BLS entry pointed at an initramfs that the package script had not yet written. The previous entry still worked. Copying the old entry and fixing the path got the host up without a live USB.
- timeout=0 on a laptop meant the menu never appeared and the broken new kernel was the only choice. Setting timeout=5 in loader.conf from a live image fixed the recovery path.
