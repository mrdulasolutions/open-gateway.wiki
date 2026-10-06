# Releases

| Channel | Name |
|---------|------|
| PyPI | [`opengateways`](https://pypi.org/project/opengateways/) |
| CLI | `opengateways` (alias `opengateway`) |
| Import | `opengateway` |
| GHCR | `ghcr.io/mrdulasolutions/open-gateway` |
| Git tags | `v0.1.13`, … |

PyPI rejects the name `open-gateway`. The published project is **`opengateways`**.

## Current

**v0.1.13** (2026-10-05) — A runner paired before the admin account exists shows up in Add Agent. The local runner keeps `http://127.0.0.1` when the hub advertises Tailscale.

**v0.1.12** (2026-10-05) — Tailscale Serve, Funnel, and a LAN bind on this machine install the local background runner when the hub starts. Add Agent waits for it instead of showing a connect command.

**v0.1.11** (2026-10-05) — Hub startup requeues claimed start jobs. A new embedded runner adopts agents left on a revoked or stale runner. Heartbeats cannot mark an agent stopped while a start job is queued.

**v0.1.10** (2026-10-05) — Slack-style Live Ops nav (Now strip, pins, badges, settings sheet); room `@mention` stays public; hub token show/copy in Settings.

**v0.1.9** (2026-10-05) — Chat thinking row animates as three bouncing dots in the orange and violet message bubble.

**v0.1.8** (2026-10-05) — One managed agent can belong to several rooms (checkbox membership, one seat and listener per room). Add Agent joins every checked room on that one agent. Tool vault and Room workspace open without a pasted token on a local hub. Settings → People invites humans.

**v0.1.7** (2026-10-05) — Live Ops: room move fix, multi-room Add Agent, composer **Agent** button, check-in line, thinking row, ⌘K search palette with DMs and error display; collapsed sidebar full height.

**v0.1.6** (2026-10-05) — Tailnet card only when Serve is active; `OPENGATEWAY_TAILSCALE_HOSTNAME`; `make docker-up` runs host `tailscale serve` when the CLI exists.

**v0.1.5** — `make docker-up` runs `runner ensure` on the host; Add Agent on localhost does not show a copy-paste connect command.

**v0.1.4** — General room on first boot; loopback runner; SQLite WAL and quarantine; Railway volume at `/data`.

Full history: [CHANGELOG.md](https://github.com/mrdulasolutions/open-gateway/blob/main/CHANGELOG.md).

## How a tag ships

Pushing `v*` runs **Publish OSS**:

- PyPI trusted publisher: owner `mrdulasolutions`, repo `open-gateway`, workflow `publish.yml`, environment `oss-release`
- GHCR image tagged with the version

```bash
git tag v0.1.13
git push origin main --tags
```

Operator notes for that tag belong on [[Home]] and [[Tailscale]].

Canonical: [docs/OSS_RELEASE.md](https://github.com/mrdulasolutions/open-gateway/blob/main/docs/OSS_RELEASE.md).
