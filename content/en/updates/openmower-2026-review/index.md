---
title: "OpenMower 2026: the big year-end review"
date: 2026-12-19
author: "Jörg Ebeling"
description: "2026 brought new motor controllers, YardForce 1.2.x, individual modules for the Universal board, a new sound system, OEM CoverUIs and new apps. Here’s what changed at OpenMower and why your v1 hardware keeps working."
---

“Silent night, holy night” is just around the corner, and the quietest place all year was this Announcements channel, of all places. Before 2027 catches up with us and the next mowing season rolls right over us, now’s a good time for a quick look back. Because 2026 was anything but quiet. Things moved along in just about every corner of OpenMower, from motor control all the way to the app.

**At a glance:**

- 🛠️ **Hardware**: xESC2-Lite, xESC2-mini 2.0 in “Standard” and “Power”, the YardForce 1.2.x board and a Universal board whose modules are now available separately
- 🧠 **Firmware & ROS**: sound is back, OEM CoverUIs without reflashing, new planning features, plenty going on under the hood
- 📱 **Apps**: a new official app and MowBite from the community
- ✅ **Compatibility**: your v1 hardware is still in the game

To answer the first question everyone asks whenever something new comes along, yes, the old v1 hardware is still compatible. None of this requires a new board.

And since this was the only place where nothing got posted in 2026, let’s catch up one thing at a time.

### Hardware {#hardware}

