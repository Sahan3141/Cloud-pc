# Project Overview

## 1. Summary

Cloud PC is intended to provide each user with a dedicated virtual computer. The user can work in its Linux desktop as they would on a normal PC and can also ask an AI agent to perform tasks inside that desktop.

The AI's actions should be visible to the user. The user must be able to intervene at any time.

## 2. The idea

The project combines three experiences:

- A persistent Linux desktop.
- Browser-based access to that desktop.
- An interactive AI agent that can operate approved applications and workflows inside the desktop.

The aim is not simply to show a chatbot beside a desktop. The AI should be able to perform useful work in the virtual environment, while the human remains in control.

## 3. Decisions captured so far

| Area | Decision |
|---|---|
| Product model | One virtual PC per user |
| Infrastructure direction | Cloud is the intended destination |
| Operating system | Linux |
| AI autonomy | Interactive; user assigns tasks |
| AI visibility | AI activity should always be visible while working |
| Intervention | Dedicated button |
| Starting budget | Zero-cost approach during initial development |
| Current prototype | Windows host, VirtualBox, Ubuntu guest, TigerVNC, noVNC |

The initial idea also mentioned a Type 1 virtualization approach. The current VirtualBox-on-Windows setup is a local development environment and should not be described as a deployed Type 1 hypervisor system. The production virtualization design remains to be selected and validated.

## 4. Goals

### Near-term
- Make the local Ubuntu desktop reliably accessible from a browser.
- Document repeatable startup, shutdown, and reconnection.
- Verify the backend and define its API.
- Establish the session lifecycle.

### Mid-term
- Add task submission.
- Integrate an AI agent with controlled desktop interaction.
- Display task state and agent activity.
- Implement pause, stop, and human takeover.

### Long-term
- Deploy virtual PCs on cloud infrastructure.
- Isolate each user's desktop and data.
- Add secure user authentication, monitoring, quotas, recovery, and lifecycle management.

## 5. Non-goals for the current prototype

The current prototype is not yet:
- A production cloud service.
- A multi-tenant service.
- A fully autonomous AI computer.
- A hardened remote desktop product.
- A commercially operated platform.

## 6. Definition of done

A feature is complete only after it has been tested and the result is recorded. Installing a package or attempting a command is not sufficient evidence that a feature works.
