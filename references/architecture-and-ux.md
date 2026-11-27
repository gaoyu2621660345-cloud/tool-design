# Architecture And UX

## System Layers

Use four explicit boundaries. Adapt names and languages to the project, but keep responsibilities separate:

```text
protocol / wire format      pure serialization and validation; no sockets
transport / device session  TCP, UDP, serial, SSH or bridge workers; reconnect and liveness
application state          device capabilities, telemetry history, parameter model, safety gates
UI                         pages, controls, charts, dialogs; never blocks on I/O
```

Put the motion heartbeat in its own worker when UI frames can stall. The worker owns the single motion mailbox; the UI only publishes intent, enable state and current input.

## Connection State Machine

Use states that tell the operator whether work can begin:

| State | Meaning | Allowed actions |
|---|---|---|
| Disconnected | No transport | Edit local configuration; start connection |
| Connecting | Transport handshake in progress | Cancel; show elapsed time and target |
| Link up | Transport exists but device is not ready | Wait for identity, capability and fresh telemetry |
| Ready | Identity and required feedback are fresh | Permit the capabilities actually reported |
| Degraded | Link exists but telemetry, bridge or a service is stale | Disable motion or restricted features; show the exact missing input |
| Fault | Safety or device fault is active | Permit diagnosis and explicit recovery only |

Separate “transport connected” from “device ready”. Also track packet rates, latest telemetry age and sequence gaps.

## Page Model

A practical operator tool usually needs one persistent top bar and a small number of task pages:

- **Top bar**: connection target, firmware/architecture, liveness, link rates, language, global stop.
- **Monitor/control**: live plots, manual input, current targets, actual feedback, faults and safety gates.
- **Parameters**: schema-driven table, read/write/save, import/export and summaries.
- **Logs**: tool communication log and device log, record/pause/clear/filter controls.
- **Maintenance/settings**: connection profiles, credentials, version query and firmware update entry points.

Keep global stop visible on every page. Put firmware update and other brick-risk workflows in dedicated modal tools, not ordinary tabs.

## Operator Feedback Rules

- Use explicit text such as `Reading`, `Written to RAM`, `Saved to Flash`, `Feedback stale` and `Driver not ready`.
- Distinguish requested target, streamed target, actual feedback and predicted steady state.
- Show units in controls and tables.
- When a control is disabled, show the reason next to it or on hover; do not leave a silent disabled button.
- Preserve color consistency: one color for edited, one for unsaved, one for fault, one for healthy.
- Provide a copyable reason and timestamp for every stopped motion, failed save or disconnected link.

## Threading And Data Flow

- Transport workers emit typed events into a channel.
- The UI drains events; it does not call blocking socket reads.
- Telemetry ring buffers have a bounded history and a “since connection” window.
- The motion worker samples OS keys/focus independently so a slow repaint cannot stop the command heartbeat.
- Configuration and logs use the file system outside the UI thread where writes may block.

## Direct And Bridged Topologies

Treat direct and wireless/bridged modes as distinct topologies with their own capability matrix:

| Capability | Direct device | Bridged through robot/service |
|---|---|---|
| Raw protocol | Usually full | Depends on exposed API |
| Parameters | Often raw read/write/save | Often unavailable or service-gated |
| Firmware upgrade | Full vendor path | Usually unavailable |
| Device logs | Raw stream | May be unavailable |
| Motion | Device protocol or body twist | Topic/service/API contract |

Never silently emulate a missing capability. State where the operator must switch to direct mode.

## Architecture Review Checklist

- Is there one authoritative source for device capabilities?
- Can the operator distinguish link presence from fresh data?
- Can two control sources write motion concurrently?
- Does every worker have a stop condition and bounded queue?
- Are timeouts and stale-data thresholds aligned with the device watchdog?
- Can the UI recover from reconnect without stale charts, stale faults or stale parameter edits?
- Is the riskiest action visually and behaviorally separated from routine settings?
