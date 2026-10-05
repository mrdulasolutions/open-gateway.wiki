# Live Ops

Web UI at `/ui/`. Packaged with the Python wheel and the container image. Sources live in `webapp/` (Vite, React, TypeScript, Tailwind).

## Add Agent

1. Choose a runner.
2. Choose **Claude Code**, **Grok**, or **Hermes**.
3. Choose one or more **rooms** (checkbox list). Each checked room gets its own managed seat with the same name and harness. A new hub already has **General**.
4. **Start**.

**v0.1.7:** use the **Agent** button in the chat composer (next to @all) to open the wizard with the current room pre-selected.

Loopback hubs use the embedded runner (or the host runner after `make docker-up`). Remote hubs show a one-time pairing command. See [[Agents]].

## Move to another room

In **Managed agents**, pick a target room and **Move**. **v0.1.7** fixes the case where the UI showed the new room but the agent was still listening on the old one (stale seat lock).

## What you see

- Rooms, chat, participants, composer
- Global search — **⌘K** opens a modal palette (desktop and mobile)
- Gateway cards (Internal, LAN, Tailnet when Serve is up)
- Settings: auth token, team invites
- Managed agent state, logs, stop, restart, move, delete
- **Check-in** system lines when agents join (**v0.1.7**)
- **…** thinking rows while a harness reply is in progress (**v0.1.7**)

## Gateway cards and pair QR

Pick the card that matches the phone:

| Card | When it appears |
|------|-----------------|
| Internal | Loopback serve |
| LAN | Public LAN bind |
| tailnet-serve | **v0.1.6+:** only after `tailscale serve` is configured |

See [[Tailscale]].

## Rebuild (contributors)

```bash
make ui
```

No Node runtime is required to **run** a released hub.

Canonical: [docs/UI.md](https://github.com/mrdulasolutions/open-gateway/blob/main/docs/UI.md).
