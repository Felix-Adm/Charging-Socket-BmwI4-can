# CAN-Protokoll

[English](../CAN_PROTOCOL.md) | **Deutsch**

[Zur Übersicht](../../README.de.md) · [Integration](INTEGRATION.md)

Alle IDs und Framebytes sind hexadezimal, Startbits/Längen und gewöhnliche Zahlenwerte dezimal. Byte 0 ist das erste Wirebyte. Startbits sind LSB0/Intel: Bit 0 ist das niederwertigste Bit von Byte 0. Die DBC enthält auch unbekannte Felder und Padding, damit Rohdaten erhalten bleiben.

## Nachrichtenübersicht

| ID | DLC | Richtung | Funktion | Payload-CRC / Format |
| --- | ---: | --- | --- | --- |
| `15E` | 8 | Controller → ILD | Kommunikationsfreigabe | keine |
| `161` | 8 | ILD → Controller | Beobachtete Ankündigung, Rohbytes | nicht interpretiert |
| `164` | 8* | ILD → Controller | Vorläufige Ankündigungsansicht | nicht interpretiert |
| `1F4` | 8 | Controller → ILD | Klappenmotor, Modi 1–5 | CRC8 / 4 |
| `1F5` | 8 | ILD → Controller | Vier Kontakttemperaturen | CRC8 / 7 |
| `1F7` | 8 | Controller → ILD | Klappenmotor, Modi 6–7 | CRC8 / 5 |
| `1FA` | 8 | Controller → ILD | Drei PWM-Kanäle, Zusatzausgang | keine |
| `1FB` | 5 | ILD → Controller | Zwei Kontakttemperaturen | CRC8 / 9 |
| `1FD` | 4 | Controller → ILD | CCS-Steckerverriegelung, Modi 1–5 | CRC8 / 6 |
| `302` | 8 | ILD → Controller | CCS-Sensor-Tastgrad und Verlauf | keine, Alive bei Bit 60 |
| `321` | 8 | ILD → Controller | Klappenmotor-Verlauf | keine, Alive bei Bit 0 |
| `3E3` | 8 | ILD → Controller | Empfangsdiagnose | keine |
| `3E8` | 8 | ILD → Controller | Klappenstellung, Motorergebnis | CRC8 / 1 |
| `3EE` | 4 | ILD → Controller | Zusatzausgang-Status | keine |
| `3F4` | 4 | ILD → Controller | CCS-Verriegelungsstatus | CRC8 / 3 |
| `700` | 8 | Controller → ILD | Serviceanforderung | keine |
| `702` | 8 | ILD → Controller | Serviceantwort, Modi 1–5 | keine, Befehlsmultiplexer |
| `703` | 8 | ILD → Controller | Serviceantwort, Modi 6–7 | keine, Befehlsmultiplexer |

*`164` ist als acht Byte breite Rohansicht enthalten. Die früheren Softwarebefunde nennen eine modusabhängige Ankündigung; die Hardwarelogs bestätigen weder ihre Länge noch die Payload. Keine Bytebedeutungen von `161`/`164` sind zugewiesen.

## CRC8 und Header

Für `1F4`, `1F7`, `1FD`, `1F5`, `1FB`, `3E8` und `3F4` gilt:

| Parameter | Wert |
| --- | --- |
| Polynom | `0x1D` |
| Initialwert | `0x00` |
| Bitreihenfolge | MSB zuerst, keine Reflexion |
| Abschließendes XOR | `0x00` |
| Eingabe | `2B 00`, danach Payloadbytes 1 bis DLC−1 |
| Gespeicherte CRC | Payloadbyte 0 |
| Alive-/TX-Counter | Byte 1, Bits 0–3 |
| Formatkennung | Byte 1, Bits 4–7; nach obiger Tabelle |

Byte 0 und die CAN-ID gehören nicht zur CRC-Eingabe. Auch unbekannte Payloadbits gehören zur Berechnung. Der Präfix `2B 00` allein ergibt `FB`. Eine CRC-Bibliotheksvorgabe mit Init/XOR `FF` ist nicht gleichwertig.

Sprachunabhängiger Ablauf:

