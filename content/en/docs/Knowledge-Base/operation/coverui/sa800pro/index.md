---
title: "SA 800 Pro Panel"
linkTitle: "SA 800 Pro"
weight: 533
description: >-
  Display and buttons of the YardForce SA 800 Pro panel.
---

The SA 800 Pro panel has a small LC display and six keys: `Start`, `Enter`, `Home`, `Back` and
`Up` / `Down`. It needs the
[OpenMower panel firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md)
(the stock panel firmware is not supported).

{{< figure src="images/panel.jpg" caption="SA 800 Pro panel" >}}

## Display

Instead of LEDs, the panel shows the states as symbols, text or a progress bar on its display:

|                              Element                               | Meaning                                                                                                                                                                   |
| :----------------------------------------------------------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|      <img src="images/brain-solid.svg" alt="ROS" width="30">       | steady = idle, slow blink = autonomous (mowing, docking, undocking), fast blink = recording, off = ROS is not running                                                      |
| <img src="images/car-burst-solid.svg" alt="Emergency" width="40">  | fast blink = stop button pressed, slow blink = lifted, tilted or collision, steady = emergency latched (needs a reset), off = no emergency                                |
|  <img src="images/satellite-dish-solid.svg" alt="GPS" width="30">  | steady = worse than 15 cm or no fix, fast blink = worse than 10 cm, slow blink = worse than 5 cm, off = 5 cm or better                                                    |
|   <img src="images/car-battery-solid.svg" alt="Battery" width="30">    | steady = state of charge below 10 %                                                                                                                                   |
| <img src="images/charging-station-solid.svg" alt="Charge" width="30"> | docked: steady = 95 % or more, slow blink = 45 % or more, fast blink = below that; off = not docked                                                                   |


## Buttons

| Key         | Action                                                             |
| ----------- | ------------------------------------------------------------------ |
| `Start`     | short: start mowing (idle), pause (mowing), continue (paused)       |
| `Home`      | short: abort mowing and go home (mowing, paused)                   |
| `Enter`     | long: reset emergency                                              |
| `Up`/`Down` | volume up / down, 5 % per press                                    |

{{% alert title="Why does pressing a key start a countdown?" color="info" %}}
To reach the Cover UI you have to open the lid, and the lid sits on the emergency stop switch, which
triggers when it is opened. If you now press a key for an autonomous action (`Start`, `Home` or
`Enter`), the display shows a countdown ("close the lid"). Only when it is over does the panel send
the emergency reset and the key itself (e.g. `Start`) to the mower - so there is time to close the
lid again before it starts moving.
{{% /alert %}}
