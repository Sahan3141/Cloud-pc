# Cloud-pc
# Cloud PC

> An interactive cloud-based virtual PC with a Linux desktop and an AI agent that can work visibly inside the virtual machine while the user remains in control.

**Status:** Early prototype / V1 foundation  
**Repository:** Public portfolio project  
**Primary goal:** Build a personal virtual computer that can be accessed through a browser and assisted by an interactive AI agent.

[Project plan](docs/PROJECT_PLAN.md) · [Architecture](docs/ARCHITECTURE.md) · [Installation guide](docs/INSTALLATION.md) · [Development log](docs/DEVELOPMENT_LOG.md) · [Troubleshooting](docs/TROUBLESHOOTING.md)

---

## What is Cloud PC?

Cloud PC aims to give each user a dedicated virtual computer. The user should be able to use its Linux desktop like a regular PC, while also assigning tasks to an AI agent operating inside that environment.

The AI's work should be visible on the desktop—for example, the user should be able to watch it interact with windows and applications. The user must be able to interrupt the agent and take control at any time.

The current work is focused on establishing a reliable Linux desktop that can be reached from a browser. AI task execution and cloud deployment are later milestones, not completed features.

## Vision

- One virtual PC environment per user.
- A usable Linux desktop accessible through a browser.
- An AI agent that can carry out user-approved tasks inside the desktop.
- Visible AI activity, rather than a hidden background process.
- A clear **Intervene** control so the user can take over at any time.
- A path from a local prototype to cloud-hosted infrastructure.

## Current prototype

The setup and testing so far include:

- A Windows 11 development host.
- Oracle VM VirtualBox used to run the development VM.
- An Ubuntu Linux virtual machine.
- TigerVNC for remote desktop access.
- noVNC for browser-based desktop access.
- A working Ubuntu desktop displayed in the browser.

The VNC server has been started on display `:1` in the VM during setup. The exact final service configuration, security posture, and repeatable startup process still need to be documented and tested.

**Important:** This is currently a local development prototype. It is not yet a production cloud service, multi-user platform, or AI-enabled product.

## Progress snapshot

| Area | Status |
|---|---|
| Windows development environment | Set up |
| VirtualBox | Installed and opened |
| Ubuntu VM | Running |
| TigerVNC | Configured and started during setup |
| noVNC browser access | Working; Ubuntu desktop opened in browser |
| Repeatable startup / reconnect process | Needs finalization |
| Backend health and API | Not yet verified in the available project notes |
| AI desktop agent | Planned |
| User intervention control | Designed; not implemented yet |
| Cloud deployment and multi-user isolation | Planned |

See [Development Log](docs/DEVELOPMENT_LOG.md) for the evidence-based history and [Roadmap](docs/PROJECT_PLAN.md) for next steps.

## Planned system at a glance

```text
User's browser
     |
     +---- Cloud PC web interface
                 |
                 +---- Desktop streaming (noVNC / VNC)
                 |
                 +---- Task and session API
                            |
                            +---- AI agent (planned)
                                      |
                                      +---- Controlled interaction
                                            with the Linux desktop
```

This is a conceptual target, not a diagram of a fully implemented system. See [Architecture](docs/ARCHITECTURE.md).

## Technology

| Component | Current / intended role |
|---|---|
| Windows 11 | Development host |
| Oracle VM VirtualBox | Local VM development and testing |
| Ubuntu Linux | Guest operating system |
| TigerVNC | VNC server for the guest desktop |
| noVNC | Browser-based VNC client |
| Backend/API | To be confirmed and documented as implementation progresses |
| AI agent | Planned desktop task execution |
| Cloud hypervisor | Future deployment decision |

## Getting started

Start with the [Installation Guide](docs/INSTALLATION.md). It describes the current local prototype and separates confirmed steps from items that still need verification.

## Repository structure

```text
cloud-pc/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── PROJECT_PLAN.md
│   ├── ARCHITECTURE.md
│   ├── INSTALLATION.md
│   ├── DEVELOPMENT_LOG.md
│   └── TROUBLESHOOTING.md
├── screenshots/
├── src/
├── scripts/
└── development/
```

## Project principles

1. **User control first:** The user can interrupt AI activity and take over.
2. **Visible operation:** AI actions should be observable in the desktop session.
3. **Isolation:** Each user's virtual PC and data must be separated.
4. **Security by design:** Remote desktop and task-execution interfaces must not be exposed without authentication and appropriate network controls.
5. **Incremental delivery:** Establish a working desktop before adding automation and cloud scale.
6. **Honest status:** Documentation distinguishes implemented, tested, planned, and unverified features.

## Roadmap

- [x] Establish local Windows development environment.
- [x] Install and open VirtualBox.
- [x] Set up an Ubuntu VM.
- [x] Start a TigerVNC desktop session.
- [x] Access the Ubuntu desktop through noVNC in a browser.
- [ ] Make VM, VNC, and noVNC startup/reconnection repeatable.
- [ ] Verify and document backend process and API health.
- [ ] Define the V1 backend and session lifecycle.
- [ ] Add authenticated task submission.
- [ ] Implement visible AI desktop interaction.
- [ ] Add user intervention / pause / stop controls.
- [ ] Test recovery, isolation, and security.
- [ ] Evaluate cloud deployment architecture.

## Current limitations

- No production cloud deployment.
- No confirmed multi-user provisioning.
- No completed AI agent integration.
- No implemented user intervention button yet.
- No production authentication, authorization, monitoring, or hardened remote access.
- Backend status and exact API behavior must be verified before being described as operational.

## Contributing

This project is currently being developed as a personal engineering project. Issues, suggestions, and constructive feedback are welcome.

## License

MIT Licence
