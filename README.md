# Embedded Host Tool Design

Codex Skill for designing and reviewing desktop upper-computer, device-console, production-test, diagnostic and data-acquisition tools for embedded controllers, instruments and equipment. It does not assume a fixed motion-control interface.

The skill focuses on decisions that are easy to get wrong in real equipment tools:

- distinguishing link presence from fresh telemetry;
- task-appropriate page archetypes instead of copied tabs and controls;
- implementation language/framework selection and multilingual interface design;
- direct-device versus gateway/service capability boundaries;
- schema-driven parameters with explicit apply/persist semantics;
- control ownership and safe stop/disable behavior when the device has hazardous outputs;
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
Use $embedded-host-tool-design to design a production-test application for an Ethernet-connected sensor controller.
```

Typical requests include:

- designing a configurator, production-test station, diagnostic console or live-data tool;
- reviewing connection, stop, reconnect or parameter-save behavior;
- porting a firmware algorithm or device state machine into the host tool;
- combining direct and gateway/remote connection modes without bypassing device safety;
- defining protocol tests, operator documentation and release checks.

## Structure

- `SKILL.md` - entrypoint and non-negotiable design rules;
- `references/architecture-and-ux.md` - tool archetypes, adaptable layouts, connection states and threading;
- `references/protocol-and-capabilities.md` - wire protocol, capability discovery, parameters, logs and firmware update;
- `references/technology-and-interface.md` - technology selection, localization, visual system, DPI and accessibility;
- `references/control-and-safety.md` - control ownership, output risk, stop policy and validation;
- `references/delivery-and-quality.md` - versioning, QA, manuals and release artifacts.
- `references/case-study-rm-chassis.md` - optional STM32 chassis, T-profile and four-wheel-steering example.
