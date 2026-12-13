# Security Notes

Security is a design requirement, not a final polish task. The current local prototype should not be treated as a production-secure service.

## Current precautions

- Keep the VM and desktop access private while developing.
- Do not publish VNC ports or noVNC endpoints openly.
- Never commit passwords, API keys, tokens, private keys, or `.env` files.
- Sanitize screenshots and logs before adding them to this public repository.

## Requirements before cloud deployment

- Authenticate users before granting desktop or API access.
- Authorize every request against the owner of the VM/session.
- Isolate each user's VM, storage, network, and credentials.
- Use encrypted transport.
- Keep raw VNC services behind a protected gateway.
- Restrict agent tools and permissions to the minimum required.
- Require confirmation for consequential actions.
- Provide reliable pause/stop/takeover behavior.
- Log meaningful task state transitions without recording secrets.
- Add quotas, monitoring, backups, and recovery procedures.

## Public repository checklist

- [ ] No passwords, API keys, tokens, or private keys.
- [ ] No personal documents or private screenshots.
- [ ] No exposed private IPs or access URLs unless intentionally safe to publish.
- [ ] `.gitignore` covers local secrets and VM disk images.
- [ ] Example configuration uses fake values and is clearly labeled.
