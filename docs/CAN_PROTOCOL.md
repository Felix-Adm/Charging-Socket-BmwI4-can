# CAN protocol

**English** | [Deutsch](de/CAN_PROTOCOL.md)

[Overview](../README.md) · [Integration](INTEGRATION.md)

All IDs and frame bytes are hexadecimal; start bits, lengths, and ordinary numeric values are decimal. Byte 0 is the first byte on the wire. Start bits use LSB0/Intel numbering: bit 0 is the least significant bit of byte 0. The DBC also includes unknown fields and padding to preserve raw data.

## Message overview

| ID | DLC | Direction | Function | Payload CRC / format |
| --- | ---: | --- | --- | --- |
| `15E` | 8 | Controller → ILD | Communication enable | None |
| `161` | 8 | ILD → Controller | Observed announcement, raw bytes | Not interpreted |
| `164` | 8* | ILD → Controller | Provisional announcement view | Not interpreted |
| `1F4` | 8 | Controller → ILD | Flap motor, modes 1–5 | CRC8 / 4 |
| `1F5` | 8 | ILD → Controller | Four contact temperatures | CRC8 / 7 |
| `1F7` | 8 | Controller → ILD | Flap motor, modes 6–7 | CRC8 / 5 |
| `1FA` | 8 | Controller → ILD | Three PWM channels, auxiliary output | None |
| `1FB` | 5 | ILD → Controller | Two contact temperatures | CRC8 / 9 |
| `1FD` | 4 | Controller → ILD | CCS connector locking, modes 1–5 | CRC8 / 6 |
| `302` | 8 | ILD → Controller | CCS sensor duty cycle and history | None, alive counter at bit 60 |
| `321` | 8 | ILD → Controller | Flap motor history | None, alive counter at bit 0 |
| `3E3` | 8 | ILD → Controller | Reception diagnostics | None |
| `3E8` | 8 | ILD → Controller | Flap position, motor result | CRC8 / 1 |
| `3EE` | 4 | ILD → Controller | Auxiliary output status | None |
| `3F4` | 4 | ILD → Controller | CCS locking status | CRC8 / 3 |
| `700` | 8 | Controller → ILD | Service request | None |
| `702` | 8 | ILD → Controller | Service response, modes 1–5 | None, command multiplexer |
| `703` | 8 | ILD → Controller | Service response, modes 6–7 | None, command multiplexer |

*`164` is included as an eight-byte raw view. Earlier software findings describe a mode-dependent announcement; the hardware logs confirm neither its length nor its payload. No meanings have been assigned to individual bytes of `161`/`164`.

## CRC8 and header

The following applies to `1F4`, `1F7`, `1FD`, `1F5`, `1FB`, `3E8`, and `3F4`:

| Parameter | Value |
| --- | --- |
| Polynomial | `0x1D` |
| Initial value | `0x00` |
| Bit order | MSB first, no reflection |
| Final XOR | `0x00` |
| Input | `2B 00`, followed by payload bytes 1 through DLC−1 |
| Stored CRC | Payload byte 0 |
| Alive/TX counter | Byte 1, bits 0–3 |
| Format identifier | Byte 1, bits 4–7; see the table above |

Byte 0 and the CAN ID are not part of the CRC input. Unknown payload bits are also included in the calculation. The prefix `2B 00` alone produces `FB`. A CRC library preset with init/XOR `FF` is not equivalent.

Language-independent procedure:

```text
crc := 0
for each byte in [0x2B, 0x00] + payload[1 .. DLC-1]:
    crc := crc XOR byte
    repeat eight times:
        if (crc AND 0x80) != 0:
            crc := ((crc << 1) XOR 0x1D) AND 0xFF
        else:
            crc := (crc << 1) AND 0xFF
payload[0] := crc                 // when transmitting
// When receiving, compare against payload[0] instead.
```

Test vectors: input `2B 00 61 01 00` → `9B`, `2B 00 61 02 00` → `4F`, `2B 00 62 02 00` → `C3`. The standard hardware CAN CRC is independent of this.

For motor requests, increment the counter modulo 16 separately for each ID, then calculate the CRC. The analyzed receiver does not require an exact +1 increment: a different counter clears the repeat count. After an accepted changed counter, two further identical counter values are permitted; the third subsequent frame with the unchanged counter is rejected. Therefore, do not continuously transmit constant example frames. Initial states across all boot paths have not been fully established.

