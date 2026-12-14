---
title: "SA / SC Type Panel"
linkTitle: "SA / SC Type"
weight: 532
description: >-
  LEDs and buttons of the YardForce SA / SC type panel.
---

The SA / SC type panel as 9-key variant has the four time keys `4H`, `6H`,
`8H`, `10H`, the keys `S1`, `S2`, `Home`, `▶` and `Lock`, as well as eleven LEDs. The 10-key variant
additionally has a `Setup` (WLAN) key, which the low level does not evaluate yet. The panel works
with [OpenMower panel firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md)
but is **not** tested yet with the stock YardForce firmware!

{{< cardpane >}}
{{< card title="9 keys / 11 LEDs" >}}
![SA / SC type panel, 9 keys / 11 LEDs](images/panel.jpg)
{{< /card >}}
{{< card title="10 keys / 12 LEDs" >}}
![SA / SC type panel, 10 keys / 12 LEDs](images/panel_10btns.jpg)
{{< /card >}}
{{< /cardpane >}}

## LEDs

| LED              | Meaning                                                                                                                                                                    |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `S1`             | High-level state: steady = idle, slow blink = autonomous (mowing, docking, undocking), fast blink = recording, off = ROS is not running                                    |
| `S2`             | Sub state: slow blink = docking, or recording an obstacle; fast blink = undocking, or recording the outline; off = no sub state                                            |
| `Lifted`         | Emergency: fast blink = stop button pressed, slow blink = lifted, tilted or collision, steady = emergency latched (needs a reset), off = no emergency                      |
| `WLAN`           | GPS quality: steady = worse than 15 cm or no fix, fast blink = worse than 10 cm, slow blink = worse than 5 cm, off = 5 cm or better                                        |
| `Battery`        | Steady = state of charge below 10 %                                                                                                                                        |
| `Charge`         | Docked: steady = 95 % or more, slow blink = 45 % or more, fast blink = below that; off = not docked                                                                        |
| `4H`&nbsp;…`10H` | GPS bar: dark while docked, all blinking fast without a fix (or a plain 2D/3D fix), all blinking slow with an RTK float, steady and filled by the accuracy with an RTK fix |


## Buttons

The shipped profile maps the keys like this:

| Key                  | Action                                                                               |
| -------------------- | ------------------------------------------------------------------------------------ |
| `▶` (Play)           | short: start mowing (idle), pause (mowing), continue (paused); long: reset emergency |
| `Home`               | short: abort mowing and go home (mowing, paused)                                     |
| `S1`                 | short: start mowing (idle), pause (mowing), continue (paused)                        |
| `S2`                 | short: abort mowing and go home (mowing, paused)                                     |
| `Lock`               | long: reset emergency                                                                |
| `4H` / `6H`          | volume up / down, 5 % per press                                                      |
| `8H`, `10H`, `Setup` | no action in the shipped profile — free for your own inputs                          |

On a stock panel `▶` and `Home` are wired straight to the carrier board (GPIO8/9, carrier board
v1.2.0 and later) and do not appear in the serial key frames; on an OpenMower firmware panel they
come over the serial line. The actions are the same either way.
