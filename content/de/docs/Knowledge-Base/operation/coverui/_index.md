---
title: "Cover UI"
linkTitle: "Cover UI"
weight: 530
description: >-
  Was die LEDs und Tasten der Cover UI am Mäher bedeuten: die Panels des YardForce Classic 500,
  SA 650 und SA 800 Pro sowie das Sabo-Display.
---

Die **Cover UI** ist das Eingabe-Panel des Mähers. Die YardForce-Panels zeigen ihren Zustand
mit einer Reihe von LEDs, der SA 800 Pro und der Sabo haben ein kleines LCD. Angesteuert wird es
vom Low Level, deshalb sieht ein Zustand immer gleich aus – egal, ob das Panel die
Original-Firmware von YardForce oder die
[OpenMower-Panel-Firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md)
fährt.

## Welches Panel habe ich?

| Mäher                                | Panel                              | Referenz                                           |
| ------------------------------------ | ---------------------------------- | -------------------------------------------------- |
| YardForce Classic 500 / 500B         | Kalender-Panel, Tasten `Mon`–`Sun` | [Classic 500 / 500B]({{< relref "classic-500" >}}) |
| YardForce SA/SC-Typ                  | Tasten `4H` / `6H` / `8H` / `10H`  | [SA / SC-Typ]({{< relref "sa" >}})                 |
| YardForce SA 800 Pro                 | Tasten rund um das LCD             | [SA 800 Pro]({{< relref "sa800pro" >}})            |
| Sabo MOWiT 500F, John Deere Tango E5 | Tasten und LEDs rund um das LCD    | [Sabo]({{< relref "sabo" >}})                      |

## Panel-Firmware

Ein Stock-Panel von YardForce trägt entweder die OpenMower-Panel-Firmware aus dem
[CoverUI-Repository](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md)
oder die Original-Firmware von YardForce. Das Low Level erkennt die Panel-Familie selbst, es muss
also nichts konfiguriert werden: ab der OpenMower-Firmware 1.6 werden auch Stock-Panels
unterstützt. Der SA 800 Pro braucht die OpenMower-Panel-Firmware.

{{% alert title="Lautstärke" color="info" %}}
Die Lautstärketasten des Panels stellen die Gesamtlautstärke in 5-%-Schritten: `Mon` / `Tue` beim
Classic 500, `4H` / `6H` beim SA-Typ und Up / Down beim SA 800 Pro und beim Sabo. Den Wert, den das
Low Level speichert, übersteht einen Neustart – siehe [Sound]({{< relref "/docs/Knowledge-Base/configuration/sound" >}}).
{{% /alert %}}

## Schalter und Not-Aus-Eingänge

Die Tasten des Panels sind normale Eingänge und werden in der `inputs.yaml` konfiguriert; die
mitgelieferten Profile im [ROS-Repository](https://github.com/ClemensElflein/open_mower_ros/tree/main/src/open_mower/params/hardware_specific)
bilden die Tasten jedes Panels bereits ab. Bei einem Stock-Panel sind die Tasten `Play` und `Home`
direkt auf der Carrierplatine verdrahtet (GPIO8/9, Carrierplatine ab v1.2.0) und tauchen nie in den
Tastatur-Frames der seriellen Verbindung auf; bei einem Panel mit OpenMower-Firmware kommen sie
über die serielle Leitung. Beides landet in denselben Aktionen. Wie du Eingaben ergänzt oder
änderst, steht unter [GPIO-Eingänge konfigurieren]({{< relref "/docs/Knowledge-Base/configuration/configure-gpio-inputs" >}}).