```text
crc := 0
für jedes byte in [0x2B, 0x00] + payload[1 .. DLC-1]:
    crc := crc XOR byte
    achtmal:
        wenn (crc AND 0x80) != 0:
            crc := ((crc << 1) XOR 0x1D) AND 0xFF
        sonst:
            crc := (crc << 1) AND 0xFF
payload[0] := crc                 // beim Senden
// Beim Empfang stattdessen mit payload[0] vergleichen.
```

Prüfvektoren: Eingabe `2B 00 61 01 00` → `9B`, `2B 00 61 02 00` → `4F`, `2B 00 62 02 00` → `C3`. Die normale Hardware-CAN-CRC bleibt davon unabhängig.

Für Motoranforderungen je ID den Counter modulo 16 erhöhen und danach die CRC berechnen. Der analysierte Empfänger verlangt keinen exakten +1-Schritt: Ein anderer Counter löscht die Wiederholungszählung. Nach einem akzeptierten geänderten Counter sind zwei weitere identische Counter zulässig; der dritte unveränderte Folgeframe wird abgewiesen. Deshalb keine konstanten Beispieltelegramme als Dauersender verwenden. Anfangszustände nach allen Bootpfaden sind nicht vollständig geklärt.

## Kommunikationsfreigabe `15E`

Einzig im ILD-Decoder ausgewertetes Feld: `CommState`, Start 2, Länge 2, also `(byte0 >> 2) & 3`.

| Wert | Beispiel | Direkte Wirkung |
| ---: | --- | --- |
| 0 | `15E#0000000000000000` | Freigabe unverändert, Zeitüberwachung nicht zurückgesetzt |
| 1 | `15E#0400000000000000` | Sendefreigabe setzen und Zeitüberwachung zurücksetzen |
| 2 | `15E#0800000000000000` | Sendefreigabe löschen und Zeitüberwachung zurücksetzen |
| 3 | `15E#0C00000000000000` | Freigabe unverändert, Zeitüberwachung nicht zurückgesetzt |

0/3 sind nur im unmittelbaren Handler ohne Freigabeaktion; der gespeicherte Zustand kann spätere Fallbackbedingungen beeinflussen. Die übrigen Bits heißen `IgnoredByILD`, was keine allgemeine Bedeutungslosigkeit auf einem Fahrzeugbus behauptet. Keine Payload-CRC, kein Counter.

Die rekonstruierten 15E-Schwellen sind 1250 Ticks zum Zurücknehmen der Freigabe und 1500 Ticks für das Timeoutflag. Die effektive Tickdauer ist nicht abschließend verifiziert. Daraus werden keine garantierten Millisekunden- oder Schlafzeiten abgeleitet. Wiederholung alle 100 ms ist der im Aufbau verwendete Testparameter.

## Motoranforderungen `1FD`, `1F4`, `1F7`

| Feld | `1FD` Start/Länge | `1F4` / `1F7` Start/Länge |
| --- | --- | --- |
| CRC | 0/8 | 0/8 |
| Counter | 8/4 | 8/4 |
| Format | 12/4 = 6 | 12/4 = 4 bzw. 5 |
| DriveLimitTicks | nicht vorhanden | 16/8, Faktor 10 |
| BrakeLimitTicks | nicht vorhanden | 24/8, Faktor 10 |
| MotorCommand | 16/4 | 32/4 |
| Unbekannte Restbits | 20/12 | 36/28 |

`1FD` ist exakt vier Bytes lang und hat keine Zeitparameter. `1F4`/`1F7` sind exakt acht Bytes lang. Die Zeitfelder der DBC sind bereits in internen Ticks skaliert: Bytewert `14` hex = 20 dezimal → 200 Ticks. Bei einem DBC-Encoder mit physikalischer Skalierung daher 200, bei Rohwert-Encoding 20 übergeben. Die Tickdauer in Millisekunden ist nicht belegt.

Befehl 0 startet keinen neuen elektrischen Lauf, stoppt einen aktiven Lauf aber nicht unmittelbar. 1/2 wählen entgegengesetzte Richtungen; 3–15 haben im untersuchten Startzweig keine eigene Richtungsfunktion. CCS: 1 entriegelt, 2 verriegelt, hardwarebestätigt. Klappenpfad: dieselben DBC-Namen sind eine Konvention, mechanisch unbestätigt.

