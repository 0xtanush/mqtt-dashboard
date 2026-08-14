# Edge MQTT Control — Frontend Prototype

This is **frontend only**. The values are simulated and no backend is connected yet.

It is intentionally an operational console rather than a generic SaaS dashboard.

## Views

- **Overview** — broker state, start/stop/restart/reload, client counts, traffic, queue/backpressure, retained messages, subscriptions and load.
- **Broker Control** — service lifecycle, diagnostics and control log.
- **MQTT Console** — publish and subscription testing.
- **Security** — Dynamic Security concepts, clients, roles, ACL-oriented permissions and a future rate-limit policy surface.
- **Configuration** — structured listener, limits and file settings.
- **Telemetry** — grouped `$SYS` metrics: clients, traffic, packet activity, storage, rates and bridges.
- **Edge Node** — future Linux/eBPF metrics that `$SYS` cannot provide: process CPU/RSS, TCP retransmits/resets, interface drops, etc.

## Preview

Open `index.html` directly, or serve this directory with a static server.

A tiny optional Go server is included as `dev-server.go`:

```powershell
go run dev-server.go
```

Then open `http://localhost:8080`.

## Future API mapping

Broker:
- `GET /api/broker/status`
- `POST /api/broker/start`
- `POST /api/broker/stop`
- `POST /api/broker/restart`
- `POST /api/broker/reload`

MQTT:
- `POST /api/mqtt/publish`
- `POST /api/mqtt/subscribe`

Telemetry:
- structured data produced by the future `mosquitto-sys` library

Edge:
- structured data/events produced by the future Linux/eBPF observer

The UI is deliberately built first so we can decide which information is actually useful before implementing the remaining libraries.