## Communication enable `15E`

The only field evaluated by the ILD decoder is `CommState`, start 2, length 2, i.e. `(byte0 >> 2) & 3`.

| Value | Example | Direct effect |
| ---: | --- | --- |
| 0 | `15E#0000000000000000` | Enable state unchanged; timeout monitoring not reset |
| 1 | `15E#0400000000000000` | Set transmission enable and reset timeout monitoring |
| 2 | `15E#0800000000000000` | Clear transmission enable and reset timeout monitoring |
| 3 | `15E#0C00000000000000` | Enable state unchanged; timeout monitoring not reset |

Values 0/3 have no enable action only in the immediate handler; the stored state can affect later fallback conditions. The remaining bits are named `IgnoredByILD`, which does not imply that they have no meaning elsewhere on a vehicle bus. No payload CRC, no counter.

The reconstructed `15E` thresholds are 1250 ticks for withdrawing the enable and 1500 ticks for the timeout flag. The effective tick duration has not been conclusively verified. No guaranteed millisecond values or sleep timings are derived from these thresholds. Repetition every 100 ms is the test parameter used in the setup.

## Motor requests `1FD`, `1F4`, `1F7`

| Field | `1FD` start/length | `1F4` / `1F7` start/length |
| --- | --- | --- |
| CRC | 0/8 | 0/8 |
| Counter | 8/4 | 8/4 |
| Format | 12/4 = 6 | 12/4 = 4 or 5, respectively |
| DriveLimitTicks | Not present | 16/8, factor 10 |
| BrakeLimitTicks | Not present | 24/8, factor 10 |
| MotorCommand | 16/4 | 32/4 |
| Unknown remaining bits | 20/12 | 36/28 |

`1FD` is exactly four bytes long and has no timing parameters. `1F4`/`1F7` are exactly eight bytes long. The DBC timing fields are already scaled in internal ticks: byte value `14` hex = 20 decimal → 200 ticks. Therefore, pass 200 to a DBC encoder with physical scaling enabled, or 20 when encoding raw values. The tick duration in milliseconds has not been established.

Command 0 does not start a new electrical drive sequence, but does not immediately stop an active one. Commands 1/2 select opposite directions; 3–15 have no dedicated directional function in the start branch examined. CCS: 1 unlocks, 2 locks, confirmed on hardware. Flap path: the same DBC names are a convention, with no mechanical confirmation.

| Example | Frame | Interpretation |
| --- | --- | --- |
| CCS unlock, counter 1 | `1FD#9B610100` | Wire example with confirmed command meaning |
| CCS lock, counter 2 | `1FD#C3620200` | Wire example with confirmed command meaning |
| Flap direction 1, counter 1 | `1F4#C841141401000000` | 200/200 ticks; mechanical direction unresolved |
| Alternative flap path, direction 2, counter 1 | `1F7#CB51141402000000` | Modes 6–7, 200/200 ticks |

Unknown bits are zero in these generated examples; this fill pattern has not been confirmed by an OEM capture. New counters alone do not trigger motor restarts. Internal interlocks and the other motor can prevent a start. A valid `1FD` resets a separate monitoring counter (threshold 4000 ticks); this does not replace `15E`. OLD and NEW fallback paths differ.

## Lighting `1FA`

| DBC field | Start/length | Meaning |
| --- | --- | --- |
| PWM1Raw | 0/12 | Channel 1 intensity |
| PWM2Raw | 12/12 | Channel 2 intensity |
| PWM3Raw | 24/12 | Channel 3 intensity |
| TripleControl_Mode1_5 | 36/2 | PWM group control in modes 1–5 |
| TripleControl_Mode6_7 | 38/2 | PWM group control in modes 6–7 |
| AuxControl_Mode1_5 | 40/2 | Auxiliary output in modes 1–5 |
| AuxControl_Mode6_7 | 42/2 | Auxiliary output in modes 6–7 |
| UnknownTail | 44/20 | Unassigned |

For all four control fields: 0 = switch off, 1 = switch on/apply, 2/3 = no output function call in this branch. These are not established flashing modes. With Triple=2/3, receiving new intensities alone does not apply them to the outputs. Both mode groups are present in the frame simultaneously; there is no mode multiplexer in the payload.

Wire values range from 0–4095 but are clamped to 1023 internally. Neither the RGB order nor the external function of the auxiliary output has been confirmed. The auxiliary output has no dedicated intensity field.

