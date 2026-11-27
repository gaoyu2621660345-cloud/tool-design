# Embedded Host Tool Design

Codex Skill for designing and reviewing desktop upper-computer and test tools for embedded chassis, controllers, robots, and test equipment.

The skill focuses on decisions that are easy to get wrong in real equipment tools:

- distinguishing link presence from fresh telemetry;
- single-writer motion control and explicit safety stops;
- direct-device versus robot/service capability boundaries;
- schema-driven parameters with separate RAM-write and Flash-save semantics;
- host-side versus device-side motion smoothing ownership;
- STM32-style T planning, swerve inverse kinematics and steering feedback gates;
- logs and configuration backups that are useful as fault evidence;
- versioned executables, manuals, test vectors and preserved release artifacts.

## Use The Skill

Clone the repository into the Codex skills directory using the skill name as the folder:

```bash
git clone https://github.com/gaoyu2621660345-cloud/tool-design.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/embedded-host-tool-design"
```

Then invoke it explicitly:

```text
Use $embedded-host-tool-design to design a safe Windows test tool for an Ethernet-connected motion controller.
```

Typical requests include:

- designing a new embedded desktop test tool;
- reviewing motion, stop, reconnect or parameter-save behavior;
- porting a firmware planner or inverse-kinematics strategy into the host tool;
- adding direct/wireless connection modes without bypassing device safety;
- defining protocol tests, operator documentation and release checks.

## Structure

- `SKILL.md` - entrypoint and non-negotiable design rules;
- `references/architecture-and-ux.md` - system layers, connection states, pages and threading;
- `references/protocol-and-capabilities.md` - wire protocol, capability discovery, parameters, logs and firmware update;
- `references/motion-and-safety.md` - command ownership, T profile, swerve decomposition, steering gates and tests;
- `references/delivery-and-quality.md` - versioning, QA, manuals and release artifacts.
