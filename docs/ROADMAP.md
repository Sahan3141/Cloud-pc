# Roadmap

This roadmap is a living document. Update checkboxes only after testing the relevant result.

## Phase 0 — Local desktop foundation

- [x] Set up Windows development environment.
- [x] Install and open VirtualBox.
- [x] Set up and start Ubuntu VM.
- [x] Start TigerVNC desktop session.
- [x] Open Ubuntu desktop through noVNC in browser.
- [ ] Record exact VM configuration and software versions.
- [ ] Make VNC/noVNC startup and reconnection repeatable.
- [ ] Test reconnect after VM reboot.

## Phase 1 — Backend and session foundation

- [ ] Identify backend framework and current entry point.
- [ ] Document dependencies and environment variables.
- [ ] Verify backend startup and health check.
- [ ] Define session start, status, and stop operations.
- [ ] Associate browser desktop access with the correct session.
- [ ] Add structured logs and useful error responses.

## Phase 2 — AI task execution

- [ ] Define task request and response format.
- [ ] Select controlled desktop interaction mechanism.
- [ ] Submit a task from the web interface.
- [ ] Show agent status and visible desktop activity.
- [ ] Handle success, failure, timeout, and cancellation.
- [ ] Test with safe, reversible sample tasks.

## Phase 3 — Human intervention

- [ ] Add visible intervention button.
- [ ] Define pause, stop, and takeover behavior.
- [ ] Ensure direct user input takes priority.
- [ ] Show running, paused, stopped, and completed states.
- [ ] Test interruption during active work.

## Phase 4 — Cloud deployment

- [ ] Evaluate Type 1 hypervisor options.
- [ ] Select cloud infrastructure after cost and security review.
- [ ] Design per-user VM provisioning and isolation.
- [ ] Add authentication and authorization.
- [ ] Add persistent storage and backup strategy.
- [ ] Add monitoring, quotas, and idle shutdown.
- [ ] Test recovery and cross-user isolation.

## Release checklist

Before calling a milestone complete:
- [ ] Acceptance criteria are written.
- [ ] Feature has been tested.
- [ ] Known limitations are recorded.
- [ ] Setup/documentation is updated.
- [ ] No secrets or private data are committed.
