# Integration in ein eigenes Steuergerät

[English](../INTEGRATION.md) | **Deutsch**

[Zur Übersicht](../../README.de.md) · [CAN-Protokoll](CAN_PROTOCOL.md)

## Hardware und Geltungsbereich

Die Versuche liefen mit einer BMW-i4/G26-Ladedose.

Für die eigene Integration werden ein Classical-CAN-Controller, ein geeigneter CAN-Transceiver, gemeinsame Signalmasse und eine zum Aufbau passende Busterminierung benötigt. CAN-H und CAN-L gehören an den Transceiver. Versorgung und Steckerbelegung der konkreten Dose müssen bekannt sein: Die Projektunterlagen liefern keinen vollständig verifizierten äußeren Pinplan, keine abgesicherte Versorgungsspezifikation und keine Aussage über vorhandene interne Abschlusswiderstände. MCU-Portnamen aus der Analyse sind keine Stecker-Pinnummern.

| Einstellung | Wert im Versuchsaufbau |
| --- | --- |
| CAN-Typ | Classical CAN, Datenframes |
| Bitrate | 500.000 bit/s |
| Identifier | 11 Bit, nicht Extended |
| Datenlänge | Exakt nach Nachricht; insbesondere `1FD`/`3F4` = 4, `1FB` = 5 Bytes |
| Bitnummerierung | LSB0, Intel / little endian |
| Transport | Direkte CAN-Payloads, kein ISO-TP |

Die Konfiguration der Hardware bleibt plattformabhängig. Für das CAN-Anwendungsprotokoll ist kein Teensy erforderlich.

## Kommunikationsstart

1. Empfang und Busdiagnose des eigenen CAN-Interfaces aktivieren. Ein ausschließlich passiver Listen-only-Teilnehmer bestätigt auf einem Zweiknotenbus keine Frames mit ACK.
2. Kommunikationsfreigabe `15E#0400000000000000` wiederholen. Im Versuchsaufbau funktionierten 100 ms. Eine einmalige Freigabe läuft aus; `1FA`, `1FD` oder Serviceanfragen ersetzen diese Freigabe nicht.
3. Auf zyklische Rückmeldungen und mögliche Ankündigungen `161`/`164` achten. Nicht jede Nachricht ist in jedem Modus vorhanden. Eine fehlende `164` ist für sich kein Kommunikationsfehler.
4. Version mit `700#FF00000000000000` einzeln abfragen. Eine passende Antwort kommt auf `702` oder `703`, mit Befehlsbyte `00`.
5. Konfiguration A und B mit `700#FF02000000000000` und `700#FF01000000000000` getrennt lesen und die Rohbytes aufbewahren. Das untere Nibble des ersten A-Datenbytes beschreibt den gespeicherten Modus. Readback allein beweist nach einer Konfigurationsänderung nicht, dass dieser Modus bereits aktiv ist.
6. Gewünschte Funktion mit passender Nachricht ansteuern und deren Rückmeldung unabhängig auswerten.

`ID#HEXBYTES` ist eine kompakte Frame-Notation, kein Programm für eine bestimmte Plattform. Beispiel: `1FD#9B610100` hat vier Datenbytes `9B 61 01 00`. Nicht mit vier zusätzlichen Nullbytes auffüllen.

Die allgemeine Sendefreigabe ist kein Ladestrom- oder HV-Freigabesignal. Ein physikalisches Aufwachen durch CAN-Aktivität und die anschließende Auswertung von `15E` sind unterschiedliche Stufen. Eine universelle Wake-up-Sequenz für alle Hardwarevarianten ist nicht belegt; ein erstes Telegramm kann beim Aufwachen noch nicht von der Anwendung verarbeitet werden.

## Aufgaben der eigenen Anwendung

Die folgende Aufteilung ist eine Integrationsempfehlung, keine rekonstruierte BMW-Gesamtzustandsmaschine:

| Aufgabe | Umsetzung |
| --- | --- |
| Kommunikation erhalten | Eigenen periodischen Sender für `15E` führen; 100 ms zunächst als Testparameter behandeln |
| Motoranforderung erzeugen | Pro benutzter Motor-ID eigenen 4-Bit-Counter führen, Format setzen, Payload-CRC neu bilden |
| Empfang prüfen | ID, Standard-Datenframe, DLC, vorhandene CRC und Formatkennung prüfen |
| Aktualität überwachen | Empfangszeit je ID speichern; eigene anwendungsbezogene Frist definieren |
| Zustände bestimmen | Gültige, aktuelle Sensor-/Ergebnispaare verwenden; uneindeutige Paare als unbekannt behandeln |
| Service abwickeln | Jeweils nur eine offene Anfrage; Antwort-ID, Modulkennung und Befehlsbyte zuordnen |
| Busfehler behandeln | Fehlerzähler/Bus-off auswerten, ausstehende TX-Frames begrenzen und keine alten Befehle unkontrolliert nachsenden |