Generated examples; unused mode control fields are set to 2, unknown bits to 0:

| Mode group | Effect | Frame |
| --- | --- | --- |
| 1–5 | Off | `1FA#0000000080080000` |
| 1–5 | Channel 1 = 512, others 0, auxiliary output off | `1FA#0002000090080000` |
| 1–5 | All channels = 1023, auxiliary output off | `1FA#FFF33FFF93080000` |
| 6–7 | Off | `1FA#0000000020020000` |
| 6–7 | Channel 1 = 512, others 0, auxiliary output off | `1FA#0002000060020000` |
| 6–7 | All channels = 1023, auxiliary output off | `1FA#FFF33FFF63020000` |

No payload CRC, no alive counter. Identical frames can be processed again. This message does not change the internal mode or maintain communication enable.

## Temperatures `1F5` / `1FB`

| ID | DBC channel | Start/length | OLD internal temperature index |
| --- | --- | --- | ---: |
| `1F5` | ContactTemperature0 | 52/10 | 2 |
| `1F5` | ContactTemperature1 | 42/10 | 5 |
| `1F5` | ContactTemperature2 | 22/10 | 3 |
| `1F5` | ContactTemperature3 | 32/10 | 4 |
| `1FB` | ContactTemperature0 | 30/10 | 1 |
| `1FB` | ContactTemperature1 | 16/10 | 0 |

`T[°C] = raw × 0.5 − 45`. Raw values 0–500 are valid (−45 to 205 °C); 1023 is `NotAvailable`, and 501–1022 are outside the established valid range. Check validity before use; DBC min/max values do not enforce this check during decoding. The 0.5 °C step is the encoding resolution, not confirmed measurement accuracy.

The channel order does not correspond to L1/L2/L3/N or DC+/DC−. For grouping and mode dependence, see [FINDINGS.md](FINDINGS.md#temperature-groups).

## CCS status `3F4` and history `302`

`3F4`: after validating the CRC and format 3, `LockFeedback` is at start 16/length 8 (byte 2). Lower nibble = sensor classification; upper nibble = independent motor result. The combined DBC groups both together so that mixed pairs do not receive end-position enums:

| Byte 2 | Sensor/result | Meaning in the test setup |
| --- | --- | --- |
| `00` | 0/0 | Unlocked |
| `11` | 1/1 | Locked |
| Other | Other pairs | Ambiguous |

Flags at start 24/2 and 26/2 remain raw; they are not locking bits. Command 2 can successfully produce motor result 1: command and result values use different encodings.

`302`: byte 0, `PositionSensorDutyCycle` = raw/2 percent. A value of 22 → 11% was observed while unlocked, and 120 → 60% while locked. This is a sensor pulse ratio, not mechanical travel. Valid raw range: 0–200; 255 = invalid, 201–254 are outside the valid range. Do not classify other values as end positions based on their proximity to 11/60. The alive counter is in the upper nibble of byte 7 (start 60/4). History bytes 1–5 are updated at different times and are not an atomic snapshot.

## Flap status `3E8`, history `321`

`3E8`, CRC/format 1: sensor code at start 16/4, independent motor result at 20/4, additional code at 24/4. Evaluate the sensor and additional code only as a pair: 2/2 = open, 3/3 = closed, all other pairs = unknown. The DBC labels both fields individually, so a generic decoder may display individual end-position labels even for a contradictory pair. The application must add the pair consistency check. This is not a confirmed flap locking status.

`321`: alive counter at start 0/4, six history bytes at start 8, 16, 24, 32, 40, and 48. Physical units and individual meanings remain unresolved. No dedicated payload CRC.

## Diagnostics `3E3`, auxiliary output `3EE`

`3E3`: byte 0 = payload CRC error mask, byte 1 = repeat error mask, lower nibble of byte 2 = a separate ADC-derived code. OLD data flow: mask bit 0 represents `1F4`, bit 1 represents `1FD`. Do not extend this mapping to all other bits/variants without verification. In the OLD image, the separate code has been traced to the internal VSUP measurement path; it is not a confirmed CP, PP, or flap signal. No verified voltage conversion is available.

`3EE`: status code at start 0/4, control code at start 4/3; the remaining bits are padding. No confirmed physical on/off feedback. Neither message has a dedicated payload CRC in the packers examined.
