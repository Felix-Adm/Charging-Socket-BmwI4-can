# BMW i4 / G26 Charging Socket CAN

[English](README.md) | **Deutsch**

CAN-Datenbanken und Integrationsbeschreibung für die integrierte Ladedosen-Elektronik (ILD) des BMW i4 / G26.

**Dieses Repository enthält ausschließlich DBCs und Dokumentation.**



## DBC auswählen

| Datei | Inhalt |
| --- | --- |
| [BMW_i4_G26_ChargingInlet.dbc](dbc/BMW_i4_G26_ChargingInlet.dbc) | Vollständige Datenbank: 18 Nachrichten, 228 Signale; empfohlener Einstieg |
| [BMW_i4_G26_Commands.dbc](dbc/BMW_i4_G26_Commands.dbc) | Nur die 6 Anforderungen vom eigenen Steuergerät an die Dose |
| [BMW_i4_G26_Feedback.dbc](dbc/BMW_i4_G26_Feedback.dbc) | Nur die 12 Rückmeldungen einschließlich Serviceantworten |



Getesteter Bus: **Classical CAN, 500 kbit/s, Standard-IDs mit 11 Bit**. `Tester` in der DBC bezeichnet das eigene Steuergerät, `ILD` die Dose.

## Einstieg

1. [Hardware und Integration](docs/de/INTEGRATION.md): Voraussetzungen, Kommunikationsstart, Betriebsablauf und Fehlerbehandlung.
2. [CAN-Protokoll](docs/de/CAN_PROTOCOL.md): Nachrichtenübersicht, Bitfelder, CRC, Zähler, Motoren, Licht und Sensoren.
3. [Erkenntnisse und Grenzen](docs/de/FINDINGS.md): Messbelege, Temperaturgruppen und noch offene Fragen.
4. [Validierung](docs/de/VALIDATION.md) und [maschineller Prüfbericht](dbc/VALIDATION.json).

Für einen bereits korrekt angeschlossenen Aufbau ist `15E#0400000000000000` die Kommunikationsfreigabe. Im Versuchsaufbau wurde sie alle 100 ms gesendet. Anschließend kann beispielsweise `700#FF00000000000000` die Version abfragen. Die 100 ms sind ein erprobtes Testintervall, keine nachgewiesene BMW-Sollperiode. Vollständiger Ablauf: [Integration](docs/de/INTEGRATION.md).

## Was belegt ist

| Funktion | Erkenntnis |
| --- | --- |
| CCS-Steckerverriegelung | `1FD`, Befehl 1 entriegelt, 2 verriegelt; an der getesteten Dose bestätigt |
| CCS-Rückmeldung | `3F4`, Byte 2: `00` entriegelt, `11` verriegelt; andere Paare nicht eindeutig |
| Klappenstellung | `3E8`, Sensor-/Zusatzcode `2/2` offen, `3/3` geschlossen; bestätigt durch manuelle Bewegung |
| Temperaturen | Vier Werte auf `1F5`, zwei auf `1FB`; `°C = Rohwert / 2 - 45` |
| Beleuchtung | Drei PWM-Kanäle auf `1FA`; Ansteuerung funktioniert, RGB-Reihenfolge noch offen |
| Service | Direkte Anfragen auf `700`, Antworten auf `702` oder `703`; kein ISO-TP |

DBC-Decoder prüfen üblicherweise keine Payload-CRC, Zählerfolge, Datenaktualität oder zusammengehörigen Zustandsfelder. Das muss die integrierende Anwendung übernehmen. Klappe geschlossen bedeutet nicht Klappe verriegelt; ein gesendeter Verriegelungsbefehl ist keine Rückmeldung.

Die Kontaktreihenfolge L1/L2/L3/N bzw. DC+/DC−, die mechanische Richtung des Klappenmotors und der vollständige Stecker-Pinplan sind noch nicht bestätigt. Der untersuchte CAN beschreibt die lokale Ladedosen-Elektronik; eine vollständige Ladesteuerung einschließlich CP/PP, PLC und Leistungsfreigabe ist hier nicht rekonstruiert.
