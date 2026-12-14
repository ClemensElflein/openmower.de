---
title: "Cover UI"
linkTitle: "Cover UI"
weight: 530
description: >-
  What the LEDs and buttons of the mower's Cover UI mean: the YardForce Classic 500,
  SA 650 and SA 800 Pro panels and the Sabo display.
---

The **Cover UI** is the panel on the mower's hood: the YardForce panels show their state with a row
of LEDs, the SA 800 Pro and the Sabo have a small LCD. The low level drives it, so a state always
looks the same - no matter whether the panel runs the stock YardForce firmware or the
[OpenMower panel firmware](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md).

## Which panel do I have?

| Mower                                | Panel                            | Reference                                          |
| ------------------------------------ | -------------------------------- | -------------------------------------------------- |
| YardForce Classic 500 / 500B         | Calendar panel, `Mon`–`Sun` keys | [Classic 500 / 500B]({{< relref "classic-500" >}}) |
| YardForce SA/SC type                 | `4H` / `6H` / `8H` / `10H` keys  | [SA / SC type]({{< relref "sa" >}})                |
| YardForce SA 800 Pro                 | Keys around the LCD              | [SA 800 Pro]({{< relref "sa800pro" >}})            |
| Sabo MOWiT 500F, John Deere Tango E5 | Keys and LEDs around the LCD     | [Sabo]({{< relref "sabo" >}})                      |

## Panel firmware

A stock YardForce panel either carries the OpenMower panel firmware from the
[CoverUI repository](https://github.com/ClemensElflein/CoverUI/blob/main/Firmware/CoverUI/YardForce/README.md)
or the original YardForce firmware. The low level recognises the panel family on its own, so
nothing has to be configured: from OpenMower firmware 1.6 on, stock panels are supported as well.
The SA 800 Pro needs the OpenMower panel firmware.

{{% alert title="Volume" color="info" %}}
The panel's volume keys step the master volume in 5 % steps: `Mon` / `Tue` on the Classic 500,
`4H` / `6H` on the SA type and Up / Down on the SA 800 Pro and on the Sabo. The value the low level
stores survives a reboot - see [Sound]({{< relref "/docs/Knowledge-Base/configuration/sound" >}}).
{{% /alert %}}

## Switches and emergency inputs

The buttons of the panel are plain inputs and are configured in `inputs.yaml`; the shipped profiles
in the [ROS repository](https://github.com/ClemensElflein/open_mower_ros/tree/main/src/open_mower/params/hardware_specific)
already map the keys of each panel. On a stock panel the `Play` and `Home` keys are wired straight to
the carrier board (GPIO8/9, carrier board v1.2.0 and later) and never appear in the UART key frames;
on an OpenMower firmware panel they come over the panel's serial line. Both end up in the same
actions. How to add or change inputs is described under
[Configuring GPIO Inputs]({{< relref "/docs/Knowledge-Base/configuration/configure-gpio-inputs" >}}).
