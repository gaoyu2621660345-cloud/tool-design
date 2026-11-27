# Architecture And UX

## Choose The Interaction Archetype

Start from the operator's task, not from a reference application's tabs.

| Tool character | Primary UI | Essential secondary views |
|---|---|---|
| Device configurator | grouped form/table, read/write/save, import/export | connection, device identity, validation and logs |
| Production test | test list or step wizard, pass/fail and traceability | measurement, limits, operator prompts and report export |
| Live controller | current targets, enable/stop, feedback and alarms | curves, raw state, configuration and diagnostics |
| Diagnostic console | connection tree, status, error codes and event timeline | logs, packets, versions and recovery actions |
| Data viewer | chart/table/image canvas and selectable signals | acquisition controls, annotations and export |
| Maintenance utility | guided actions, firmware/calibration and result summary | identity, prerequisites, progress and recovery |

A mixed tool can combine archetypes, but each high-level task should still have a clear home and a recoverable entry/exit path.

## Layout Adaptation

Do not copy a fixed page count. Adapt the shell to the task:

- persistent header when connection identity, status or a global stop must always be visible;
- left navigation for broad feature sets, tabs for small focused tools, a single wizard for linear procedures;
- side-by-side for compare/control, stacked for narrow screens and long forms;
- sticky action bar for save/apply/cancel workflows;
- modal takeover only for destructive, exclusive or sequential operations.

Design around real data density. High-rate curves, wide parameter tables, image inspection and operator instructions require different spacing and scrolling behavior.

## System Layers

Use explicit boundaries; language and framework may vary:

```text
protocol / file format       pure encode, decode and validation
transport / session          serial, TCP, UDP, USB, HTTP, CAN, SSH or bridge
device model                 identity, capabilities, fresh state and faults
workflow / command engine    parameter transaction, test sequence, control worker
UI                           rendering and user intent only
```

The UI should receive typed events or snapshots. It should not parse raw bytes or perform blocking writes.

## Connection State Machine

| State | Meaning | Operator-facing behavior |
|---|---|---|
| Disconnected | no session | inspect configuration and start connection |
| Connecting | transport/handshake in progress | show target, elapsed time and cancel |
| Connected | transport works | still wait for identity, capability and fresh data |
| Ready | required inputs are available | enable only supported actions |
| Degraded | partial data/service failure | disable unsafe actions and name the missing capability |
| Fault | device/safety fault active | guide diagnosis and explicit recovery |

Track at least last valid frame time, rate, sequence gaps and missing services. Do not display a green “connected” state as if the tool were ready to operate.

## Workflow And State Ownership

Keep four states distinct:

- **local edit state**;
- **pending command state**;
- **device acknowledged state**;
- **persisted device state**.

Use transactions for multi-step operations and surface intermediate states. If the protocol only acknowledges “received”, do not label it “persisted” or “physically applied”.

Long-running workflows need cancellation semantics, timeout, progress and an explicit recovery point. This applies to test sequences, calibration, acquisition, firmware update and large data transfer.

## Threading And Data Flow

- one worker per transport/session;
- typed event or command channels;
- latest-value mailbox for periodic control;
- bounded ring buffers for plots/events;
- background file/log writers;
- separate timer/worker for dead-man or safety output when required;
- no unbounded retry or queue growth on disconnect.

Expose worker health to the UI. “No events” is not enough to prove that parsing, subscription or logging is working.

## Offline And Reconnect Behavior

Define behavior for:

- launch while disconnected;
- reconnect after device replacement;
- stale charts, alarms and parameter drafts;
- unsaved edits when the device disconnects;
- log capture continuing without a control link;
- bridge/service restart and capability change.

Do not silently carry a previous device's snapshot into a newly connected device unless identity matching is explicit.

## UI Checklist

- Can a first-time operator identify the current device and readiness?
- Is every disabled control explained by a visible or hover reason?
- Are requested, acknowledged and measured values distinguishable?
- Can the operator recover from a failed command without restarting the app?
- Does the page structure follow the actual workflow rather than a copied screenshot?
- Are destructive actions visually separated from routine editing?
- Does the layout work at the intended screen size and data density?