**xESC2-Lite** is the new, cheaper ESC for the **drive motors**. It does exactly what the drive system needs and, like the other xESCs, runs the VESC-based firmware that uses OTP to tell which variant it’s running on. → [v1.0.1](https://github.com/ClemensElflein/xESC-lite/releases/tag/v1.0.1)

**xESC2-mini 2.0: Standard and Power**

Two changes set 2.0 apart:

- A **dedicated DC/DC converter** now supplies the driver voltage from outside the driver IC.
- **OTP branding** lets a single firmware image detect the board variant at startup.

It comes in two variants. **Standard** matches the previous xESC2, and **Power** is for the SABO with its big, heavy blade (larger FETs, lower-value phase shunts). Plus USB-C. → [v2.0.5](https://github.com/ClemensElflein/xESC/releases/tag/v2.0.5)

The **YardForce carrier board 1.2.x** got a few finishing touches on the connectors (robot adapter and OEM plugs), plus 5V-tolerant OEM buttons. Along the way, we ended up with **6 Hall inputs instead of 4** for the emergency stop and the like. Plus a few small fixes to the MMCX hole, VBATT/VCHARGE ADC filters and silkscreen. → [v1.2.1](https://github.com/xtech/hw-openmower-yardforce/releases/tag/v1.2.1)

The **[SABO MOWiT 500F and John Deere Tango E5](https://github.com/xtech/hw-openmower-sabo)** now talk to the battery management system and adjust power on the fly. Carrier v0.6 adds protection against backflow from the motors.

**Universal board: now modular**

You could already take the big [Universal board](https://github.com/xtech/hw-openmower-universal) apart. But that didn’t go smoothly for everyone, and a few people wanted to replace just one module now and then. So the Universal modules now come as separate boards you can put wherever you’ve got room in the mower:

- **[hw-module-logic](https://github.com/xtech/hw-module-logic)**: xCore slot, 7–32 V, GPS, 2× USB, 2× Gigabit Ethernet, 5× UART, I2C for the charger module, rain sensor, 4× Hall
- **[hw-module-xesc](https://github.com/xtech/hw-module-xesc)**: carrier for the xESC2-lite/mini, screw terminals, TVS protection. Fit more than one and you could even run a mower with 3+ motors, at least in theory
- **[hw-charger](https://github.com/xtech/hw-charger)**: the charger module
- **[hw-module-gps](https://github.com/xtech/hw-module-gps)**: the carrier for the GPS receiver

**Husqvarna 310 MKII: a board from the community**

[@ELuigi](https://github.com/ELuigi) built his own carrier board for his 310 MKII. The robot profile (`hw-openmower-310mk2`) is now part of the firmware. You can get the board itself from him.

### Firmware & ROS {#firmware-ros}

Seven ROS releases and a good dozen firmware releases later, we’re at **ROS v1.6.0** and **Firmware v1.6.1** (the minor versions go together). The highlights:

- 🎛️ To support **OEM CoverUIs**, the CoverUI driver now also speaks the original YardForce mainboard protocol. Stock panels from the most common models (Classic 500/500B, SA models, NX80i) work **without reflashing**. The driver detects the panel family and model at runtime, alongside the MOD variants.
- 🗺️ **Map & planning**: separate settings for each mowing area (passes, overlap, offset, angle). A new `mowing.plan` RPC returns the coverage plan for an area, and external planners can take it from there. That’s what MowBite’s planner builds on.
  You can also skip an area without deleting it, or let the mower cross a path with the blade off.
- 🔊 **Sound is back**. The new sound system in the low-level firmware supports custom voice prompts, plus TTS and language packs for **11 languages** (FR, NL, PL, SV, DA, NO, CS, LT, ES, IT, FI). The master volume now lives in the firmware, right on the mower.
- 💻 **OpenMowerOS** v2.1 (July/August) brought support for new mower models along with a few small improvements.
- 🔧 **Under the hood**: position and events via MQTT, `logs.recent` for diagnostics, much more robust RPC handling (large payloads and bad input no longer take down nodes), a single firmware binary that detects the platform at runtime, new robot profiles and support for the Universal board.
- 🖥️ You can now run the **simulator** on your PC with [Docker Compose](https://openmower.de/latest/docs/knowledge-base/advanced/run-simulation/). The Buildroot image for CM4 and CM5 and the ROS 2 port are still in development.
- **[OpenMower.de](https://openmower.de/latest/)** has a new look, offline search, German translations and a [guide to the CoverUI buttons and LEDs](https://openmower.de/latest/docs/knowledge-base/operation/coverui/).

### Apps {#apps}

- 📱 **OpenMower-App** ([xtech/openmower-app](https://github.com/xtech/openmower-app)) by [@rovo89](https://github.com/rovo89) launched in March as the new official app, starting with a map editor. The new RPCs, log access and metadata service we added for the app are still part of the core system today.
  Since then we’ve added track and event history, per-area settings and simulator controls.
- 🚀 **MowBite** ([mkaaaaaay/mowbite](https://github.com/mkaaaaaay/mowbite) + [mowbite-planner](https://github.com/mkaaaaaay/mowbite-planner)) by [@mkaaaaaay](https://github.com/mkaaaaaay) is a community app we’d love to bring into the project as an official alternative. The features, ease of use and look all deserve high praise. 2027 will tell us how and if MowBite can officially join the project.
  MowBite can schedule runs around the weather. Its planner takes the mower’s dimensions into account when planning turns.

### And most importantly, v1 is still in the game {#kompatibel}

All of this is **additive**. Your v1 hardware keeps working, no new board needed, no forced switch. The v2 hardware and the new modules are there for anyone who wants more.

### Contributors {#mitgewirkt}

A year like this takes a team.

- [Clemens Elflein](https://github.com/ClemensElflein) (Unified firmware, Buildroot, simulator, website)
- [Jörg Ebeling](https://github.com/Apehaenger) (Electronics, charging, sound, factory control panels)
- [Robert Vollmer](https://github.com/rovo89) (OpenMower App, map editor, MQTT)
- [Jaap Vermaas](https://github.com/jrv) (CoverUI driver for v2, per-area outlines)
- [M’Kay](https://github.com/mkaaaaaay) (MowBite, external planners, route previews, log access)
- [ELuigi](https://github.com/ELuigi) (Husqvarna 310 MKII profile, charger settings)
- [Reko Peltola](https://github.com/rpeltola) (Area settings in the app, blade direction and RPM)
- [Ollie Walsh](https://github.com/olliewalsh) (NTRIP client, obstacle handling, simulation)
- [Jeremy Salwen](https://github.com/jeremysalwen) (Recovery paths, steering patch integration)
- [Erwin Spitaler](https://github.com/oe7set) (Firmware guide, CLI updates, GPS forwarding)
- [mascheck55](https://github.com/mascheck55) (By-Nav M10 and M20 setup guide)

Thanks to everyone in the community for all the small contributions, issue reports and beta testing!

### Links & changelogs {#links}

- ROS: [v1.1.1 → v1.6.0](https://github.com/ClemensElflein/open_mower_ros/compare/v1.1.1...v1.6.0)
- Firmware: [v1.0.0 → v1.6.1](https://github.com/xtech/fw-openmower-v2/compare/v1.0.0...v1.6.1)
- xESC firmware: [v6.06-otp](https://github.com/ClemensElflein/xesc_firmware/releases/tag/v6.06-otp)
- Hardware: [xESC-lite](https://github.com/ClemensElflein/xESC-lite) · [xESC](https://github.com/ClemensElflein/xESC) · [YardForce](https://github.com/xtech/hw-openmower-yardforce) · [hw-module-logic](https://github.com/xtech/hw-module-logic) · [hw-module-xesc](https://github.com/xtech/hw-module-xesc) · [hw-charger](https://github.com/xtech/hw-charger)
- Software: [OpenMowerOS v2.1.1](https://github.com/ClemensElflein/OpenMowerOS/releases/tag/v2.1.1) · [openmower-cli v1.0.3](https://github.com/Apehaenger/openmower-cli/releases/tag/v1.0.3) · [xbot_framework v1.2.0](https://github.com/xtech/xbot_framework/releases/tag/v1.2.0)
- Apps: [OpenMower-App](https://github.com/xtech/openmower-app) · [MowBite](https://github.com/mkaaaaaay/mowbite) · [MowBite-Planner](https://github.com/mkaaaaaay/mowbite-planner)