Ein Timeoutwert für das eigene Empfangsmonitoring ist hier bewusst nicht als OEM-Vorgabe angegeben: Vollständige periodische OEM-Sendeintervalle und erlaubte Ausfallzeiten sind nicht vermessen. Ein zuvor empfangenes `Locked` darf nach Kommunikationsverlust nicht unbegrenzt als aktuelle Messung weitergelten. Wiederholte bzw. springende Alive-Werte sollten protokolliert werden; eine lückenlose Empfangsfolge wurde in der bisherigen Anzeige nicht geprüft.

## CCS-Steckerverriegelung

Für Modi 1–5 ist `1FD` der bestätigte CCS-Motorpfad. Befehl 1 entriegelt, Befehl 2 verriegelt. Beispiel mit Counter 1:

| Anforderung | Frame |
| --- | --- |
| Entriegeln | `1FD#9B610100` |
| Verriegeln | `1FD#4F610200` |

Dies sind alternative Einzelbeispiele mit demselben Counter. Bei aufeinanderfolgenden Sendungen den Counter weiterzählen und die CRC neu berechnen. Eine geeignete nächste Verriegelungsanforderung mit Counter 2 ist `1FD#C3620200`. Im Projekt wurden ausgewählte Motoranforderungen zusätzlich alle 100 ms wiederholt.

Die erreichte Stellung kommt aus `3F4`: Erst nach gültiger DLC, CRC und Kennung bedeutet Byte 2 `11` verriegelt bzw. `00` entriegelt. Bei anderen Werten bleibt der Zustand unbekannt. `302` ergänzt einen Sensor-Tastgrad, ersetzt diese kombinierte Rückmeldung aber nicht.

Ein anderer Counter startet denselben Motorbefehl nicht erneut. Der interne Motorpfad reagiert im Leerlauf auf einen verarbeiteten Befehlswechsel und weitere Sperr-/Motorbedingungen. Zwei dicht aufeinanderfolgende Befehle `0`, `1` garantieren keinen erneuten Start. Befehl `0`, das Beenden zyklischer Sendungen und Kommunikationssperre sind jeweils **kein bestätigter sofortiger Motorstopp**.

## Klappe und Beleuchtung

Der Klappenmotorpfad benutzt `1F4` in Modi 1–5 bzw. `1F7` in Modi 6–7. Die DBC-Namen `Unlock` für 1 und `Lock` für 2 wurden im Quellprojekt konventionell vergeben; die mechanische Richtung wurde nicht separat bestätigt. Die beiden IDs adressieren denselben Pfad in verschiedenen Modusgruppen und sollten nicht als zwei unabhängige Motoren behandelt werden.

Die gemessene Klappenstellung kommt aus `3E8`: Sensor-/Zusatzcode `2/2` bedeutet offen, `3/3` geschlossen. Das unabhängige Motorergebnis ist nicht Teil dieses Paars. Eine geschlossene Klappe beweist keine verriegelte Klappe.

Für Licht auf `1FA` müssen die zur Modusgruppe passenden Steuerfelder gewählt werden. Ein 12-Bit-Helligkeitswert allein aktiviert die Ausgabe nicht: `TripleControl = 1` übernimmt die drei Werte. Praktische Werte liegen bei 0–1023; höhere Wirewerte werden intern begrenzt. Kanalnummer und RGB-Farbe sind noch nicht zugeordnet. [Feldbelegung und Beispiele](CAN_PROTOCOL.md#beleuchtung-1fa).

## Beenden und Diagnose

Zum Beenden zuerst die periodischen Anforderungssender abschalten und bereits wartende Frames berücksichtigen. Für die Kommunikationssperre `15E#0800000000000000` senden. Daraus folgen weder garantierte sofortige Busstille noch eine bestätigte sichere Motorendlage: Ankündigungen können einen gesonderten Sendepfad benutzen, Motoren haben eigene Zustandsmaschinen.

Bei ausbleibenden Antworten getrennt prüfen:

- Treiberannahme eines TX-Frames: nur lokal eingereiht.
- CAN-ACK / tatsächlicher TX-Abschluss: ein aktiver Busteilnehmer bestätigt den korrekten CAN-Empfang; auf einem Mehrknotenbus nicht eindeutig die Dose.
- ILD-Anwendungsantwort: Freigabe, Modus und Anfrage wurden im passenden Anwendungspfad verarbeitet.
- Mechanische Rückmeldung: Sensorzustand unabhängig vom Wunschbefehl.

`3E3` meldet Prüfprobleme empfangener Anwendungstelegramme; seine Masken sind keine CAN-ACK-Fehlerzähler. Falsche Bitrate, Versorgung, Transceiverzustand, Terminierung, fehlende Freigabe und falsche Modusgruppe sind getrennte mögliche Ursachen. Ein Scope-Signal allein belegt keine erfolgreich angenommene Anfrage.
