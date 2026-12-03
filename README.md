# BMW i4 / G26 Charging Socket CAN

**English** | [Deutsch](README.de.md)

CAN databases and integration documentation for the integrated charging socket electronics (ILD) of the BMW i4 / G26.

**This repository contains only DBC files and documentation.**

## Choosing a DBC

| File | Contents |
| --- | --- |
| [BMW_i4_G26_ChargingInlet.dbc](dbc/BMW_i4_G26_ChargingInlet.dbc) | Complete database: 18 messages, 228 signals; recommended starting point |
| [BMW_i4_G26_Commands.dbc](dbc/BMW_i4_G26_Commands.dbc) | Only the 6 requests sent from your own controller to the socket |
| [BMW_i4_G26_Feedback.dbc](dbc/BMW_i4_G26_Feedback.dbc) | Only the 12 feedback messages, including service responses |

Tested bus: **Classical CAN, 500 kbit/s, standard 11-bit IDs**. In the DBC, `Tester` refers to your own controller and `ILD` to the socket.

## Getting started

1. [Hardware and integration](docs/INTEGRATION.md): prerequisites, starting communication, operating sequence, and error handling.
2. [CAN protocol](docs/CAN_PROTOCOL.md): message overview, bit fields, CRC, counters, motors, lighting, and sensors.
3. [Findings and limitations](docs/FINDINGS.md): measurement evidence, temperature groups, and remaining questions.
4. [Validation](docs/VALIDATION.md) and [machine-readable validation report](dbc/VALIDATION.json).

For a setup that is already wired correctly, `15E#0400000000000000` enables communication. In the test setup, it was sent every 100 ms. Afterwards, for example, `700#FF00000000000000` can be used to query the version. The 100 ms interval was tested successfully; it is not a verified BMW-specified period. For the complete sequence, see [Integration](docs/INTEGRATION.md).

## What has been established

| Function | Finding |
| --- | --- |
| CCS connector locking | `1FD`, command 1 unlocks, command 2 locks; confirmed on the tested socket |
| CCS feedback | `3F4`, byte 2: `00` means unlocked, `11` means locked; other pairs are ambiguous |
| Flap position | `3E8`, sensor/additional code `2/2` means open, `3/3` means closed; confirmed by manual movement |
| Temperatures | Four values on `1F5`, two on `1FB`; `°C = raw value / 2 - 45` |
| Lighting | Three PWM channels on `1FA`; control works, RGB order remains unknown |
| Service | Direct requests on `700`, responses on `702` or `703`; no ISO-TP |

DBC decoders generally do not check payload CRCs, counter sequences, data freshness, or related state fields. The integrating application must handle these checks. A closed flap does not mean a locked flap; sending a locking command is not feedback.

The contact order L1/L2/L3/N and DC+/DC−, the mechanical direction of the flap motor, and the complete connector pinout have not yet been confirmed. The CAN bus examined here covers the local charging socket electronics; a complete charging control system, including CP/PP, PLC, and power enable, has not been reconstructed here.
