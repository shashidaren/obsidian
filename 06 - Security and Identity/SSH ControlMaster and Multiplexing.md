# SSH ControlMaster and Multiplexing

## Concept

SSH multiplexing (`ControlMaster`, `ControlPath`, `ControlPersist`) lets multiple SSH sessions share a single TCP connection and authentication. The first connection becomes the master; later `ssh`, `scp`, and `sftp` to the same host reuse it and skip the handshake.

It is a client-side feature. The server only sees one connection.

## Why it matters

- Automation that opens dozens of SSH sessions (Ansible, parallel scripts, git over SSH) spends most of its time on handshakes and PAM. Multiplexing removes that cost.
- A stale control socket after a network blip produces “Control socket connect failed” and silent hangs until the socket is removed.
- `ControlPersist` keeps the master alive after the first session exits. That is convenient and also how a forgotten master keeps a tunnel open.
- Jump hosts and `ProxyJump` interact with the control path; a shared socket across different jump paths can send traffic to the wrong place.

## Mental Model

```
first ssh host
    → creates ControlPath socket (e.g. ~/.ssh/cm-%r@%h:%p)
    → authenticates, becomes master

later ssh/scp/rsync to same host
    → connects to the socket
    → multiplexed over the existing TCP connection
    → no new auth

ControlPersist 10m   → master stays up 10 minutes after the last session closes
```

The socket is a filesystem object. Permissions and path matter. A world-readable control socket is a local privilege escalation.

## Key Commands

```bash
# Client config (typically ~/.ssh/config)
Host *
  ControlMaster auto
  ControlPath ~/.ssh/cm-%r@%h:%p
  ControlPersist 10m

# Check existing masters
ssh -O check user@host
ls -l ~/.ssh/cm-*

# Force a new connection (ignore existing master)
ssh -o ControlMaster=no user@host

# Stop a master
ssh -O exit user@host

# Or just remove the socket if the master is dead
rm ~/.ssh/cm-user@host:22
```

`%r %h %p` tokens keep sockets unique per user/host/port. Do not use a fixed path for multiple destinations.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `Control socket connect failed` | Stale socket after network drop or master crash | `ls -l` the path, `ssh -O check`, remove socket |
| Sessions hang on exit | ControlPersist master still holding the connection | `ssh -O exit` or wait for persist timeout |
| Wrong host reached | ControlPath collision across ProxyJump or different ports | unique ControlPath, `ssh -v` |
| Permission denied on socket | Directory or socket mode too open or too tight | `ls -ld ~/.ssh`, socket mode 600 |
| Ansible slow even with multiplexing | ControlPersist not set, or per-host socket path wrong | ansible.cfg ssh_args, ControlPath tokens |
| Master dies, all sessions die | Expected; they share the TCP connection | application retry logic |

## Investigation Tips

- `ssh -v` shows “Sharing connection to host” or “Control socket connect” when multiplexing is in use. Absence of that line means you are paying for a new handshake.
- After any network interruption, check for stale sockets before you declare SSH broken. `ssh -O exit` or `rm` the socket is the usual fix.
- Set `ControlPath` under a directory you own and that is mode 700. A predictable world-writable path is unsafe.
- For automation, `ControlPersist` of a few minutes is usually enough. Longer values keep masters around after the job finishes; document them so the next person knows why `ss` still shows the connection.
- `ProxyJump` and multiplexing work together, but the control socket is for the final host. Jump-host sockets are separate if you also multiplex the jump.

## Related Notes

- [[SSH Hardening and Troubleshooting]]
- [[SSH Tunnels and Jump Hosts]]
- [[SSH Agent and Agent Forwarding]]
- [[Ansible for Linux Admins]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- An Ansible run that opened 200 SSH sessions dropped from 4 minutes to 40 seconds after `ControlMaster auto` and `ControlPersist 5m` were added to the inventory ssh_args. The bottleneck was authentication, not the modules.
- A laptop that slept left a stale control socket. The next morning every `git push` hung until the socket was removed. `ControlPersist` plus a short timeout, or a shell alias that checks the socket, would have avoided the ticket.
