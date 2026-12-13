# Architecture

## 1. Current local prototype

```text
Windows 11 development laptop
└── Oracle VM VirtualBox
    └── Ubuntu Linux guest
        ├── Desktop environment
        ├── TigerVNC server
        │   └── VNC display :1 (started during setup)
        └── noVNC browser access
            └── User's web browser
```

The following have been reported working during setup:
- VirtualBox installed and opened.
- Ubuntu VM created and started.
- TigerVNC session started on display `:1`.
- noVNC opened in a browser.
- Ubuntu desktop appeared and was reported functional.

Still to verify and document:
- Exact VM network mode and port-forwarding rules.
- Final noVNC command, URL, and port.
- Whether services start automatically after reboot.
- Backend framework, start command, API routes, and health check.
- Authentication and transport security.

## 2. Intended product architecture

```text
                       USER
                         |
                  Browser interface
                         |
          +--------------+--------------+
          |                             |
     Desktop viewer                 Cloud PC API
          |                             |
   Secure desktop gateway          Session manager
          |                             |
   User's isolated Linux VM        Task controller
                                        |
                                     AI agent
                                        |
                           Controlled desktop actions
                                        |
                              Progress / task events

       Intervention control pauses/stops agent input
       and returns control to the human user.
```

This is the intended design, not the current implementation.

## 3. Logical components

### Browser interface
Displays the desktop, accepts tasks, shows agent status, and provides intervention controls.

### Secure desktop gateway
Routes authorized users to their desktop sessions. Raw VNC ports should not be publicly exposed.

### Session manager
Creates, tracks, and terminates virtual PC sessions and associates each session with its owner.

### Task controller
Accepts user tasks and tracks queued, running, paused, completed, failed, and cancelled states.

### AI agent
Interprets tasks, uses approved desktop interaction tools, reports progress, and yields when interrupted.

### Linux desktop
Provides the user's working environment and runs desktop applications.

## 4. Proposed task states

```text
QUEUED -> RUNNING -> COMPLETED
              |  \-> FAILED
              |
              +----> PAUSED_BY_USER -> RUNNING
              |
              +----> CANCELLED
```

The implementation must define how direct user input takes priority over agent input. A safe default is to suspend agent input when the user takes over and require an explicit resume action.

## 5. Virtualization direction

The project originally specified a Type 1 direction. The current local prototype uses VirtualBox on Windows as a development convenience. The production hypervisor and cloud provider have not been selected.

Evaluate candidates for isolation, API-driven lifecycle management, networking, storage, device support, operational complexity, and cost.

## 6. Open questions

1. Which backend framework and entry point are present in the working project?
2. What command starts the backend, and what health endpoint verifies it?
3. How does browser traffic reach noVNC and the VM?
4. Which desktop automation interface will the AI agent use?
5. How will agent actions stop immediately when the user intervenes?
6. Which Type 1 hypervisor and cloud platform should be evaluated?
7. How will user files persist and be backed up?
