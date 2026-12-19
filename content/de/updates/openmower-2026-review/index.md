---
title: "OpenMower 2026: der große Rückblick"
date: 2026-12-19
author: "Jörg Ebeling"
description: "Neue Motorcontroller, YardForce 1.2.x, modulare Universal-Module, ein neues Sound-System, OEM-CoverUIs und neue Apps: was 2026 bei OpenMower passiert ist und warum deine v1-Hardware weiterläuft."
---

„Stille Nacht, heilige Nacht" steht vor der Tür, und der stillste Ort des Jahres war ausgerechnet dieser Announcements-Channel. Bevor uns das Jahr 2027 erwischt und die nächste Mow-Season überrollt, ist jetzt der richtige Moment für einen raschen Blick zurück. Denn 2026 war alles andere als still: In fast jedem Bereich hat sich OpenMower bewegt, von der Motorsteuerung bis zur App.

**Auf einen Blick:**

- 🛠️ **Hardware**: xESC2-Lite, xESC2-mini 2.0 in „Standard" und „Power", YardForce-Platine 1.2.x und eine Universal-Platine, deren Module es jetzt einzeln gibt
- 🧠 **Firmware & ROS**: Sound ist zurück, OEM-CoverUIs ohne Neuflashen, neue Planung, viel unter der Haube
- 📱 **Apps**: eine neue offizielle App und MowBite aus der Community
- ✅ **Kompatibilität**: Deine v1-Hardware bleibt dabei

Weil das die Frage ist, die vor jeder Neuerung zuerst kommt: Ja, die alte v1-Hardware ist immer noch kompatibel. Nichts von alledem setzt ein neues Board voraus.

Und weil dies der einzige Ort war, an dem 2026 nichts stand, gehen wir die Neuigkeiten jetzt der Reihe nach durch.

### Hardware {#hardware}

