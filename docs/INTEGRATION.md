# Integration with your own controller

**English** | [Deutsch](de/INTEGRATION.md)

[Overview](../README.md) · [CAN protocol](CAN_PROTOCOL.md)

## Hardware and scope

The tests used a BMW i4 / G26 charging socket.

For your own integration, you need a Classical CAN controller, a suitable CAN transceiver, a common signal ground, and bus termination appropriate for your setup. Connect CAN-H and CAN-L to the transceiver. The power supply requirements and connector pinout of the specific socket must be known: the project documentation does not provide a fully verified external pinout, a confirmed power supply specification, or information on any internal termination resistors. MCU port names from the analysis are not connector pin numbers.

| Setting | Value used in the test setup |
| --- | --- |
| CAN type | Classical CAN, data frames |
| Bit rate | 500,000 bit/s |
| Identifier | 11-bit, not extended |
| Data length | Exactly as specified for each message; in particular, `1FD`/`3F4` = 4 bytes, `1FB` = 5 bytes |
| Bit numbering | LSB0, Intel / little endian |
| Transport | Direct CAN payloads, no ISO-TP |

Hardware configuration depends on the platform. The CAN application protocol does not require a Teensy.

## Starting communication

1. Enable reception and bus diagnostics on your CAN interface. On a two-node bus, a purely passive listen-only node does not acknowledge frames with an ACK.
2. Repeat the communication enable frame `15E#0400000000000000`. An interval of 100 ms worked in the test setup. A one-time enable expires; `1FA`, `1FD`, and service requests do not replace this enable message.
3. Watch for periodic feedback and possible announcements on `161`/`164`. Not every message is present in every mode. A missing `164` alone does not indicate a communication error.
4. Query the version separately using `700#FF00000000000000`. A matching response arrives on `702` or `703`, with command byte `00`.
5. Read configuration blocks A and B separately using `700#FF02000000000000` and `700#FF01000000000000`, and retain the raw bytes. The lower nibble of the first data byte in block A describes the stored mode. After a configuration change, readback alone does not prove that this mode is already active.
6. Control the desired function using the appropriate message and evaluate its feedback independently.

`ID#HEXBYTES` is a compact frame notation, not a program for a specific platform. For example, `1FD#9B610100` has four data bytes: `9B 61 01 00`. Do not pad it with four additional zero bytes.

The general transmission enable is not a charging-current or HV enable signal. Physical wake-up through CAN activity and the subsequent evaluation of `15E` are separate stages. A universal wake-up sequence for all hardware variants has not been established; the application may not yet process the first frame during wake-up.

## Responsibilities of your application

The following division of tasks is an integration recommendation, not a reconstructed overall BMW state machine:

| Task | Implementation |
| --- | --- |
| Maintain communication | Use a dedicated periodic sender for `15E`; initially treat 100 ms as a test parameter |
| Generate motor requests | Maintain a separate 4-bit counter for each motor ID in use, set the format, and recalculate the payload CRC |
| Validate reception | Check the ID, standard data frame type, DLC, and any applicable CRC and format identifier |
| Monitor freshness | Store the reception time for each ID; define a timeout appropriate for your application |
| Determine states | Use valid, current sensor/result pairs; treat ambiguous pairs as unknown |
| Handle service requests | Keep only one request outstanding at a time; match the response ID, module identifier, and command byte |
| Handle bus errors | Evaluate error counters and bus-off, limit pending TX frames, and prevent uncontrolled retransmission of old commands |

No timeout for your own reception monitoring is specified here as an OEM requirement: the complete set of periodic OEM transmission intervals and permissible outages has not been measured. A previously received `Locked` state must not remain a current measurement indefinitely after communication is lost. Repeated or jumping alive-counter values should be logged; the display used so far did not check for an uninterrupted reception sequence.

## CCS connector locking

For modes 1–5, `1FD` is the confirmed CCS motor path. Command 1 unlocks; command 2 locks. Examples with counter 1:

| Request | Frame |
| --- | --- |
| Unlock | `1FD#9B610100` |
| Lock | `1FD#4F610200` |

These are alternative standalone examples with the same counter. For successive transmissions, increment the counter and recalculate the CRC. A suitable next locking request with counter 2 is `1FD#C3620200`. In the project, selected motor requests were also repeated every 100 ms.

The achieved position is reported by `3F4`: only after validating the DLC, CRC, and format identifier does byte 2 mean locked (`11`) or unlocked (`00`). Other values leave the state unknown. `302` provides an additional sensor duty cycle but does not replace this combined feedback.

A different counter does not restart the same motor command. When idle, the internal motor path responds to a processed command change and additional interlock/motor conditions. Two closely spaced commands `0`, `1` do not guarantee a restart. Command `0`, stopping periodic transmissions, and disabling communication are each **not a confirmed immediate motor stop**.

## Flap and lighting

The flap motor path uses `1F4` in modes 1–5 and `1F7` in modes 6–7. The DBC names `Unlock` for 1 and `Lock` for 2 were assigned by convention in the source project; the mechanical direction has not been confirmed separately. Both IDs address the same path in different mode groups and should not be treated as two independent motors.

The measured flap position comes from `3E8`: a sensor/additional-code pair of `2/2` means open, and `3/3` means closed. The independent motor result is not part of this pair. A closed flap does not prove that the flap is locked.

For lighting on `1FA`, select the control fields appropriate for the mode group. A 12-bit brightness value alone does not activate the output: `TripleControl = 1` applies the three values. Practical values are 0–1023; higher wire values are clamped internally. Channel numbers have not yet been mapped to RGB colors. See [field layout and examples](CAN_PROTOCOL.md#lighting-1fa).

## Shutdown and diagnostics

To shut down, first stop the periodic request senders and account for frames already queued. Send `15E#0800000000000000` to disable communication. This guarantees neither immediate bus silence nor a confirmed safe motor end position: announcements may use a separate transmission path, and the motors have their own state machines.

If responses are missing, check these stages separately:

- Driver acceptance of a TX frame: the frame has only been queued locally.
- CAN ACK / actual TX completion: an active bus node acknowledges correct CAN reception; on a bus with multiple nodes, this does not uniquely identify the socket.
- ILD application response: enable state, mode, and request were processed by the appropriate application path.
- Mechanical feedback: sensor state independent of the requested command.

`3E3` reports validation problems in received application messages; its masks are not CAN ACK error counters. Incorrect bit rate, power supply, transceiver state, termination, missing enable, and the wrong mode group are separate possible causes. An oscilloscope signal alone does not prove that a request was successfully accepted.
