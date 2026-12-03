# Findings, measurement evidence, and open questions

**English** | [Deutsch](de/FINDINGS.md)

[Overview](../README.md)

## Sources and scope of the evidence

This publication summarizes the results of the local project `i4LadedoseCanTeensy32`. Its DBCs, analysis reports, and documented user observations serve as the sources.

## CCS locking

User observations associate `1FD`, command 1 with unlocking and command 2 with locking. The following feedback messages were correlated with the observed positions:

| State | Recorded `3F4` payload | Sensor / motor result |
| --- | --- | --- |
| Locked | `50 39 11 F4` | 1 / 1 |
| Locked | `DA 3E 11 F4` | 1 / 1 |
| Locked | `D5 34 11 F4` | 1 / 1 |
| Unlocked | `AE 3D 00 F4` | 0 / 0 |
| Unlocked | `A7 33 00 F4` | 0 / 0 |
| Unlocked | `27 38 00 F4` | 0 / 0 |

The payload CRCs match. The lower nibble comes from a sensor classification, while the upper nibble comes from the independent motor sequence. Other pairs have not been confirmed as end positions. Two additional raw flags remain unchanged in the relevant recording even though the locking state changes.

`302#780000780000FFCF` was observed while locked, followed by `302#160000160000FFCF` while unlocked. Byte 0 corresponds to a sensor duty cycle of 60% and 11%, respectively. The firmware path calculates a pulse-duration ratio; this is not a percentage of mechanical travel.

## Flap position

An initial test moved only the flap and showed the `3E8` sensor/additional-code pairs changing together between 2/2 and 3/3. The independent motor code remained 0. A second test explicitly confirmed the sequence open → closed → open:

| Time displayed in the original log | `3E8` payload | Observation |
| --- | --- | --- |
| 22:12:04.068 | `F7 15 02 F2 FF FF FF FF` | Open |
| 22:12:25.124 | `3D 18 03 F3 FF FF FF FF` | Closed |
| 22:12:29.080 | `C3 10 02 F2 FF FF FF FF` | Open again |

The timestamps are unchanged log entries from 2026-10-13, with no additional time zone assigned. The compact display collected only the last value per ID within a time window: these timestamps are not precise times of mechanical movement. In the second log, 33 of the 37 flap-status samples were 2/2 and four were 3/3. `3F4` remained at 0/0 and `302` at 11%.

This observation confirms flap position, but neither flap locking nor the direction of motor B commands. The names 1=`Unlock` and 2=`Lock` in the flap motor path are the convention chosen in the source project.

## Temperature groups

The wire formula `raw/2 − 45` is established for all four analyzed images. The documented BMW functional context identifies monitoring the temperatures of the connector contacts as an ILD task. The ADC characteristic and calibration paths support this interpretation. No independent reference temperature measurement is available.

| Recorded frame | Raw values in DBC channel order | Temperature |
| --- | --- | --- |
| `1F5#B070FF24934C32C9` | 147, 147, 147, 147 | 28.5 °C each |
| `1FB#CA9E883C22` | 136, 136 | 23.0 °C each |

The OLD mode logic provides the following internal temperature indices:

| Mode | Indices | Inferred group, not an official name |
| ---: | --- | --- |
| 1 | 2, 5 | Single-phase AC |
| 2 | 2, 3, 4, 5 | Three-phase AC |
| 3 | 2, 3, 4, 5 | Another three-phase AC variant |
| 4 | 0, 1, 2, 5 | DC and single-phase AC |
| 5 | 0, 1, 2, 3, 4, 5 | DC and three-phase AC |
| 6 | 0, 1 | DC variant |
| 7 | 0, 1 | Another DC variant |

The index sets are findings from the software. The AC/DC names are a strongly supported inference, not confirmed BMW mode names or a connector pinout. In OLD, the scheduler sends `1FB` only in modes 4/5. For the pair of temperatures in modes 6/7, there is an alternative packer for `1F8`; this message is **not** included in the published, validated DBCs. These findings do not establish complete coverage of all modes.

| DBC channel | OLD index | OLD ADC input |
| --- | ---: | --- |
| `1F5` ContactTemperature0 | 2 | AN7 |
| `1F5` ContactTemperature1 | 5 | AN4 |
| `1F5` ContactTemperature2 | 3 | AN6 |
| `1F5` ContactTemperature3 | 4 | AN5 |
| `1FB` ContactTemperature0 | 1 | AN3 |
| `1FB` ContactTemperature1 | 0 | AN2 |

The ADC inputs apply to the board examined. Neither table uniquely maps the channels to L1/L2/L3/N or DC+/DC−.

The functional context documented in the source project describes Pilot and Proxy as passed through to the CCU. None of the reconstructed raw codes is therefore labeled as a confirmed CP/PP signal. These findings do not replace a complete charging control system.
