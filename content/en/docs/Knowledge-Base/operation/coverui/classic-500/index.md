---
title: "Classic 500 / 500B Panel"
linkTitle: "Classic 500 / 500B"
weight: 531
description: >-
  LEDs and buttons of the YardForce Classic 500 and 500B calendar panel (C500A).
---

The Classic 500 (and 500B) panel has 14 keys — `Clock`, `Home`, `▶`, `S1`, `S2`, `Lock`, `OK`
and the seven weekday keys — and 18 LEDs. It works with the stock YardForce firmware as well
as with the
[OpenMower panel firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md);
the low level detects which one is talking.

{{< figure src="images/panel.jpg" caption="Classic 500 panel" >}}

## LEDs

| LED                     | Meaning                                                                                                                                                                    |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `S1`                    | High-level state: steady = idle, slow blink = autonomous (mowing, docking, undocking), fast blink = recording, off = ROS is not running                                    |
| `S2`                    | Sub state: slow blink = docking, or recording an obstacle; fast blink = undocking, or recording the outline; off = no sub state                                            |
| `Lifted`                | Emergency: fast blink = stop button pressed, slow blink = lifted, tilted or collision, steady = emergency latched (needs a reset), off = no emergency                      |
| `Wire`                  | GPS quality: steady = worse than 15 cm or no fix, fast blink = worse than 10 cm, slow blink = worse than 5 cm, off = 5 cm or better                                        |
| `Battery`               | Steady = state of charge below 10 %                                                                                                                                        |
| `Charge`                | Docked: steady = 95 % or more, slow blink = 45 % or more, fast blink = below that; off = not docked                                                                        |
| `2hr`&nbsp;…&nbsp;`8hr` | GPS bar: dark while docked, all blinking fast without a fix (or a plain 2D/3D fix), all blinking slow with an RTK float, steady and filled by the accuracy with an RTK fix |
| `Mon`&nbsp;…&nbsp;`Sun` | Battery bar: one LED per step of the state of charge; dark while the state of charge is unknown                                                                           |


## Buttons

The shipped profile maps the keys like this:

| Key                          | Action                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------ |
| `▶` (Play)                   | short: start mowing (idle), pause (mowing), continue (paused); long: reset emergency |
| `Home`                       | short: abort mowing and go home (mowing, paused)                                     |
| `S1`                         | short: start mowing (idle), pause (mowing), continue (paused)                        |
| `S2`                         | short: abort mowing and go home (mowing, paused)                                     |
| `Lock`                       | long: reset emergency                                                                |
| `Mon` / `Tue`                | volume up / down, 5 % per press                                                      |
| `Clock`, `OK`, `Wed` … `Sun` | no action in the shipped profile — free for your own inputs                          |

On a stock panel `▶` and `Home` are wired straight to the carrier board (GPIO8/9, carrier board
v1.2.0 and later) and do not appear in the serial key frames; on an OpenMower firmware panel they
come over the serial line. The actions are the same either way.
