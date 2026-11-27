# Case Study: RM STM32 Chassis

Use this case only when designing an RM chassis tool or another application that explicitly adopts the same protocol and control strategy. It is not the default UI or control model for all upper-computer tools.

## Architecture

The reference tool uses:

- a pure protocol crate for frame and report encoding;
- a TCP/UDP transport worker producing typed events;
- an SSH/ROS bridge for robot-wireless operation;
- a GUI with monitor/control, parameters, logs and maintenance pages;
- a dedicated manual-motion worker that streams at a fixed period.

The direct path exposes controller protocol capabilities. The wireless path relies on services/topics exposed by the robot and can have a smaller capability set.

## Motion Path

For the current direct path:

```text
operator input -> body target -> STM32-derived T profile -> inverse kinematics
               -> steering postprocess -> periodic SET_COMBINED stream
```

For wireless `/cmd_vel`, the tool applies the same T profile before publishing. `/teleop_cmd_vel` bypasses host planning and the chassis smooths the raw operator intent.

Do not expose an S/T selector if product behavior fixes T. The control should describe the active path and smoothing owner.

## T Profile

Match the firmware `twist_shaper.c` discrete behavior:

- track signed acceleration request per axis;
- slew acceleration by `t_curve_jerk_mmps3`;
- use projected speed to decide when braking starts;
- apply `decel_scale_permille` only to slowing/braking authority;
- apply `stop_jerk_scale_permille` on explicit zero-stop;
- limit translation magnitude by one vector scale to preserve direction;
- derive yaw acceleration slew from the yaw/translation acceleration ratio;
- subdivide host publish period into the firmware control period when needed.

For a pure-rotation entry from translation, brake translation and yaw first, then start in-place rotation after shaped motion is near zero.

## Differential Drive

Use the firmware wheel signs and architecture direction parameters. The default mixing is:

```text
v_left  = vx - omega * half_track
v_right = vx + omega * half_track
```

Scale both wheel speeds together when the wheel limit is exceeded; preserve curvature and reject lateral velocity.

## Four-Wheel Steering And Drive

Inverse kinematics:

```text
vx_wheel = vx - omega * y
vy_wheel = vy + omega * x
speed    = hypot(vx_wheel, vy_wheel)
angle    = atan2(vy_wheel, vx_wheel)
```

Port the firmware strategy as a system:

- uniform scale to preserve the ICR and path curvature;
- equivalent 180-degree representation nearest the measured angle;
- 5-degree steering hysteresis around the mechanical boundary;
- normalized group progress so all wheels finish together;
- steering rate/acceleration/jerk limits;
- adaptive lock/release angle gate based on actual steering error;
- wheel torque removal when steering is offline, unreachable or saturated;
- direction-sign parameters read from the device.

Do not approximate the firmware with independent per-wheel rate limits plus `cos(error)` if matching its protection behavior is required.

## Safety Behaviors

The reference implementation uses:

- 20 ms manual streaming against the firmware command watchdog;
- immediate zero on focus loss, page change, manual disable or hard fault;
- repeated zero for a defined stop pulse;
- architecture and kinematics readiness gates;
- fresh high/low telemetry requirements;
- modal firmware update and explicit post-update confirmation when needed.

## Relevant Parameters

The tool reads live parameters for speed, acceleration, braking, T slew, wheel radius, track, wheelbase, steering rate/acceleration/jerk and steering feedback gates. Missing legacy keys use conservative defaults.

## Validation

Test T discrete sequences, projected-speed braking, pure-rotation entry, differential/swerve wheel signs, steering progress synchronization, feedback gating, saturation shutdown, stream heartbeat and focus-loss zero.
