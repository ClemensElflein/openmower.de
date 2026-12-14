---
title: "Panel SA / SC-Typ"
linkTitle: "SA / SC-Typ"
weight: 532
description: >-
  LEDs und Tasten des YardForce SA / SC / NX-Panels mit 9 bis 12 Tasten.
---

Das SA / SC / NX-Panel (SA 650 und die 9-Tasten-SA) hat die vier Mähzeit-Tasten `4H`, `6H`, `8H`,
`10H`, die Tasten `S1`, `S2`, `Home`, `▶` und `Lock` sowie elf LEDs. Die 10-Tasten-Variante hat
zusätzlich eine `Setup`-Taste (WLAN), die das Low Level noch nicht auswertet. Das Panel läuft sowohl
mit der Original-Firmware von YardForce als auch mit der
[OpenMower-Panel-Firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md).

{{< cardpane >}}
{{< card title="9 Tasten / 11 LEDs" >}}
![SA / SC-Panel, 9 Tasten / 11 LEDs](images/panel.jpg)
{{< /card >}}
{{< card title="10 Tasten / 12 LEDs" >}}
![SA / SC-Panel, 10 Tasten / 12 LEDs](images/panel_10btns.jpg)
{{< /card >}}
{{< /cardpane >}}

## LEDs

| LED                    | Bedeutung                                                                                                                                                                    |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `S1`                   | High-Level-Zustand: an = Idle, langsames Blinken = Autonomous (Mähen, Docken, Undocken), schnelles Blinken = Aufzeichnung, aus = ROS läuft nicht                             |
| `S2`                   | Unterzustand: langsames Blinken = Docken oder Aufzeichnen eines Hindernisses; schnelles Blinken = Undocken oder Aufzeichnen der Umrandung; aus = kein Unterzustand           |
| `Lifted`               | Not-Aus: schnelles Blinken = Stopptaste gedrückt, langsames Blinken = angehoben, gekippt oder Kollision, an = Not-Aus verriegelt (muss quittiert werden), aus = kein Not-Aus |
| `WLAN`                 | GPS-Qualität: an = schlechter als 15 cm oder kein Fix, schnelles Blinken = schlechter als 10 cm, langsames Blinken = schlechter als 5 cm, aus = 5 cm oder besser             |
| `Battery`              | An = Ladezustand unter 10 %                                                                                                                                                  |
| `Charge`               | Gedockt: an = 95 % oder mehr, langsames Blinken = 45 % oder mehr, schnelles Blinken = darunter; aus = nicht gedockt                                                          |
| `4H`&nbsp;…&nbsp;`10H` | GPS-Balken: dunkel im Dock, alle schnell blinkend ohne Fix (oder mit reinem 2D/3D-Fix), alle langsam blinkend bei RTK-Float, an und nach Genauigkeit gefüllt bei RTK-Fix     |

Das Panel hat keinen Akku-Balken und keine Ladezustands-LEDs, nur die `Battery`-Warnung. Die LED
`Lock` wird nicht angesteuert.

## Tasten

Das mitgelieferte Profil belegt die Tasten so:

| Taste                | Aktion                                                                                        |
| -------------------- | --------------------------------------------------------------------------------------------- |
| `▶` (Play)           | kurz: Mähen starten (Idle), pausieren (Mowing), fortsetzen (Paused); lang: Not-Aus quittieren |
| `Home`               | kurz: Mähen abbrechen und heimfahren (Mowing, Paused)                                         |
| `S1`                 | kurz: Mähen starten (Idle), pausieren (Mowing), fortsetzen (Paused)                           |
| `S2`                 | kurz: Mähen abbrechen und heimfahren (Mowing, Paused)                                         |
| `Lock`               | lang: Not-Aus quittieren                                                                      |
| `4H` / `6H`          | Lautstärke hoch / runter, 5 % pro Druck                                                       |
| `8H`, `10H`, `Setup` | ohne Aktion im mitgelieferten Profil – frei für eigene Eingaben                               |

Bei einem Stock-Panel sind `▶` und `Home` direkt auf der Carrierplatine verdrahtet (GPIO8/9,
Carrierplatine ab v1.2.0) und tauchen nicht in den Tasten-Frames der seriellen Verbindung auf; bei
einem Panel mit OpenMower-Firmware kommen sie über die serielle Leitung. Die Aktionen sind in beiden
Fällen gleich.
