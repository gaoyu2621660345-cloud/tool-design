# Protocol And Capabilities

## Protocol Envelope

Define a stable envelope before adding commands. A robust binary protocol normally includes:

- start marker;
- main command and subcommand;
- request sequence;
- host or device timestamp with a documented epoch/unit;
- payload length;
- payload;
- checksum covering header and payload.

Document endianness, maximum payload, checksum algorithm and whether the checksum itself is included. Keep a strict parser that rejects short, overlong, bad-checksum and unexpected frames.

For a concrete RM chassis example, the envelope is little-endian with `0xAA55`, a 16-bit sequence, 64-bit local timestamp, 256-byte payload limit and CRC16-MODBUS over the header plus payload.

## Capability Discovery

Do not infer features from a version string alone when payload shape, parameter keys or explicit capability messages can answer directly.

- Parse known report layouts by length/version and expose unknown layouts clearly.
- Query identity and architecture after link establishment.
- Read parameter schemas for limits, types and descriptions.
- Probe optional services such as network firmware update once and cache the result.
- Mark every optional capability as unknown, supported or unsupported.

Backward compatibility should come from tolerant framing and capability probes, not a hard-coded list of every historical firmware build.

## Request/Response Discipline

- Match response to request by sequence and command IDs.
- Apply a finite request timeout and report it in the communication log.
- Do not treat an empty response as success.
- Keep high-rate telemetry out of the normal command-response path.
- Log direction, command, sequence, payload length, checksum/error and short semantic note.
- Avoid flooding logs with every 100 Hz telemetry frame; log anomalies, rates and selected samples instead.

## Motion Watchdog Contract

The host must know the device watchdog interval. For a 100 ms device watchdog, stream motion at a visibly faster bounded period such as 20–50 ms.

- Stream a latest-value mailbox, not a growing command queue.
- On intentional stop, send zero immediately and hold zero for a defined pulse.
- On link loss, let the device watchdog stop motion.
- Record which condition caused the stop.

## Parameter Protocol

Schema-driven parameter pages should support this lifecycle:

```text
READ snapshot -> edit buffer -> WRITE changed values to RAM -> SAVE RAM to Flash -> poll STATUS -> READ verify
```

Required behavior:

- Read in cursor-driven chunks when one frame cannot contain the table.
- Batch writes by payload limit.
- Return per-key acceptance codes.
- Keep invalid edits out of the write queue and explain the range/type error.
- Treat `WRITE` and `SAVE` as separate operations with separate completion states.
- Poll asynchronous saves by ticket/status rather than assuming the write response means Flash success.
- Import only into the edit buffer; require write and save afterward.
- Validate file format/version, parameter types and counts before applying any candidate.
- Skip unknown keys but surface them; make type/count mismatch atomic-fail.
- Export current edit values with device/software version and a deterministic filename.
- Provide a pre-change backup and a post-change export in operator instructions.

## Logs

Provide two views when the device exposes both:

- **Host communication log**: commands, responses, drops, CRC, sequence mismatch and parameter state transitions.
- **Device log**: decoded level, timestamp, module/tag and text, with pause, clear, level and module filtering.

“Clear” should normally clear the view, not the on-disk capture. “Pause” freezes display while recording continues. Document the current working directory or user-selected destination.

## Firmware Update

Separate network update and serial bootloader tools. Use a modal workflow and explicit phases:

- select image and validate metadata;
- disconnect/claim exclusive access;
- erase;
- write with progress;
- verify/readback;
- reboot;
- confirm the running image when dual-bank confirmation is required.

If any phase fails, report the address/range/result and keep the recovery path. Never auto-retry a destructive operation indefinitely.

## Conformance Tests

Keep shared byte-level vectors for frame encode/decode and report layouts. A fake device should exercise:

- normal request/response;
- missing and delayed responses;
- CRC corruption;
- sequence mismatch;
- truncated and unknown-length reports;
- watchdog streaming;
- reconnect and stale telemetry;
- parameter chunking, per-key failure and asynchronous save status.
