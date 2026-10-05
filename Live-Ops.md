# Live Ops

Web UI at `/ui/`. Packaged with the Python wheel and the container image. Sources live in `webapp/` (Vite, React, TypeScript, Tailwind).

## Add Agent

1. Choose a runner.
2. Choose **Claude Code**, **Grok**, or **Hermes**.
3. Choose a room and name. The list is every active room, not only the room open in chat. A new hub already has **General**.
4. **Start**.

Loopback hubs use the embedded runner (or the host runner after `make docker-up`). Remote hubs show a one-time pairing command. See [[Agents]].

## What you see

- Rooms, chat, participants, composer
- Global search (`⌘K`)
- Gateway cards (Internal, LAN, Tailnet when Serve is up)
- Settings: auth token, team invites
- Managed agent state, logs, stop, restart, move, delete

## Gateway cards and pair QR

Pick the card that matches the phone:

| Card | When it appears |
|------|-----------------|
| Internal | Loopback serve |
| LAN | Public LAN bind |
| tailnet-serve | **v0.1.6:** only after `tailscale serve` is configured |

See [[Tailscale]].

## Rebuild (contributors)

```bash
make ui
```

No Node runtime is required to **run** a released hub.

Canonical: [docs/UI.md](https://github.com/mrdulasolutions/open-gateway/blob/main/docs/UI.md).
