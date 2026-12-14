---
title: "Panel Classic 500 / 500B"
linkTitle: "Classic 500 / 500B"
weight: 531
description: >-
  LEDs und Tasten des YardForce Classic 500 und 500B Kalender-Panels (C500A).
---

Das Panel des Classic 500 (und 500B) hat 14 Tasten – `Clock`, `Home`, `▶`, `S1`, `S2`, `Lock`,
`OK` und die sieben Wochentagstasten, sowie 18 LEDs. Es läuft sowohl mit der Original-Firmware
von YardForce als auch mit der
[OpenMower-Panel-Firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md);
das Low Level erkennt selbst, welche spricht.

{{< figure src="images/panel.jpg" caption="Classic 500 Panel" >}}

## LEDs

| LED                     | Bedeutung                                                                                                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `S1`                    | High-Level-Zustand: an = Idle, langsames Blinken = Autonomous (Mähen, Docken, Undocken), schnelles Blinken = Aufzeichnung, aus = ROS läuft nicht                             |
| `S2`                    | Unterzustand: langsames Blinken = Docken oder Aufzeichnen eines Hindernisses; schnelles Blinken = Undocken oder Aufzeichnen der Umrandung; aus = kein Unterzustand           |
| `Lifted`                | Not-Aus: schnelles Blinken = Stopptaste gedrückt, langsames Blinken = angehoben, gekippt oder Kollision, an = Not-Aus verriegelt (muss quittiert werden), aus = kein Not-Aus |
| `Wire`                  | GPS-Qualität: an = schlechter als 15 cm oder kein Fix, schnelles Blinken = schlechter als 10 cm, langsames Blinken = schlechter als 5 cm, aus = 5 cm oder besser             |
| `Battery`               | An = Ladezustand unter 10 %                                                                                                                                                  |
| `Charge`                | Gedockt: an = 95 % oder mehr, langsames Blinken = 45 % oder mehr, schnelles Blinken = darunter; aus = nicht gedockt                                                          |
| `2hr`&nbsp;…&nbsp;`8hr` | GPS-Balken: dunkel im Dock, alle schnell blinkend ohne Fix (oder mit reinem 2D/3D-Fix), alle langsam blinkend bei RTK-Float, an und nach Genauigkeit gefüllt bei RTK-Fix     |
| `Mon`&nbsp;…&nbsp;`Sun` | Akku-Balken: eine LED pro Stufe des Ladezustands; dunkel, solange der Ladezustand unbekannt ist                                                                            |


## Tasten

Das mitgelieferte Profil belegt die Tasten so:

| Taste                        | Aktion                                                                                        |
| ---------------------------- | --------------------------------------------------------------------------------------------- |
| `▶` (Play)                   | kurz: Mähen starten (Idle), pausieren (Mowing), fortsetzen (Paused); lang: Not-Aus quittieren |
| `Home`                       | kurz: Mähen abbrechen und heimfahren (Mowing, Paused)                                         |
| `S1`                         | kurz: Mähen starten (Idle), pausieren (Mowing), fortsetzen (Paused)                           |
| `S2`                         | kurz: Mähen abbrechen und heimfahren (Mowing, Paused)                                         |
| `Lock`                       | lang: Not-Aus quittieren                                                                      |
| `Mon` / `Tue`                | Lautstärke hoch / runter, 5 % pro Druck                                                       |
| `Clock`, `OK`, `Wed` … `Sun` | ohne Aktion im mitgelieferten Profil – frei für eigene Eingaben                               |

Bei einem Stock-Panel sind `▶` und `Home` direkt auf der Carrierplatine verdrahtet (GPIO8/9,
Carrierplatine ab v1.2.0) und tauchen nicht in den Tasten-Frames der seriellen Verbindung auf; bei
einem Panel mit OpenMower-Firmware kommen sie über die serielle Leitung. Die Aktionen sind in beiden
Fällen gleich.
