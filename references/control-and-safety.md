# Control And Safety

Control can mean motion, heater power, relay state, illumination, laser, pressure, torque or any other output. Apply the same principles without assuming every tool has the same control surface.

## Control Ownership

Define an owner for every stage:

```text
operator input -> requested state -> interlock -> planner/controller -> transport -> device output
```

If the device already owns a stage, bypass the host stage explicitly. Do not duplicate ramp/rate limiting, PID, kinematics or safety logic in host and device.

Keep the control mailbox as a latest-value model. A slow network must not replay a backlog of stale commands.

## Risk Classification

Classify outputs before designing UI:

| Class | Examples | Default behavior |
|---|---|---|
| Read-only | status, measurement, diagnostics | safe to poll or subscribe |
| Reversible low risk | lamp, fan, display brightness | clear apply/reset behavior |
| Persistent configuration | parameters, calibration, limits | edit/write/save separation |
| Dynamic control | motor, motion, heater, pressure | dead-man or explicit enable, bounded limits, live feedback |
| Irreversible/unsafe | firmware, erase, calibration write | modal workflow, confirmations, recovery path |

Do not apply motion-specific controls to a device that has no motion, and do not omit interlocks simply because the reference UI has none.

## Stop And Disable Policy

Define and test priorities:

1. hardware emergency stop or safety controller;
2. device fault or interlock;
3. link loss / watchdog;
4. operator stop;
5. control release, focus loss, page change or timeout.

For high-risk outputs, define whether each condition sends zero, de-energizes, disables, brakes, holds state or performs a controlled shutdown. Distinguish these states in logs and UI.

Do not rely on UI repaint or the operating system focus model alone for safety. A control worker should have its own timer, enable state and stop path.

## Planner Ownership

Use one of these models explicitly:

- **Host planner**: host computes trajectory/ramp, device executes low-level target.
- **Device planner**: host sends desired end behavior; device shapes and limits.
- **Gateway planner**: bridge/service owns shaping and safety.

Never apply two planners to one route. If the host sends a shaped value to a device that also ramps it, latency and dynamics will differ from the tested controller.

When porting firmware behavior, match the discrete update period, signed state, braking rule, saturation behavior and source-switch policy. A similar-looking curve with different stopping logic is not equivalent.

## Input And Feedback

- Separate requested target, transmitted target, device target and measured feedback.
- Show units, signs, coordinate frame and active limits.
- Define behavior when feedback is stale or absent.
- Gate outputs when the feedback required to make them safe is unavailable.
- Distinguish a released control from a disabled control and from a fault.
- Provide keyboard, pointer and remote-operation mappings only when the task needs them.

## Motion-Specific Guidance

Only when the device is a mobile chassis or motion system:

- hold direction keys or a dead-man input while moving;
- send a periodic command heartbeat and an explicit zero-speed frame;
- use device or host feedback to gate motion;
- handle pure translation, rotation and compound motion according to the actual kinematics;
- use the architecture capability to select differential, swerve, articulated or other control UI;
- derive max speed, acceleration and geometry from device parameters when possible.

Detailed RM/STM32 T planning, differential mixing and four-wheel steering strategies are in [case-study-rm-chassis.md](case-study-rm-chassis.md). Read that file only for this class of chassis.

## Control Test Matrix

At minimum verify:

- requested output, actual output and stale feedback are distinguishable;
- release, normal stop, fault stop and link loss produce the intended result;
- no stale commands replay after reconnect;
- limits and sign conventions match the device;
- platform architecture changes the available controls;
- hardware feedback loss gates unsafe output;
- destructive or persistent actions never happen as a side effect of editing.
