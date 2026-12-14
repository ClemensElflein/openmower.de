---
title: "OpenMower v1.6.0"
date: 2026-12-14
author: "Jörg Ebeling"
description: "Stock YardForce Cover UI panels, state of charge from the firmware, low-level master volume, new sound languages and YardForce platform detection."
---

[ROS v1.6.0](https://github.com/ClemensElflein/open_mower_ros/releases/tag/v1.6.0) and [firmware v1.6.0](https://github.com/xtech/fw-openmower-v2/releases/tag/v1.6.0) are out. The minor versions of firmware and ROS belong together: firmware v1.6.x is meant for ROS v1.6.x, so update both.

### Stock YardForce Cover UI panels

The CoverUI driver now speaks the original YardForce mainboard protocol, so an *unmodified* OEM panel (16 pin IDC, carrier board v1.2.0 or newer) works without reflashing it. Protocol, panel family and panel model are detected at runtime — there is nothing to configure. After a link loss the detection runs again, so a swapped panel is picked up without a reboot.

- **No `protocol` entry any more** — a `yf_cover_ui` entry `id: protocol` in `inputs.yaml` is now ignored (the rest of the section still loads) and rejected by the firmware, so drop it from custom configurations.
- **New profiles** — the YardForce SA 650 and SA 800 Pro come with a complete Cover UI configuration, including the hour/setup keys of modified RM-ECOW panels. The stock panel profiles add the Play/Home keys on GPIO8/9, because OEM panels wire them straight to the carrier board.
- **Volume keys** — `Mon`/`Tue` on the Classic 500 and `4H`/`6H` on the SA type panels step the master volume.
- **Reference** — the new [Cover UI]({{< relref "/docs/Knowledge-Base/operation/coverui" >}}) section describes every LED and every key of the Classic 500, SA 650, SA 800 Pro and the Sabo display.

### State of charge from the firmware

`Power.battery_pct` is now the low level's own estimate from the charger measurement, instead of a voltage the high level re-derived from stale charger data. The firmware learns "full" at the end of every charge and reports `NaN` whenever the estimate is not available, so the panel keeps its last value instead of jumping. `mower_logic` prefers the firmware value and only falls back to a voltage estimate when there is none.

A missing battery pack is reported as `NO_BATTERY` instead of a charge state that flapped every second: no charge announcements without a pack, and the Sabo main screen stops showing the bulk capacitor voltage.

### Sound

- **Low-level master volume** — the firmware owns the master volume (stored on the mower, works without ROS). The Sabo display shows a toast while changing it, and the volume keys of the panel step in 5 % increments.
- **More languages** — Danish, Norwegian, Czech, Lithuanian, Spanish, Italian and Finnish sound definitions.
- **Station announcement** — "charging station reached" follows the dock contact, so a top-up charge in the dock no longer repeats it. The full pack is still announced when the charge ends.

### YardForce platform detection

The firmware detects its variant at boot: Sabo and xBot from the carrier EEPROM, YardForce V4 from the YFR4 status frames on the mower ESC UART (silence means the VESC variant). This fixes a `YardForce` board that booted with the wrong mower driver and stayed in `SERVICE_NOT_READY`. The variant is reported over the new `GetRobotVariant` RPC and logged by ROS once per connection (`Low level robot variant: YardForce-V4`).

From carrier board v1.2.1 on, the ADC scaling comes from the hardware version and the software EMA filter is off — the board's RC filter makes it obsolete.

### 520 MHz for ECC RAM

The STM32H723 clock tree runs at 520 MHz now (HCLK 260 MHz, PCLK 130 MHz) instead of 550 MHz. The lower clock gives the ECC-protected RAM the margin it needs to run safely. I2C timing and the mower PWM frequency were adapted to the new clock tree.

### Fixes & internals

- **ESC diagnostics** — an unresponsive mower or drive ESC is now logged (rate limited) instead of only showing up as a sticky emergency, and the ESC status values are typed enums on both sides.
- **Removed** — the retired unsafe bootloader image is gone from the tree, so a build no longer produces the legacy combined image.

**Changelogs:** [ROS v1.5.0 → v1.6.0](https://github.com/ClemensElflein/open_mower_ros/compare/v1.5.0...v1.6.0) · [firmware v1.5.0 → v1.6.0](https://github.com/xtech/fw-openmower-v2/compare/v1.5.0...v1.6.0)
