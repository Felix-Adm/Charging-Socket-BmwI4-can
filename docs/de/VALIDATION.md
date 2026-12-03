# Validierung der Veröffentlichung

[English](../VALIDATION.md) | **Deutsch**

[Zur Übersicht](../../README.de.md) · [Prüfbericht mit SHA256](../../dbc/VALIDATION.json)

Prüfstand: 29.10.2026, Python 3.10 und cantools 45.0.0. Alle Prüfungen sind offline. Es wurde weder ein neuer Hardwareversuch noch ein Import über die SavvyCAN-GUI durchgeführt.

## Herkunft der DBCs

Die Gesamt-DBC wurde byteidentisch aus dem lokalen Ursprungsprojekt übernommen. Ihre SHA256 ist:

```text
7788b6cd7cc97f7ac676c19d0b0e24f57ddb3c851038d1cff1c76e95ad4e1610
```

Die Befehls- und Rückmeldungs-DBCs wurden aus dieser Gesamt-DBC getrennt. Die sechs Befehls-IDs sind `15E`, `1F4`, `1F7`, `1FA`, `1FD`, `700`; alle übrigen zwölf IDs bilden die Rückmeldungs-DBC. Die Signaldefinitionen einschließlich Skalierungen, Enums, Kommentare und Multiplexer sind identisch mit der Gesamt-DBC. Die beiden Teilmengen sind disjunkt und zusammen vollständig.

Ein im Versionsheader der DBC weiterhin sichtbares Datum 15.10.2026 bezeichnet den Stand der Signaldefinitionen, nicht das Datum dieser Veröffentlichung. Die SHA256 jedes ausgelieferten DBC-Artefakts steht im maschinellen Prüfbericht.

## Ausgeführte Prüfungen

- Alle drei DBCs strikt mit cantools geladen: keine überlappenden Signale oder außerhalb der Payload liegenden Bitfelder.
- Die ursprüngliche DBC-Regressionssuite in einer lokalen Arbeitskopie erneut ausgeführt: Vergleich mit den beiden ursprünglichen Command-/RX-Datenbanken, vollständige Bitabdeckung je Service-Multiplexerzweig, Messframes, Enums und reproduzierbare Erzeugung der Gesamt-DBC.
- 4.352 deterministische Rohdaten-Decode-/Encode-Roundtrips für die Gesamt-DBC; weitere 4.352 für die getrennten DBCs einschließlich Vergleich mit der Gesamt-DBC.
- Alle vollständigen `ID#HEXBYTES`-Beispiele in den Markdown-Dateien auf Länge und Dekodierbarkeit geprüft; bei geschützten Nachrichten zusätzlich auf Formatkennung und CRC.
- Die sechs Beleuchtungsbeispiele auf Intensitäten, aktive Modussteuerfelder, Aux aus und unveränderte alternative Modusgruppe geprüft.
- Elf dokumentierte geschützte Messframes auf CRC und Format geprüft; sämtliche einzelnen Bitfehler dieser Frames sowie falsche Länge und falsche Formatkennung bei neu berechneter CRC abgewiesen.
- Relative Dateilinks in den Markdown-Dokumenten auf vorhandene Ziele geprüft; Veröffentlichungsdateien auf die Typen Markdown, DBC und JSON begrenzt.

Diese Prüfungen verwenden lokale Testwerkzeuge, die nicht veröffentlicht werden. Der Prüfbericht dokumentiert das Ergebnis; er fügt einer DBC keine automatische CRC- oder Gültigkeitsprüfung hinzu. Zufällige Raw-Roundtrips prüfen die Erhaltung aller Bits, nicht die physikalische Sinnhaftigkeit zufälliger Daten.

## Unabhängige Prüfung der Dateien

Mit cantools 45.0.0 lässt sich eine strikte Parserprüfung durchführen. Dieses kurze Python-Beispiel dient nur zum Prüfen der Datenbanken und sendet keine CAN-Frames:

```python
from pathlib import Path
import cantools

for path in sorted(Path("dbc").glob("*.dbc")):
    db = cantools.database.load_file(path, strict=True)
    print(path.name, len(db.messages), sum(len(m.signals) for m in db.messages))
```

Danach können die dokumentierten Rohframes im eigenen CAN-Werkzeug dekodiert werden. Geeignete Vergleichswerte sind `1F5#B070FF24934C32C9` (viermal 28,5 °C), `3F4#503911F4` (verriegelt) und `3E8#3D1803F3FFFFFFFF` (Klappe geschlossen, Sensor-/Zusatzcode 3/3).

Nicht durch diese Tests belegt sind die vollständige Hardwarekompatibilität, Messgenauigkeit, mechanischen Zeitgrenzen, fehlenden Kontaktzuordnungen oder ein vollständiger Ladeablauf. Die beobachteten Endlagen gelten für den beschriebenen Versuchsaufbau.
