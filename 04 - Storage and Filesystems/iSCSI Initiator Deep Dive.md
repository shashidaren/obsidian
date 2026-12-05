# iSCSI Initiator Deep Dive

## Concept

The iSCSI initiator is the client that logs into a target, establishes one or more sessions, and presents LUNs as block devices. `iscsiadm` and the `iscsid` daemon handle discovery, login, session recovery, and CHAP. Multipath almost always sits on top.

A session is identified by the initiator IQN, target IQN, and portal. Multiple sessions (or sessions with multiple connections) are used for multipathing and throughput.

## Why it matters

- A session drop or replacement timeout expiry makes the LUN disappear under the filesystem or database. Applications hang or go read-only.
- Regenerated initiator IQN after a rebuild or clone is a classic “LUN vanished after maintenance” outage.
- CHAP, IQN ACLs, and portal ACLs are the three usual authentication failures.
- Network MTU, congestion, or firewall state on the storage network produces latency that looks exactly like a failing disk.

## Mental Model

```
/etc/iscsi/initiatorname.iscsi   (must match target ACL)
        ↓
iscsiadm discovery / node login
        ↓
iscsid maintains sessions (timeo.replacement_timeout)
        ↓
/dev/sdX (or /dev/disk/by-path)
        ↓
multipath → /dev/mapper/…
        ↓
LVM / filesystem / raw device
```

Persistent configuration lives under `/etc/iscsi/nodes/<iqn>/<portal>`. Startup mode (`manual`/`automatic`) decides whether the session comes back after reboot.

## Key Commands

```bash
# Initiator identity
cat /etc/iscsi/initiatorname.iscsi

# Discovery and login
iscsiadm -m discovery -t sendtargets -p 10.1.1.10
iscsiadm -m node -T iqn.2024-01.com.example:target1 -p 10.1.1.10 -l

# Sessions and recovery
iscsiadm -m session -P 3
iscsiadm -m session --rescan
iscsiadm -m node -T <iqn> -p <portal> -u          # logout

# Node records and startup
ls /etc/iscsi/nodes/
iscsiadm -m node -T <iqn> -p <portal> --op=update -n node.startup -v automatic

# CHAP (example)
iscsiadm -m node -T <iqn> -p <portal> --op=update -n node.session.auth.authmethod -v CHAP
iscsiadm -m node -T <iqn> -p <portal> --op=update -n node.session.auth.username -v initiatoruser
iscsiadm -m node -T <iqn> -p <portal> --op=update -n node.session.auth.password -v secret

# After login
lsblk -o NAME,SIZE,TYPE,TRAN,VENDOR
multipath -ll
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Discovery returns nothing | wrong portal, firewall, target down, CHAP required for discovery | `iscsiadm discovery`, tcpdump port 3260 |
| Login fails with “authorization failure” | IQN ACL, CHAP mismatch, wrong initiatorname | initiatorname.iscsi vs target ACL, target logs |
| LUN appears then disappears after minutes | replacement_timeout too low, network blip | session -P 3, dmesg, network path |
| Works until reboot | node.startup=manual or iscsi.service disabled | systemctl iscsi, node records |
| High latency, low throughput | storage network MTU mismatch or congestion | `ethtool`, `iostat -x`, storage switch counters |
| Multipath sees only one path | second portal not logged in or ACL missing | session list, both portals |

## Investigation Tips

- Compare `/etc/iscsi/initiatorname.iscsi` against the target’s ACL list first. A cloned VM or rebuilt host with a new IQN is rejected silently by many arrays.
- Check `node.session.timeo.replacement_timeout`. The default (120 s) is often too short for a brief network event; many production environments raise it.
- Jumbo frames must be consistent end-to-end (host, switch, array). A mismatch produces the classic “small I/O fine, large I/O slow or failing” pattern.
- Always put the LUN under multipath before creating a filesystem or PV. See [[Device Mapper Multipath]].
- Session recovery is automatic when the network returns and the timeout has not expired. If it does not recover, check firewall connection tracking and whether the portal IP changed.
- On Linux targets (targetcli/LIO) the ACL and portal config live under `/sys/kernel/config/target`. Empty discovery usually means the ACL does not include this initiator IQN.

## Related Notes

- [[iSCSI Operations]]
- [[Device Mapper Multipath]]
- [[Block Devices and Partitions]]
- [[LVM Deep Dive]]
- [[Disk I/O and Latency]]
- [[SMART and Disk Health]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A host rebuild regenerated the initiator IQN. The array still had the old IQN in the ACL. Discovery succeeded (no CHAP) but login was rejected. Updating the ACL took longer than expected because the change window had closed.
- We set `replacement_timeout` to 15 s on a busy cluster “to fail over faster.” A brief switch reboot took every LUN offline. Raising it back to 120 s and relying on multipath was the correct trade-off.
- Jumbo frames enabled on the array and switches but left at 1500 on the host NICs produced exactly the latency pattern that made us suspect the disks. `ethtool` and a capture showed the fragments.
