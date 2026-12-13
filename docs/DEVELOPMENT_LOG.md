# Development Log

This log records progress established in the project discussions. Add a new dated entry whenever work continues.

## Project definition

Decisions captured:
- One virtual PC per user.
- Linux desktop as the user's normal working environment.
- Cloud infrastructure is the long-term direction.
- AI can receive tasks and work inside the virtual desktop.
- AI activity should remain visible.
- User can intervene at any time using a dedicated button.
- Interactive AI autonomy.
- Initial development budget target: zero.

## Development environment

Recorded computer:
- Windows 11.
- Lenovo LOQ.
- Intel Core i5, 12th generation.
- 16 GB RAM.
- NVIDIA RTX 3050, 6 GB VRAM.
- 512 GB SSD, with approximately 50–100 GB free at the time.

## Local prototype milestones

- [x] Oracle VM VirtualBox installed/opened.
- [x] Ubuntu virtual machine set up and started.
- [x] Linux desktop made available.
- [x] TigerVNC session started on display `:1`.
- [x] noVNC opened in browser.
- [x] Ubuntu desktop appeared in browser and was reported functional.

## Troubleshooting notes

- A TigerVNC command was used with display `:1`, localhost binding, geometry settings, and an xstartup file.
- The Linux command `ip route` was entered in Windows PowerShell. PowerShell did not recognize it. The command belongs in the Ubuntu terminal.
- The repeatable noVNC reconnect procedure remains to be finalized.
- Backend health was being investigated, but a successful health check is not confirmed in the available record.

## Current milestone summary

| Area | Status |
|---|---|
| Local desktop proof of concept | Achieved |
| Repeatable startup/reconnect | Needs final verification |
| Backend/API foundation | Not yet verified |
| AI desktop interaction | Planned |
| Human intervention button | Designed, not implemented |
| Cloud deployment | Planned |

## Entry template

Copy this for each new work session:

```markdown
## YYYY-MM-DD — Short title

### Goal
What I intended to accomplish.

### Changes
- Files, packages, configuration, or code changed.

### Commands
```bash
# Exact commands used
```

### Verification
- Test performed:
- Observed result:

### Problems and fixes
- Error:
- Cause:
- Resolution:

### Next step
The next concrete task.
```

## Evidence rule

A feature is complete only after its result is tested and recorded. Add sanitized screenshots or logs when useful. Remove usernames, tokens, passwords, private addresses, and personal data before committing evidence.
