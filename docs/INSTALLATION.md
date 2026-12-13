# Installation and Local Setup

> This is a record of the setup achieved so far, not yet a fully reproducible clean-install guide. Add exact versions, VM settings, and final commands as they are verified.

## 1. Development computer

| Item | Recorded specification |
|---|---|
| Host OS | Windows 11 |
| Computer | Lenovo LOQ |
| CPU | Intel Core i5, 12th generation |
| RAM | 16 GB |
| GPU | NVIDIA RTX 3050, 6 GB VRAM |
| SSD | 512 GB |
| Free disk space at setup | Approximately 50–100 GB |

## 2. Current local stack

- Oracle VM VirtualBox on Windows.
- Ubuntu Linux guest VM.
- Linux desktop environment.
- TigerVNC server.
- noVNC browser client.

## 3. Setup sequence recorded

1. Install Oracle VM VirtualBox on Windows.
2. Open VirtualBox and create/configure an Ubuntu VM.
3. Start Ubuntu and complete its initial setup.
4. Install and configure a Linux desktop environment.
5. Install/configure TigerVNC.
6. Start the VNC desktop session.
7. Open noVNC in a browser and connect to the desktop.
8. Confirm that the Ubuntu desktop appears and is usable.

A TigerVNC command used during setup was:

```bash
tigervncserver :1 -localhost yes -geometry 1200x800 -depth 24 -xstartup /home/admin1/.vnc/xstartup
```

The user reported that display `:1` was running. Treat this as a historical command until the final configuration is checked on the VM.

## 4. Result achieved

The Ubuntu desktop was successfully displayed in the browser through noVNC and reported as functional.

## 5. Details still to record

- Ubuntu release and image source.
- VM CPU, RAM, disk, and network settings.
- Exact package installation commands and versions.
- Desktop environment.
- Final TigerVNC configuration and startup command.
- noVNC installation method, launch command, URL, and port.
- VirtualBox networking or port-forwarding settings.
- Start, stop, and reconnect procedure after VM reboot.

Do not guess the URL or port. Record the actual working values.

## 6. Backend verification

Backend health was being investigated, but the available project record does not confirm a healthy backend or verified API endpoint.

When verifying it, record:
1. Project directory.
2. Start command.
3. Startup output.
4. Health endpoint, if implemented.
5. Expected response.
6. Actual response.

## 7. Shell reminder

The Linux command `ip route` was entered in Windows PowerShell and returned a command-not-found error. Run Linux networking commands inside the Ubuntu guest terminal. In PowerShell, use Windows commands such as:

```powershell
ipconfig
route print
```

## 8. Security

Keep VNC/noVNC access private during development. Do not expose raw VNC or noVNC directly to the public internet without authentication, encryption, and suitable access controls.
