# Serial Console and getty

## Concept

A serial console is a text console that travels over a UART (ttyS0, ttyAMA0, etc.) instead of a VGA/HDMI display. `getty` (or `agetty`) is the program that presents a login prompt on that device. Together they are how you reach a host when the network is dead, the GUI is broken, or the machine is in a rack with only a serial cable or a BMC SOL.

The kernel command line `console=` parameter decides where early boot messages go. systemd then starts a getty on the same device if you ask it to.

## Why it matters

- When SSH is down and the hypervisor console is laggy or missing, serial is often the only way in.
- A missing or wrong `console=` means you see nothing during the most interesting part of a failed boot.
- Cloud and virtual machines frequently expose a serial device; bare metal needs a physical cable or BMC SOL configured.
- Getty on the wrong device, or a baud-rate mismatch, looks exactly like a hung boot.

If you cannot get a login prompt over serial on a host you may have to recover, you do not have a complete recovery path.

## Mental Model

```
Kernel cmdline: console=tty0 console=ttyS0,115200n8
    →  early messages to both
        →  systemd starts serial-getty@ttyS0.service
            →  agetty presents login
```

Order on the cmdline matters for some firmware paths. `tty0` is the virtual terminal; `ttyS0` is the first serial port. Baud rate must match on both ends (115200 is the common modern default).

BMC Serial-over-LAN (SOL) presents the same UART to the network. Once SOL is enabled, the same getty works.

## Key Commands

```bash
# What consoles is the running kernel using?
cat /proc/cmdline | tr ' ' '\n' | grep console

# Is a getty running on serial?
systemctl status serial-getty@ttyS0.service
systemctl status getty@tty1.service

# List serial devices the kernel sees
ls /dev/ttyS* /dev/ttyAMA* /dev/ttyUSB* 2>/dev/null
dmesg | grep -i ttyS

# Manual test (from another machine or BMC)
# screen /dev/ttyS0 115200
# or
# minicom -D /dev/ttyS0 -b 115200

# Enable persistent serial getty (if not already)
systemctl enable --now serial-getty@ttyS0.service

# Kernel messages only
dmesg -T | less
journalctl -k -b
```

GRUB / kernel line fragment that usually works:

```
console=tty0 console=ttyS0,115200n8
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| No output at all on serial | Missing `console=`, wrong device, baud mismatch | cmdline, dmesg tty, cable/SOL |
| Garbage characters | Baud rate wrong | 115200 vs 9600 on both ends |
| Early messages then nothing | Getty not started, or started on wrong tty | `systemctl status serial-getty@…` |
| Login prompt but no kernel messages | `console=` only on getty, not kernel | Add to cmdline and reboot |
| Works in BIOS/UEFI, dies after GRUB | GRUB not passing console= | Check generated grub.cfg |
| SOL connects but blank | BMC SOL not enabled, or wrong UART | BMC config, `dmesg` for the port |
| Multiple consoles, messages split | Several `console=` and a noisy one wins | Simplify to tty0 + one serial |

## Investigation Tips

- Confirm the device node first (`ttyS0` vs `ttyS1` vs `ttyAMA0`). The name is not portable across hardware.
- Baud rate must match. 115200 8N1 is the safe modern default; older gear may still be 9600.
- Add the serial console to the golden image cmdline. Discovering you need it during an outage is the expensive way.
- On systemd, `serial-getty@.service` is the template. Enabling it for the correct device is enough; you rarely need a custom unit.
- If you only have BMC SOL, test it before you need it. SOL that was never configured looks identical to a dead serial port.
- Early boot (GRUB, initramfs) only appears if `console=` is on the kernel command line. Getty alone is too late for those messages.

## Related Notes

- [[GRUB and Kernel Parameters]]
- [[Linux Boot Process]]
- [[Rescue and Emergency Targets]]
- [[systemctl Deep Dive]]
- [[Out of Band and IPMI]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A host that “hung” on boot was printing a dracut prompt on ttyS0. We had no serial console configured, so we only saw a black screen on the hypervisor. Adding `console=` would have shown the UUID error immediately.
- Baud mismatch produced exactly the kind of garbage that makes people assume the cable is bad. Matching 115200 on both ends fixed it in one minute.
- I now treat “can I get a login over serial or SOL?” as a pre-production check, same as “can I reach the BMC?”.
