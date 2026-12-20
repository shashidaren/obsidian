# Secure Boot and mokutil

## Concept

Secure Boot is a UEFI feature that only allows bootloaders and kernels signed by a trusted key to run. The firmware checks the signature before handing off. `mokutil` manages the Machine Owner Key (MOK) list that lets you enroll your own keys or third-party keys (e.g. for out-of-tree modules or custom kernels) without turning Secure Boot off.

It is a boot-time gate, not a runtime LSM. Once the kernel is running, Secure Boot has already done its job.

## Why it matters

- A host that fails to boot after a kernel or module update is often a Secure Boot / MOK problem, not a bad initramfs.
- Turning Secure Boot off “to make it work” removes a control that many compliance regimes require.
- Unsigned third-party modules (NVIDIA, ZFS, custom) will not load when Secure Boot is on unless a MOK is enrolled.
- Recovery from a locked-out Secure Boot state usually needs the firmware setup screen or a previously enrolled key.

If you cannot boot a known-good kernel with Secure Boot enabled, you do not have a working recovery path.

## Mental Model

```
UEFI firmware
    →  checks signature of EFI binary (shim or GRUB)
        →  shim checks the next stage (often with MOK)
            →  kernel signature checked
                →  modules checked at load time if lockdown is on
```

Key objects:

- PK / KEK / db / dbx — the firmware key hierarchy (usually managed by the vendor or by you in setup).
- MOK — a list you control with `mokutil`. Enrolling a key requires a reboot and a one-time password confirmation in the MOK manager.

`mokutil --sb-state` tells you whether Secure Boot is currently enabled. That is the runtime truth.

## Key Commands

```bash
# Is Secure Boot on right now?
mokutil --sb-state

# What keys are enrolled?
mokutil --list-enrolled
mokutil --list-new          # pending enrollment

# Enroll a key (requires reboot + confirmation)
mokutil --import /path/to/key.der
# or from a .crt
mokutil --import /path/to/key.crt

# Remove a key
mokutil --delete /path/to/key.der

# Reset MOK list (careful)
mokutil --reset

# After reboot, confirm
mokutil --list-enrolled
```

Useful with modules:

```bash
# Does the running kernel expect signed modules?
cat /sys/module/module/parameters/sig_enforce 2>/dev/null || true
dmesg | grep -i 'secure boot\|lockdown\|module verification'
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Kernel or module refuses to load | Unsigned, Secure Boot on | `mokutil --sb-state`, dmesg lockdown |
| Boot stops at shim / MOK manager | Pending enrollment not confirmed | Complete the one-time password prompt |
| Works with Secure Boot off, fails on | Missing MOK or wrong key | `mokutil --list-enrolled` |
| After kernel update, no boot | New kernel not signed, or shim not updated | Check EFI binaries, re-enroll if needed |
| Third-party module (NVIDIA, etc.) fails | No MOK for that key | Import the vendor key, reboot, confirm |
| `mokutil` says disabled but firmware says enabled | Ran from a live image or different boot path | Check from the installed system |
| Cannot enroll, password prompt never appears | Wrong reboot path or firmware ignores MOK | Confirm UEFI mode, not legacy |

## Investigation Tips

- `mokutil --sb-state` first. If it says disabled, the problem is not Secure Boot.
- Enrollment is a two-step process: `mokutil --import` then reboot and type the password in the blue MOK screen. Skipping the second step leaves the key pending forever.
- Keep a known-good signed kernel + shim in the boot menu. Do not remove the previous kernel until the new one has booted with Secure Boot on.
- Out-of-tree modules need a MOK that matches the key used to sign them. The signing key and the enrolled key must be the same.
- On dual-boot or multi-disk systems, confirm you are looking at the EFI variables of the disk you actually boot from.
- If you must disable Secure Boot temporarily for recovery, re-enable it and re-test before you close the ticket.

## Related Notes

- [[GRUB and Kernel Parameters]]
- [[Linux Boot Process]]
- [[systemd-boot]]
- [[Kernel Live Patching]]
- [[udev and Kernel Modules]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A GPU driver update “broke” a workstation because Secure Boot was on and the new module was unsigned. `mokutil --sb-state` and a MOK enrollment fixed it; we never touched the kernel.
- I have seen hosts where `mokutil` showed a pending key for months because nobody completed the reboot confirmation. The next kernel update then failed to boot. Pending MOK is a ticking boot failure.
- Recovery images that boot with Secure Boot off can install a kernel that then fails when the real firmware path is used. Test the final boot path.