Der **xESC2-Lite** ist der neue, günstigere ESC für die **Drive-Motoren**. Er kann genau das, was der Antrieb braucht, und läuft wie die anderen xESCs auf der VESC-basierten Firmware, die ihre Variante per OTP erkennt. → [v1.0.1](https://github.com/ClemensElflein/xESC-lite/releases/tag/v1.0.1)

**xESC2-mini 2.0: Standard und Power**

Zwei Änderungen machen die 2.0 aus:

- Ein **eigener DC/DC-Wandler** erzeugt die Treiberspannung jetzt außerhalb des Treiber-ICs.
- Dank **OTP-Branding** erkennt die Firmware beim Start die Board-Variante. So reicht eine Firmware für alle Varianten.

Gebaut wird in zwei Varianten: **Standard** entspricht dem bisherigen xESC2, **Power** ist für den SABO mit seinem großen, schweren Messer gedacht (größere FETs, kleinere Phasen-Shunts). Dazu USB-C. → [v2.0.5](https://github.com/ClemensElflein/xESC/releases/tag/v2.0.5)

Bei der **YardForce-Trägerplatine 1.2.x** haben wir den Robot-Adapter und die OEM-Plugs überarbeitet. Die OEM-Buttons sind jetzt 5V-tolerant. Nebenbei sind es dadurch **6 statt 4 Hall-Eingänge** für Not-Aus & Co. geworden. Dazu Detailfixes an MMCX-Bohrung, VBATT-/VCHARGE-ADC Filter und Silkscreen. → [v1.2.1](https://github.com/xtech/hw-openmower-yardforce/releases/tag/v1.2.1)

Die Mäher **[SABO MOWiT 500F und John Deere Tango E5](https://github.com/xtech/hw-openmower-sabo)** sprechen jetzt mit dem Batteriemanagementsystem und regeln die Leistung dynamisch. Die Trägerplatine v0.6 schützt vor Rückstrom aus den Motoren.

**Universal-Platine: jetzt modular**

Auseinandernehmen ließ sich die große [Universal-Platine](https://github.com/xtech/hw-openmower-universal) schon vorher. Weil das aber nicht bei allen reibungslos lief und der ein oder andere auch mal ein einzelnes Modul ersetzen wollte, gibt es die Universal-Module jetzt als eigene Platinen, die du dort einbauen kannst, wo im Mäher Platz ist:

- **[hw-module-logic](https://github.com/xtech/hw-module-logic)**: xCore-Slot, 7–32 V, GPS, 2× USB, 2× Gigabit-Ethernet, 5× UART, I2C fürs Lade-Modul, Regen-Sensor, 4× Hall
- **[hw-module-xesc](https://github.com/xtech/hw-module-xesc)**: Träger für den xESC2-lite/mini, Schraubklemmen, TVS-Schutz. Mehrfach bestückt sind damit theoretisch auch Mäher mit 3+ Motoren drin
- **[hw-charger](https://github.com/xtech/hw-charger)**: das Lade-Modul
- **[hw-module-gps](https://github.com/xtech/hw-module-gps)**: die Trägerplatine für den GPS-Empfänger

**Husqvarna 310 MKII: Platine aus der Community**

[@ELuigi](https://github.com/ELuigi) hat für seinen 310 MKII eine eigene Trägerplatine gebaut. Das Roboter-Profil (`hw-openmower-310mk2`) ist inzwischen in der Firmware dabei. Die Platine selbst gibt es bei ihm.

### Firmware & ROS {#firmware-ros}

Sieben ROS- und ein gutes Dutzend Firmware-Stände später stehen wir bei **ROS v1.6.0** und **Firmware v1.6.1** (die Minor-Versionen gehören zusammen). Die Highlights:

- 🎛️ Um **OEM-CoverUIs** zu unterstützen, spricht der CoverUI-Treiber nun auch das Original-Protokoll der YardForce-Hauptplatine. Unveränderte Panels der meistverbreiteten Modelle (Classic 500/500B, SA-Typen, NX80i) laufen **ohne Neuflashen**. Der Treiber erkennt neben den MOD-Varianten auch die Panel-Familie und das Modell zur Laufzeit.
- 🗺️ **Karte & Planung**: eigene Einstellungen für jede Mähfläche (Bahnen, Überlappung, Offset, Winkel). Ein neuer `mowing.plan`-RPC liefert den Coverage-Plan einer Fläche, und externe Planner können ihn übernehmen. Die Basis, auf der MowBites Planner aufsetzt.
  Außerdem kannst du Flächen auslassen, ohne sie zu löschen, oder den Mäher mit ausgeschaltetem Messer über einen Weg fahren lassen.
- 🔊 **Sound ist zurück**. Das neue Sound-System im Low Level bietet eigene Ansage-Varianten sowie TTS- und Sprachpakete für **11 Sprachen** (FR, NL, PL, SV, DA, NO, CS, LT, ES, IT, FI). Die Gesamtlautstärke liegt jetzt in der Firmware, also am Mäher.
- 💻 **OpenMowerOS** v2.1 (Juli/August) brachte neue Mäher-Modelle und Detailverbesserungen.
- 🔧 **Unter der Haube**: Position und Events per MQTT, `logs.recent` für die Diagnose, deutlich härtere RPC-Verarbeitung (große Payloads, kaputte Eingaben legen keine Nodes mehr lahm), eine einzige Firmware-Binärdatei mit Plattformerkennung zur Laufzeit, neue Robot-Profile und Unterstützung für das Universal-Board.
- 🖥️ Den **Simulator** kannst du jetzt per [Docker Compose](https://openmower.de/latest/de/docs/knowledge-base/advanced/run-simulation/) am Rechner starten. Das Buildroot-Image für CM4 und CM5 und die Portierung auf ROS 2 sind noch in Arbeit.
- **[OpenMower.de](https://openmower.de/latest/de/)** hat einen neuen Look, Offline-Suche, deutsche Übersetzungen und eine [Übersicht über die Tasten und LEDs der CoverUIs](https://openmower.de/latest/de/docs/knowledge-base/operation/coverui/).

### Apps {#apps}

- 📱 Die **OpenMower-App** ([xtech/openmower-app](https://github.com/xtech/openmower-app)) von [@rovo89](https://github.com/rovo89) startete im März als neue offizielle App, zunächst mit einem Karteneditor. Die Vorarbeit dafür steckt bis heute im Grundsystem: neue RPCs, Log-Zugriff, Metadaten-Service.
  Dazu kamen inzwischen der Strecken- und Ereignisverlauf, Einstellungen je Mähfläche und die Steuerung des Simulators.
- 🚀 **MowBite** ([mkaaaaaay/mowbite](https://github.com/mkaaaaaay/mowbite) + [mowbite-planner](https://github.com/mkaaaaaay/mowbite-planner)) von [@mkaaaaaay](https://github.com/mkaaaaaay) ist eine Community-App, die wir gern als Alternative offiziell ins Projekt holen. Features, Bedienung und Look sind aller Ehren wert. Ob und wie MowBite offiziell ins Projekt wandern kann, wird uns 2027 verraten.
  MowBite berücksichtigt auf Wunsch das Wetter im Mähplan. Der Planner rechnet beim Wenden mit den Abmessungen des ganzen Mähers.

### Und das Wichtigste: v1 bleibt dabei {#kompatibel}

Das alles ist **additiv**: Die v1-Hardware läuft weiter, kein neues Board nötig, keine Zwangsumstellung. Die v2-Hardware und die neuen Module sind ein Angebot für alle, die mehr wollen.

### Mitgewirkt {#mitgewirkt}

Ein Jahr wie dieses ist Gemeinschaftsarbeit. Die großen Brocken 2026:

- [Clemens Elflein](https://github.com/ClemensElflein) (Einheitliche Firmware, Buildroot, Simulator, Website)
- [Jörg Ebeling](https://github.com/Apehaenger) (Elektronik, Laderegelung, Ton, Originalbedienfelder)
- [Robert Vollmer](https://github.com/rovo89) (OpenMower-App, Karteneditor, MQTT)
- [Jaap Vermaas](https://github.com/jrv) (CoverUI-Treiber für v2, Randbahnen je Fläche)
- [M’Kay](https://github.com/mkaaaaaay) (MowBite, externe Planer, Routenvorschau, Protokollzugriff)
- [ELuigi](https://github.com/ELuigi) (Husqvarna-310-MKII-Profil, Ladeparameter)
- [Reko Peltola](https://github.com/rpeltola) (Flächeneinstellungen in der App, Messerdrehrichtung und Drehzahl)
- [Ollie Walsh](https://github.com/olliewalsh) (NTRIP-Client, Hindernisverarbeitung, Simulation)
- [Jeremy Salwen](https://github.com/jeremysalwen) (Freifahren, Integration der Lenkregelung)
- [Erwin Spitaler](https://github.com/oe7set) (Firmware-Anleitung, CLI-Updates, GPS-Weiterleitung)
- [mascheck55](https://github.com/mascheck55) (Anleitung für By-Nav M10 und M20)

Danke an alle aus der Community für die vielen kleinen Beiträge, Issues und Beta-Tests!

### Links & Änderungslisten {#links}

- ROS: [v1.1.1 → v1.6.0](https://github.com/ClemensElflein/open_mower_ros/compare/v1.1.1...v1.6.0)
- Firmware: [v1.0.0 → v1.6.1](https://github.com/xtech/fw-openmower-v2/compare/v1.0.0...v1.6.1)
- xESC-Firmware: [v6.06-otp](https://github.com/ClemensElflein/xesc_firmware/releases/tag/v6.06-otp)
- Hardware: [xESC-lite](https://github.com/ClemensElflein/xESC-lite) · [xESC](https://github.com/ClemensElflein/xESC) · [YardForce](https://github.com/xtech/hw-openmower-yardforce) · [hw-module-logic](https://github.com/xtech/hw-module-logic) · [hw-module-xesc](https://github.com/xtech/hw-module-xesc) · [hw-charger](https://github.com/xtech/hw-charger)
- Software: [OpenMowerOS v2.1.1](https://github.com/ClemensElflein/OpenMowerOS/releases/tag/v2.1.1) · [openmower-cli v1.0.3](https://github.com/Apehaenger/openmower-cli/releases/tag/v1.0.3) · [xbot_framework v1.2.0](https://github.com/xtech/xbot_framework/releases/tag/v1.2.0)
- Apps: [OpenMower-App](https://github.com/xtech/openmower-app) · [MowBite](https://github.com/mkaaaaaay/mowbite) · [MowBite-Planner](https://github.com/mkaaaaaay/mowbite-planner)
