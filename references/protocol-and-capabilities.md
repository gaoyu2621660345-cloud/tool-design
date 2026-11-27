# Protocol And Capabilities

## Define The Contract

Choose a protocol appropriate to the device and workflow:

- request/response for commands and queries;
- streaming packets for high-rate telemetry;
- events for asynchronous faults and state changes;
- files or structured messages for bulk data;
- pub/sub or service APIs for gateways and robot software.

Document transport, framing, encoding, endianness, field units, sequence/request IDs, timeout and error model. Version the public contract, but also detect capability at runtime when optional fields or services differ.

## Device Capability Model

Represent each capability as available, unavailable, unknown or temporarily not ready. Use explicit discovery or probing:

- identity and hardware/software version;
- architecture or installed modules;
- parameter schema;
- supported commands and optional services;
- firmware-update capability;
- diagnostics/log availability;
- required feedback services.

A version string can identify a build, but it should not be the only evidence that a command, parameter or service exists.

## Request And Event Discipline

- pair requests and responses by request ID or sequence;
- reject malformed, short, overlong and bad-checksum frames;
- apply bounded timeouts;
- distinguish timeout, transport loss, device error and unsupported command;
- preserve relevant error detail without exposing raw secrets;
- keep high-rate telemetry out of the command-response queue;
- avoid unbounded log noise from repetitive status packets.

For streaming control, use a latest-value mailbox rather than a replayable queue. Define the command disable/stop value when the stream is interrupted.

## Parameters And Configuration

Parameter behavior is protocol-specific, but robust tools generally support:

```text
discover/read -> edit -> validate -> apply/write -> persist -> verify/readback
```

Separate local edits from device state. If devices distinguish RAM and non-volatile storage, the UI must distinguish them too.

For schema-driven parameters:

- decode type, count, range and description from the device;
- keep local validation ahead of transport to improve feedback;
- still display the authoritative device rejection;
- handle schema growth without a hard-coded copy of every key;
- record which keys changed and which were rejected.

For import/export:

- include a format identifier and version;
- include target model/firmware where relevant;
- validate all imported entries before partial application;
- report matched, changed, skipped and mismatched entries;
- make import semantics explicit: edit only, apply, or persist;
- never write a file directly into device storage without an application step unless the protocol deliberately defines that behavior.

## Logs And Diagnostics

Provide separate channels when the system has both host and device logs. Include timestamp, source, severity and a stable module/tag. Offer pause, clear-view and record-to-file without conflating UI visibility with on-disk capture.

Useful fault evidence includes:

- app and device versions;
- connection topology and target;
- time of reproduction;
- host communication log;
- device logs/events;
- relevant configuration or parameter export;
- screenshot/video when UI state matters.

## Firmware Update And Recovery

Use a dedicated modal or guided tool. Validate the image before erase, show phases, prevent a second writer, and define behavior for power loss or disconnect.

Keep recovery separate from normal operation. Do not auto-repeat an erase/write indefinitely, and do not hide whether the device is running the old or new image.

## Test Strategy

Use protocol vectors and a fake device/endpoint to cover:

- normal encode/decode;
- version or capability fallback;
- truncated, unknown and corrupted packets;
- timeouts, sequence gaps and reconnects;
- parameter chunking and per-key failure;
- stale/duplicate events;
- long-running task cancellation;
- firmware update phase failures.
