# Publication validation

**English** | [Deutsch](de/VALIDATION.md)

[Overview](../README.md) · [Validation report with SHA256](../dbc/VALIDATION.json)

Validation baseline: 2026-10-29, Python 3.10 and cantools 45.0.0. All checks were offline. Neither a new hardware test nor an import through the SavvyCAN GUI was performed.

## DBC provenance

The combined DBC was copied byte-for-byte from the original local project. Its SHA256 is:

```text
7788b6cd7cc97f7ac676c19d0b0e24f57ddb3c851038d1cff1c76e95ad4e1610
```

The command and feedback DBCs were split from this combined DBC. The six command IDs are `15E`, `1F4`, `1F7`, `1FA`, `1FD`, and `700`; the remaining twelve IDs form the feedback DBC. Signal definitions, including scaling, enums, comments, and multiplexers, are identical to the combined DBC. The two subsets are disjoint and together cover the complete database.

The date 2026-10-15, still visible in the DBC version header, identifies the revision of the signal definitions, not the date of this publication. The SHA256 of each distributed DBC artifact is listed in the machine-readable validation report.

## Checks performed

- Loaded all three DBCs in strict mode with cantools: no overlapping signals or bit fields extending beyond the payload.
- Reran the original DBC regression suite in a local working copy: comparison with the two original command/RX databases, full bit coverage for each service multiplexer branch, captured frames, enums, and reproducible generation of the combined DBC.
- Performed 4,352 deterministic raw-data decode/encode roundtrips for the combined DBC, plus another 4,352 for the split DBCs, including comparison with the combined DBC.
- Checked all complete `ID#HEXBYTES` examples in the Markdown files for length and decodability; also checked the format identifier and CRC for protected messages.
- Checked the six lighting examples for intensities, active mode control fields, auxiliary output off, and the alternative mode group left unchanged.
- Checked eleven documented protected captured frames for CRC and format; rejected every single-bit error in these frames, as well as incorrect lengths and incorrect format identifiers with recalculated CRCs.
- Checked relative file links in the Markdown documents for existing targets; limited publication files to Markdown, DBC, and JSON.

These checks use local test tools that are not published. The validation report records the results; it does not add automatic CRC or validity checks to a DBC. Random raw-data roundtrips check preservation of all bits, not whether random data is physically meaningful.

## Independent file checks

You can perform a strict parser check with cantools 45.0.0. This short Python example only checks the databases and does not transmit any CAN frames:

```python
from pathlib import Path
import cantools

for path in sorted(Path("dbc").glob("*.dbc")):
    db = cantools.database.load_file(path, strict=True)
    print(path.name, len(db.messages), sum(len(m.signals) for m in db.messages))
```

You can then decode the documented raw frames in your own CAN tool. Useful reference values are `1F5#B070FF24934C32C9` (four values of 28.5 °C), `3F4#503911F4` (locked), and `3E8#3D1803F3FFFFFFFF` (flap closed, sensor/additional-code pair 3/3).

These tests do not establish full hardware compatibility, measurement accuracy, mechanical timing limits, missing contact assignments, or a complete charging sequence. The observed end positions apply to the test setup described.