| Beispiel | Frame | Einordnung |
| --- | --- | --- |
| CCS entriegeln, Counter 1 | `1FD#9B610100` | Wirebeispiel mit bestätigter Befehlsbedeutung |
| CCS verriegeln, Counter 2 | `1FD#C3620200` | Wirebeispiel mit bestätigter Befehlsbedeutung |
| Klappenrichtung 1, Counter 1 | `1F4#C841141401000000` | 200/200 Ticks, Richtung mechanisch offen |
| Alternativer Klappenpfad, Richtung 2, Counter 1 | `1F7#CB51141402000000` | Modi 6–7, 200/200 Ticks |

Unbekannte Bits sind in diesen erzeugten Beispielen null; das ist keine aus einem OEM-Mitschnitt bestätigte Füllung. Neue Counter allein lösen keine erneuten Motorstarts aus. Interne Sperren und der andere Motor können einen Start verhindern. Ein gültiges `1FD` setzt einen separaten Überwachungszähler zurück (Schwelle 4000 Ticks); das ersetzt nicht `15E`. OLD-/NEW-Fallbackpfade unterscheiden sich.

## Beleuchtung `1FA`

| DBC-Feld | Start/Länge | Bedeutung |
| --- | --- | --- |
| PWM1Raw | 0/12 | Intensität Kanal 1 |
| PWM2Raw | 12/12 | Intensität Kanal 2 |
| PWM3Raw | 24/12 | Intensität Kanal 3 |
| TripleControl_Mode1_5 | 36/2 | PWM-Gruppensteuerung in Modi 1–5 |
| TripleControl_Mode6_7 | 38/2 | PWM-Gruppensteuerung in Modi 6–7 |
| AuxControl_Mode1_5 | 40/2 | Zusatzausgang in Modi 1–5 |
| AuxControl_Mode6_7 | 42/2 | Zusatzausgang in Modi 6–7 |
| UnknownTail | 44/20 | Nicht zugeordnet |

Alle vier Steuerfelder: 0 = ausschalten, 1 = einschalten/übernehmen, 2/3 = kein Ausgabeaufruf in diesem Zweig. Das sind keine belegten Blinkmodi. Bei Triple=2/3 werden neue Intensitäten nicht allein durch Empfang auf die Ausgänge übernommen. Beide Modusgruppen stehen gleichzeitig im Frame; es gibt keinen Modus-Multiplexer in der Payload.

Die Wirewerte umfassen 0–4095, werden intern aber auf 1023 begrenzt. Eine RGB-Reihenfolge und die externe Funktion des Zusatzausgangs sind nicht bestätigt. Dieser hat kein eigenes Intensitätsfeld.

Erzeugte Beispiele; unbenutzte Modussteuerfelder stehen auf 2, unbekannte Bits auf 0:

| Modusgruppe | Wirkung | Frame |
| --- | --- | --- |
| 1–5 | Aus | `1FA#0000000080080000` |
| 1–5 | Kanal 1 = 512, übrige 0, Aux aus | `1FA#0002000090080000` |
| 1–5 | Alle Kanäle = 1023, Aux aus | `1FA#FFF33FFF93080000` |
| 6–7 | Aus | `1FA#0000000020020000` |
| 6–7 | Kanal 1 = 512, übrige 0, Aux aus | `1FA#0002000060020000` |
| 6–7 | Alle Kanäle = 1023, Aux aus | `1FA#FFF33FFF63020000` |

Keine Payload-CRC, kein Alive. Gleiche Frames können erneut verarbeitet werden. Das Telegramm stellt den internen Modus nicht um und erhält die Kommunikationsfreigabe nicht.

## Temperaturen `1F5` / `1FB`

| ID | DBC-Kanal | Start/Länge | OLD-interner Temperaturindex |
| --- | --- | --- | ---: |
| `1F5` | ContactTemperature0 | 52/10 | 2 |
| `1F5` | ContactTemperature1 | 42/10 | 5 |
| `1F5` | ContactTemperature2 | 22/10 | 3 |
| `1F5` | ContactTemperature3 | 32/10 | 4 |
| `1FB` | ContactTemperature0 | 30/10 | 1 |
| `1FB` | ContactTemperature1 | 16/10 | 0 |

