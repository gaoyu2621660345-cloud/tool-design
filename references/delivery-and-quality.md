# Delivery And Quality

## Versioning

Use one machine-readable version source and derive:

- window/application title;
- executable metadata;
- package filename;
- release notes;
- manual and compatibility statement.

Use semantic versions and keep one changelog. A behavior change that affects motion, protocol interpretation, parameter semantics or safety should be visible in the changelog and in the adjacent documentation.

Never overwrite or delete historical versioned executables unless the user explicitly requests cleanup.

## Artifact Set

A production-ready release usually includes:

- versioned executable;
- unversioned convenience executable or package;
- changelog entry;
- illustrated operator manual;
- protocol or compatibility note when behavior changed;
- checksums if artifacts are distributed externally.

Keep troubleshooting artifacts separate from deliverables. Render and inspect documents before delivery; keep generated page images and PDFs only as temporary quality-control files.

## Testing Strategy

Layer tests according to risk:

- protocol unit tests and shared byte vectors;
- fake-device integration tests for request, streaming and reconnect;
- planner/kinematics invariant tests;
- UI state and localization tests;
- smoke launch of the packaged executable;
- visual document review and accessibility checks;
- low-speed hardware validation.

Test observable behavior, not internal wording. Example invariants include no target overshoot, wheel speed gated during steering misalignment, zero output after focus loss, parameter import atomicity and stale telemetry disabling motion.

## Operator Documentation

Write for a reader who has never used the tool:

1. state prerequisites and safety;
2. identify the exact button, field or menu path;
3. show the expected success signal;
4. show what to do after failure;
5. explain the difference between requested, written and persisted state;
6. include annotated screenshots of live pages, not only architectural diagrams.

Do not put a long firmware capability matrix into an operator manual unless the operator must make a decision from it. Put release/porting history in the changelog or engineering guide.

## Release QA

Before publishing:

- `cargo fmt --check`;
- full workspace tests;
- release build;
- executable version metadata;
- launch smoke test;
- reconnect, stop, parameter and upgrade-path checks;
- document render and visual inspection;
- confirm old versions remain;
- confirm README points to the current manual and executable.

Record the SHA-256 when sending an executable through chat, email or a handoff document.

## Internationalization

Keep user-visible English and Chinese labels for dynamic errors too, not just menus. Include units in translations. Run a test that switches language and verifies representative dynamic strings.

## Final Handoff

Report:

- what behavior changed;
- which code path own each behavior;
- tests actually run;
- what was not tested on hardware;
- executable/manual paths and versions;
- any preserved older artifacts.
