---
title: "Panel SA 800 Pro"
linkTitle: "SA 800 Pro"
weight: 533
description: >-
  Display und Tasten des YardForce SA 800 Pro Panels.
---

Das SA 800 Pro-Panel hat ein kleines LC-Display und sechs Tasten: `Start`, `Enter`, `Home`, `Back`
sowie `Up` / `Down`. Es braucht die
[OpenMower-Panel-Firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md)
(die Original-Firmware des Panels wird nicht unterstützt).

{{< figure src="images/panel.jpg" caption="SA 800 Pro Panel" >}}

## Display

Statt LEDs zeigt das Panel die Zustände als Symbole, Text oder Progressbar auf dem Display:

|                              Element                               | Bedeutung                                                                                                                                                           |
| :----------------------------------------------------------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|      <img src="images/brain-solid.svg" alt="ROS" width="30">       | an = Idle, langsames Blinken = Autonomous (Mähen, Docken, Undocken), schnelles Blinken = Aufzeichnung, aus = ROS läuft nicht                                        |
| <img src="images/car-burst-solid.svg" alt="Emergency" width="40">  | schnelles Blinken = Stopptaste gedrückt, langsames Blinken = angehoben, gekippt oder Kollision, an = Not-Aus verriegelt (muss quittiert werden), aus = kein Not-Aus |
|  <img src="images/satellite-dish-solid.svg" alt="ROS" width="30">  | an = schlechter als 15 cm oder kein Fix, schnelles Blinken = schlechter als 10 cm, langsames Blinken = schlechter als 5 cm, aus = 5 cm oder besser                  |
|   <img src="images/car-battery-solid.svg" alt="ROS" width="30">    | an = Ladezustand unter 10 %                                                                                                                                         |
| <img src="images/charging-station-solid.svg" alt="ROS" width="30"> | gedockt: an = 95 % oder mehr, langsames Blinken = 45 % oder mehr, schnelles Blinken = darunter; aus = nicht gedockt                                                 |


## Tasten

| Taste       | Aktion                                                              |
| ----------- | ------------------------------------------------------------------- |
| `Start`     | kurz: Mähen starten (Idle), pausieren (Mowing), fortsetzen (Paused) |
| `Home`      | kurz: Mähen abbrechen und heimfahren (Mowing, Paused)               |
| `Enter`     | lang: Not-Aus quittieren                                            |
| `Up`/`Down` | Lautstärke hoch / runter, 5 % pro Druck                             |

{{% alert title="Warum läuft beim Drücken ein Countdown?" color="info" %}}
Um an die Cover UI zu kommen, musst du den Deckel öffnen – und der Deckel hängt am Not-Aus-Schalter,
der dabei auslöst. Drückst du nun eine Taste für eine autonome Aktion (`Start`, `Home` oder
`Enter`), läuft im Display ein Countdown („Deckel schließen“). Erst wenn er abgelaufen ist, schickt
das Panel das Quittieren des Not-Aus und die Taste selbst (z. B. `Start`) an den Mäher – so bleibt
Zeit, den Deckel wieder zu schließen, bevor er losfährt.
{{% /alert %}}