`T[°C] = raw × 0,5 − 45`. Rohwerte 0–500 sind gültig (−45 bis 205 °C); 1023 ist `NotAvailable`, 501–1022 liegen außerhalb des belegten gültigen Bereichs. Vor Verwendung die Gültigkeit prüfen; DBC-Min/Max erzwingen diese Prüfung beim Dekodieren nicht. 0,5 °C ist die Auflösung der Codierung, keine bestätigte Messgenauigkeit.

Die Kanalreihenfolge ist keine L1/L2/L3/N- oder DC+/DC−-Reihenfolge. Gruppierung und Modusabhängigkeit: [FINDINGS.md](FINDINGS.md#temperaturgruppen).

## CCS-Status `3F4` und Verlauf `302`

`3F4`: nach gültiger CRC/Format 3 liegt `LockFeedback` bei Start 16/Länge 8 (Byte 2). Unteres Nibble = Sensorklassifikation, oberes Nibble = unabhängiges Motorergebnis. Die Gesamt-DBC fasst beide zusammen, damit gemischte Paare keine Endlagen-Enums erhalten:

| Byte 2 | Sensor/Ergebnis | Bedeutung am Versuchsaufbau |
| --- | --- | --- |
| `00` | 0/0 | Entriegelt |
| `11` | 1/1 | Verriegelt |
| andere | andere Paare | Nicht eindeutig |

Flags bei Start 24/2 und 26/2 bleiben roh; sie sind keine Verriegelungsbits. Befehl 2 kann erfolgreich zum Motorergebnis 1 führen: Befehls- und Ergebniswerte sind unterschiedliche Codierungen.

`302`: Byte 0 `PositionSensorDutyCycle` = raw/2 Prozent. 22 → 11 % wurde entriegelt beobachtet, 120 → 60 % verriegelt. Dies ist ein Sensor-Pulsverhältnis, kein mechanischer Fahrweg. Gültig raw 0–200; 255 = ungültig, 201–254 außerhalb des gültigen Bereichs. Andere Werte nicht anhand ihrer Nähe zu 11/60 als Endlage einstufen. Alive liegt in Byte 7 oben (Start 60/4). Die Verlaufsbytes 1–5 werden zeitversetzt aktualisiert und sind kein atomarer Snapshot.

## Klappenstatus `3E8`, Verlauf `321`

`3E8`, CRC/Format 1: Sensorcode Start 16/4, unabhängiges Motorergebnis 20/4, Zusatzcode 24/4. Nur Sensor und Zusatzcode zusammen auswerten: 2/2 = offen, 3/3 = geschlossen, alle anderen Paare = unbekannt. Die DBC benennt beide Felder einzeln; ein generischer Decoder kann deshalb auch bei einem widersprüchlichen Paar einzelne Endlagenwörter anzeigen. Die Anwendung muss die Paarprüfung ergänzen. Kein bestätigter Klappenverriegelungsstatus.

`321`: Alive Start 0/4, sechs Verlaufsbytes an Start 8, 16, 24, 32, 40 und 48. Physikalische Einheiten und Einzelbedeutungen bleiben offen. Keine eigene Payload-CRC.

## Diagnose `3E3`, Zusatzausgang `3EE`

`3E3`: Byte 0 = Payload-CRC-Fehlermaske, Byte 1 = Wiederholungsfehlermaske, Byte 2 unten = separater ADC-abgeleiteter Code. OLD-Datenfluss: Maskenbit 0 steht für `1F4`, Bit 1 für `1FD`. Diese Zuordnung nicht ohne Prüfung auf sämtliche anderen Bits/Varianten erweitern. Der separate Code ist im OLD-Image auf den internen VSUP-Messpfad zurückgeführt; er ist kein bestätigtes CP-, PP- oder Klappensignal. Keine verifizierte Spannungsumrechnung.

`3EE`: Statuscode Start 0/4, Steuercode Start 4/3; übrige Bits bleiben Padding. Keine bestätigte physikalische Ein-/Aus-Rückmeldung. Beide Nachrichten haben in den untersuchten Packern keine eigene Payload-CRC.
