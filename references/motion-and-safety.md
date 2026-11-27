# Motion And Safety

## Control Ownership

Define one owner for each stage:

```text
operator input -> body target -> planner -> inverse kinematics -> steering postprocess -> actuator stream
```

If the device already owns a stage, bypass the host stage explicitly. The most common defect is double smoothing: host applies T/S shaping and the device applies another controller on the same route.

Use one motion mailbox with one active writer. Disable or park the previous writer synchronously when manual control arms.

## Stop Policy

Specify and test priorities:

1. safety fault / emergency stop;
2. link loss or device watchdog;
3. window focus loss or navigation away from the live control page;
4. explicit stop button;
5. key/joystick release.

An emergency stop should send zero and the device-specific inhibit/disable action. A normal stop should send zero without unnecessarily disabling the transport.

Do not depend on UI repaint to keep or stop motion. Run the motion heartbeat in a dedicated worker with its own timer and focus probe.

## Body Planner

When aligning a host tool to device firmware, port the actual discrete algorithm and control period, not just its limits.

For the RM STM32 T path:

- track a signed acceleration request per axis;
- limit acceleration changes by `t_curve_jerk_mmps3`;
- brake when speed projected through the remaining acceleration slew reaches the target;
- use `decel_scale_permille` only for slowing/braking authority;
- use `stop_jerk_scale_permille` for an explicit zero-speed stop;
- preserve translation direction by scaling the vector when its magnitude exceeds the limit;
- derive yaw T slew from the yaw/translation acceleration ratio;
- subdivide the host publish period into the device control period when they differ.

If the host intentionally adds a pure-rotation entry policy, brake translation and yaw first, then begin the pure rotation after shaped output is near zero. This avoids an outward intermediate steering pose.

Do not expose an S/T selector if the product requirement fixes one profile; hide or remove a control that no longer changes behavior.

## Four-Wheel Steer And Drive

For a swerve-style chassis, decompose the shaped body twist into per-wheel velocity vectors:

```text
vx_wheel = vx - omega * y
vy_wheel = vy + omega * x
speed    = hypot(vx_wheel, vy_wheel)
angle    = atan2(vy_wheel, vx_wheel)
```

Port these device strategies together:

- uniform scaling of all wheel speeds to preserve the ICR and path curvature;
- choose the equivalent 180-degree steering representation nearest the measured angle;
- use a hysteresis band around the mechanical steering boundary to prevent chatter;
- convert commanded steering motion through a trajectory generator rather than stepping directly;
- synchronize all wheels on one normalized progress;
- bound steering rate, acceleration and jerk;
- gate wheel torque from measured steering error with adaptive lock/release angles;
- force wheel speed to zero when steering is offline, unreachable or mechanically saturated.

Do not replace this with a simple per-wheel rate limit plus `cos(error)` if the requirement is to match the firmware. That approximation can still trip stall/overload protection during large pose changes.

## Differential Drive

For two-wheel differential drive:

```text
v_left  = vx - omega * track / 2
v_right = vx + omega * track / 2
```

Scale both wheels by one common factor when the wheel-speed limit is exceeded. Reject lateral velocity rather than silently applying it to another axis.

## Input Mapping

Keep intended steady-state speed separate from the held direction keys:

- forward/reverse use configured `Vx` and zero yaw;
- pure rotation uses zero linear speed and configured yaw;
- combinations use both configured values;
- swerve lateral motion uses configured `Vy`;
- releasing the key sends a zero target; releasing the tool/stop button exits the manual-control mode.

Expose the sign convention and axes beside the controls or in the operating manual.

## Limits And Parameter Mapping

Load limits from the live device snapshot when available:

- maximum Vx, Vy and yaw rate;
- linear and angular acceleration;
- T-curve acceleration slew;
- braking multiplier and zero-stop multiplier;
- wheel radius, track and wheelbase;
- steering rate, acceleration, jerk and feedback gates;
- wheel-direction and steering-direction signs.

Fallback defaults must be conservative and clearly identified as legacy behavior.

## Motion Test Matrix

At minimum verify:

- first movement ramps from zero and does not jump;
- key release approaches zero without overshoot or opposite motion;
- forward-to-turn and translation-to-pure-rotation transitions do not create an unsafe intermediate steer pose;
- 4WS feedback delay holds wheel torque until alignment;
- steering saturation removes wheel drive;
- differential and swerve architectures produce expected wheel signs;
- focus loss, page change, explicit stop and link loss send zero within the required time;
- each tuning parameter changes the intended observable behavior and nothing else.
