---
title: "Sabo-Display"
linkTitle: "Sabo"
weight: 534
description: >-
  LEDs und Tasten des Displays von Sabo MOWiT 500F / John Deere Tango E5.
---

Die Sabo-Mäher haben ein Display: ein kleines LCD mit vier LEDs daneben. Die Tasten rund um das
Display sind kontextabhängig, die LEDs zeigen immer dieselben Zustände.

{{< cardpane >}}
{{< card title="Serie I" >}}
![Sabo-Display, Serie I](images/panel_s1.jpg)
{{< /card >}}
{{< card title="Serie II" >}}
![Sabo-Display, Serie II](images/panel_s2.jpg)
{{< /card >}}
{{< /cardpane >}}

LCD Demo:

<video controls preload="none" poster="images/lcd_demo_poster.jpg" style="width: 100%; max-width: 720px; border-radius: 4px;">
  <source src="https://www.shbe.net/openmower/sabo/Sabo_LCD_20251212.mp4" type="video/mp4">
  Dein Browser kann das Video nicht abspielen – <a href="https://www.shbe.net/openmower/sabo/Sabo_LCD_20251212.mp4">hier herunterladen</a>.
</video>

## LEDs

| LED            | Bedeutung                                                                                                                                                                                                                                                                                                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Auto           | ![grün, an](images/led-gn-on.gif) Autonomous, ![grün, langsam blinkend](images/led-gn-blink-slow.gif) „hängt herum“ wegen einer Pause oder eines Fehlers                                                                                                                                                                                                                       |
| Driving/Mowing | ![grün, an](images/led-gn-on.gif) Mähen oder Navigieren, ![grün, langsam blinkend](images/led-gn-blink-slow.gif) pausiert                                                                                                                                                                                                                                                      |
| House/Home     | ![grün, an](images/led-gn-on.gif) fährt zum Dock / nach Hause                                                                                                                                                                                                                                                                                                                  |
| Start/Play     | ![rot, schnell blinkend](images/led-rd-blink-fast.gif) Not-Aus, ![rot, langsam blinkend](images/led-rd-blink-slow.gif) wartet auf ROS<br>![grün, an](images/led-gn-on.gif) gedockt und fertig geladen, ![grün, langsam blinkend](images/led-gn-blink-slow.gif) gedockt und lädt, ![grün, schnell blinkend](images/led-gn-blink-fast.gif) gedockt, aber kein oder defekter Akku |

## Tasten rund um das Display

| Taste      | Hauptschirm                                        | Menü                          | Einstellungen                   |
| ---------- | -------------------------------------------------- | ----------------------------- | ------------------------------- |
| Up / Down  | Lautstärke − / + (5-%-Schritte, Halten wiederholt) | vorheriger / nächster Eintrag | vorherige / nächste Einstellung |
| Left/Right | –                                                  | –                             | Wert verringern / erhöhen       |
| OK         | –                                                  | Eintrag öffnen                | –                               |
| Menu       | Menü öffnen / schließen                            | Menü öffnen / schließen       | Menü öffnen / schließen         |
| Back       | Menü schließen                                     | Menü schließen                | Speichern & schließen           |

## Tasten

Die übrigen Tasten gibt es jeweils nur auf einer der beiden Serien.

Im Idle:

| Taste          | Serie I | Serie II | Kurzer Druck  | Langer Druck (≥ 0,5 s) |
| -------------- | :-----: | :------: | ------------- | ---------------------- |
| Driving/Mowing |    –    |    ✓     | Mähen starten |                        |
| Start/Play     |    ✓    |    ✓     | Mähen starten | Not-Aus quittieren     |

In jedem Autonomous-Modus (Mähen, Docken, …):

| Taste          | Serie I | Serie II | Kurzer Druck                 | Langer Druck (≥ 0,5 s) |
| -------------- | :-----: | :------: | ---------------------------- | ---------------------- |
| Driving/Mowing |    –    |    ✓     | Pfad überspringen            | Fläche überspringen    |
| House/Home     |    –    |    ✓     | Heim / ins Dock fahren       |                        |
| Select (links) |    ✓    |    –     | Pfad überspringen            | Fläche überspringen    |
| Start/Play     |    ✓    |    ✓     | Mähen pausieren / fortsetzen | Not-Aus quittieren     |
