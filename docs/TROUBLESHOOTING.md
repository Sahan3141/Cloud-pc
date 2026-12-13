# Troubleshooting

## PowerShell: `ip` is not recognized

**Cause:** A Linux networking command was entered in Windows PowerShell.

**Fix:** Run `ip route` inside Ubuntu. In PowerShell, use:

```powershell
ipconfig
route print
```

## VNC connection refused

Possible causes:
- TigerVNC is not running.
- The VNC display or port differs from the target.
- VNC is bound to localhost but the client/proxy connects from another network context.
- noVNC/websockify is stopped or points to the wrong target.
- A firewall or VM networking rule blocks the connection.

Checks inside Ubuntu:

```bash
vncserver -list
ss -ltnp
```

Use the actual display and listening port reported by the system. Do not assume a port.

## noVNC page opens but desktop does not connect

Check each layer:
1. Is the VM running?
2. Is the TigerVNC display running?
3. Is noVNC/websockify running?
4. Does the proxy target the correct VNC host and port?
5. Is the browser using the correct URL and protocol?
6. Are VM networking and firewall settings consistent?

## Desktop does not start automatically

The recorded setup proves a desktop session was started, not that it starts automatically after reboot. Check the VNC xstartup script, permissions, desktop session command, and service configuration.

## When reporting an issue

Include the host and guest OS, exact command, which terminal ran it, complete error output with secrets removed, relevant service status, and what changed before the problem began.
