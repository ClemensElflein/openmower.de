---
title: "Sabo Display"
linkTitle: "Sabo"
weight: 534
description: >-
  LEDs and buttons of the Sabo MOWiT 500F / John Deere Tango E5 display.
---

The Sabo mowers come with a display: a small LCD with four LEDs next to it. The keys around the
display are context driven, the LEDs always show the same states.

{{< cardpane >}}
{{< card title="Series I" >}}
![Sabo display, Series I](images/panel_s1.jpg)
{{< /card >}}
{{< card title="Series II" >}}
![Sabo display, Series II](images/panel_s2.jpg)
{{< /card >}}
{{< /cardpane >}}

LCD Demo:

<video controls preload="none" poster="images/lcd_demo_poster.jpg" style="width: 100%; max-width: 720px; border-radius: 4px;">
  <source src="https://www.shbe.net/openmower/sabo/Sabo_LCD_20251212.mp4" type="video/mp4">
  Your browser cannot play the video - <a href="https://www.shbe.net/openmower/sabo/Sabo_LCD_20251212.mp4">download it here</a>.
</video>

## LEDs

| LED            | Meaning                                                                                                                                                                                                                                                                                                                                                  |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Auto           | ![green, steady](images/led-gn-on.gif) autonomous mode, ![green, slow blink](images/led-gn-blink-slow.gif) "hanging around" because of a pause or an error                                                                                                                                                                                               |
| Driving/Mowing | ![green, steady](images/led-gn-on.gif) mowing or navigating, ![green, slow blink](images/led-gn-blink-slow.gif) paused                                                                                                                                                                                                                                   |
| House/Home     | ![green, steady](images/led-gn-on.gif) navigating to the dock / home                                                                                                                                                                                                                                                                                     |
| Start/Play     | ![red, fast blink](images/led-rd-blink-fast.gif) emergency, ![red, slow blink](images/led-rd-blink-slow.gif) waiting for ROS<br>![green, steady](images/led-gn-on.gif) docked and charged, ![green, slow blink](images/led-gn-blink-slow.gif) docked and charging, ![green, fast blink](images/led-gn-blink-fast.gif) docked, but no or a faulty battery |

## Keys around the display

| Key        | Main screen                            | Menu                  | Settings                  |
| ---------- | -------------------------------------- | --------------------- | ------------------------- |
| Up / Down  | volume − / + (5 % steps, hold repeats) | previous / next item  | previous / next setting   |
| Left/Right | –                                      | –                     | decrease / increase value |
| OK         | –                                      | open the entry        | –                         |
| Menu       | open / close the menu                  | open / close the menu | open / close the menu     |
| Back       | close the menu                         | close the menu        | save & close              |

## Buttons

The other keys are only present on one of the two series.

While idle:

| Button         | Series-I | Series-II | Short press  | Long press (≥ 0.5 s) |
| -------------- | :------: | :-------: | ------------ | -------------------- |
| Driving/Mowing |    –     |     ✓     | start mowing |                      |
| Start/Play     |    ✓     |     ✓     | start mowing | clear emergency      |

In any autonomous mode (mowing, docking, …):

| Button         | Series-I | Series-II | Short press             | Long press (≥ 0.5 s) |
| -------------- | :------: | :-------: | ----------------------- | -------------------- |
| Driving/Mowing |    –     |     ✓     | skip path               | skip area            |
| House/Home     |    –     |     ✓     | go back home / dock     |                      |
| Select (left)  |    ✓     |     –     | skip path               | skip area            |
| Start/Play     |    ✓     |     ✓     | pause / continue mowing | clear emergency      |
