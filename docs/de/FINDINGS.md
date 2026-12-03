# Erkenntnisse, Messbelege und offene Fragen

[English](../FINDINGS.md) | **Deutsch**

[Zur Übersicht](../../README.de.md)

## Herkunft und Aussagekraft

Die Veröffentlichung fasst die Ergebnisse des lokalen Projekts `i4LadedoseCanTeensy32` zusammen. Als Quellen dienen dessen DBCs, Analyseberichte und dokumentierte Nutzerbeobachtungen.


## CCS-Verriegelung

Die Nutzerbeobachtung ordnet `1FD`, Befehl 1 dem Entriegeln und Befehl 2 dem Verriegeln zu. Die folgenden Rückmeldungen wurden mit den beobachteten Stellungen korreliert:

| Zustand | Aufgezeichnete `3F4`-Payload | Sensor / Motorergebnis |
| --- | --- | --- |
| Verriegelt | `50 39 11 F4` | 1 / 1 |
| Verriegelt | `DA 3E 11 F4` | 1 / 1 |
| Verriegelt | `D5 34 11 F4` | 1 / 1 |
| Entriegelt | `AE 3D 00 F4` | 0 / 0 |
| Entriegelt | `A7 33 00 F4` | 0 / 0 |
| Entriegelt | `27 38 00 F4` | 0 / 0 |

Die Payload-CRCs passen. Der untere Nibblewert entsteht aus einer Sensorklassifikation, der obere aus dem unabhängigen Motorablauf. Andere Paare sind nicht als Endlagen bestätigt. Zwei zusätzliche Rohflags bleiben im betreffenden Verlauf gleich, obwohl die Verriegelung wechselt.

`302#780000780000FFCF` wurde verriegelt, `302#160000160000FFCF` danach entriegelt beobachtet. Byte 0 entspricht 60 % bzw. 11 % Sensor-Tastgrad. Der Firmwarepfad berechnet ein Pulszeitverhältnis; es ist kein Prozentwert des mechanischen Wegs.

## Klappenstellung

Ein erster Versuch bewegte ausschließlich die Klappe und zeigte gemeinsame Wechsel der `3E8`-Sensor-/Zusatzcodes zwischen 2/2 und 3/3. Der unabhängige Motorcode blieb 0. Der zweite Versuch bestätigte ausdrücklich die Folge offen → geschlossen → offen:

| Im ursprünglichen Log angezeigte Zeit | `3E8`-Payload | Beobachtung |
| --- | --- | --- |
| 22:12:04.068 | `F7 15 02 F2 FF FF FF FF` | Offen |
| 22:12:25.124 | `3D 18 03 F3 FF FF FF FF` | Geschlossen |
| 22:12:29.080 | `C3 10 02 F2 FF FF FF FF` | Wieder offen |

Zeitangaben sind unveränderte Logangaben vom 13.10.2026, ohne zusätzliche Zeitzonenzuordnung. Die kompakte Anzeige sammelte pro ID nur den letzten Wert eines Zeitfensters: Diese Zeitpunkte sind keine präzisen mechanischen Bewegungszeiten. Im zweiten Log waren 33 der 37 Klappenstatus-Samples 2/2, vier 3/3. `3F4` blieb bei 0/0 und `302` bei 11 %.

Diese Beobachtung bestätigt die Klappenstellung, weder Klappenverriegelung noch Motor-B-Befehlsrichtung. Die Namen 1=`Unlock` und 2=`Lock` im Klappenmotorpfad sind die im Quellprojekt gewählte Konvention.

## Temperaturgruppen

Die Wireformel `raw/2 − 45` ist für alle vier analysierten Images belegt. Der dokumentierte BMW-Funktionskontext nennt Temperaturüberwachung der Steckkontakte als ILD-Aufgabe. ADC-Kennlinie und Kalibrierpfade stützen diese Interpretation. Eine unabhängige Referenztemperaturmessung liegt nicht vor.

| Aufgezeichneter Frame | Rohwerte in DBC-Kanalreihenfolge | Temperatur |
| --- | --- | --- |
| `1F5#B070FF24934C32C9` | 147, 147, 147, 147 | Je 28,5 °C |
| `1FB#CA9E883C22` | 136, 136 | Je 23,0 °C |

Die OLD-Moduslogik bietet folgende interne Temperaturindices an:

| Modus | Indices | Daraus abgeleitete, nicht offiziell benannte Gruppe |
| ---: | --- | --- |
| 1 | 2, 5 | Einphasig AC |
| 2 | 2, 3, 4, 5 | Dreiphasig AC |
| 3 | 2, 3, 4, 5 | Weitere dreiphasige AC-Variante |
| 4 | 0, 1, 2, 5 | DC und einphasig AC |
| 5 | 0, 1, 2, 3, 4, 5 | DC und dreiphasig AC |
| 6 | 0, 1 | DC-Variante |
| 7 | 0, 1 | Weitere DC-Variante |

Die Indexmengen sind Softwarebefunde. Die AC-/DC-Namen sind eine stark gestützte Schlussfolgerung, kein gesicherter BMW-Modusname oder Steckerplan. OLD sendet `1FB` im Scheduler nur in Modi 4/5. Für die Zweiergruppe in Modi 6/7 gibt es einen alternativen Packer `1F8`; diese Nachricht ist **nicht** Bestandteil der veröffentlichten, validierten DBCs. Daraus folgt keine vollständige Abdeckung aller Modi.

| DBC-Kanal | OLD-Index | OLD-ADC-Eingang |
| --- | ---: | --- |
| `1F5` ContactTemperature0 | 2 | AN7 |
| `1F5` ContactTemperature1 | 5 | AN4 |
| `1F5` ContactTemperature2 | 3 | AN6 |
| `1F5` ContactTemperature3 | 4 | AN5 |
| `1FB` ContactTemperature0 | 1 | AN3 |
| `1FB` ContactTemperature1 | 0 | AN2 |

Die ADC-Eingänge gelten für die untersuchte Platine. Keine dieser Tabellen ordnet L1/L2/L3/N oder DC+/DC− eindeutig zu.



Der im Quellprojekt dokumentierte Funktionskontext beschreibt Pilot und Proxy als zur CCU durchgeschleift. Keiner der rekonstruierten Rohcodes wird deshalb als bestätigtes CP-/PP-Signal benannt. Diese Erkenntnisse ersetzen keine vollständige Ladesteuerung.
