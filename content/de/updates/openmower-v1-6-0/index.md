---
title: "OpenMower v1.6.0"
date: 2026-12-14
author: "Jörg Ebeling"
description: "Stock-Cover-UI-Panels von YardForce, Ladezustand aus der Firmware, Gesamtlautstärke im Low Level, neue Soundsprachen und YardForce-Plattformerkennung."
---

[ROS v1.6.0](https://github.com/ClemensElflein/open_mower_ros/releases/tag/v1.6.0) und [Firmware v1.6.0](https://github.com/xtech/fw-openmower-v2/releases/tag/v1.6.0) sind da. Die Minor-Versionen von Firmware und ROS gehören zusammen: Firmware v1.6.x ist für ROS v1.6.x gedacht, also beides aktualisieren.

### Stock-Cover-UI-Panels von YardForce {#cover-ui-panels}

Der CoverUI-Treiber spricht jetzt das Original-Protokoll der YardForce-Hauptplatine. Ein *unverändertes* OEM-Panel (16-poliger IDC, Trägerplatine ab v1.2.0) funktioniert damit ohne Neuflashen. Protokoll, Panel-Familie und Panel-Modell werden zur Laufzeit erkannt – zu konfigurieren gibt es nichts. Nach einem Verbindungsverlust läuft die Erkennung erneut, ein getauschtes Panel wird also ohne Neustart erkannt.

- **Kein `protocol`-Eintrag mehr** – ein `yf_cover_ui`-Eintrag `id: protocol` in der `inputs.yaml` wird ignoriert (der Rest des Abschnitts wird weiter geladen) und von der Firmware abgelehnt. In eigenen Konfigurationen also entfernen.
- **Neue Profile** – YardForce SA 650 und SA 800 Pro kommen mit vollständiger Cover-UI-Konfiguration, inklusive der Stunden-/Setup-Tasten modifizierter RM-ECOW-Panels. Die Stock-Panel-Profile ergänzen die Play-/Home-Tasten auf GPIO8/9, weil OEM-Panels sie direkt auf die Trägerplatine führen.
- **Lautstärketasten** – `Mon`/`Tue` beim Classic 500 und `4H`/`6H` beim SA-Typ stellen die Gesamtlautstärke.
- **Referenz** – der neue Abschnitt [Cover UI]({{< relref "/docs/Knowledge-Base/operation/coverui" >}}) beschreibt jede LED und jede Taste des Classic 500, SA 650, SA 800 Pro und des Sabo-Displays.

### Ladezustand aus der Firmware {#ladezustand-aus-der-firmware}

`Power.battery_pct` ist jetzt die eigene Schätzung des Low Levels aus der Charger-Messung – statt einer Spannung, die das High Level aus veralteten Charger-Daten neu berechnet hat. Die Firmware lernt „voll" am Ende jedes Ladevorgangs und meldet `NaN`, sobald die Schätzung nicht verfügbar ist; das Panel behält dann seinen letzten Wert, statt zu springen. `mower_logic` bevorzugt den Wert der Firmware und fällt nur ohne ihn auf eine Spannungsschätzung zurück.

Ein fehlender Akkupack wird als `NO_BATTERY` gemeldet statt als Ladezustand, der jede Sekunde umschlug: keine Ladeansagen ohne Pack, und das Sabo-Hauptdisplay zeigt nicht mehr die Spannung der Stützkondensatoren an.

### Sound {#sound}

- **Gesamtlautstärke im Low Level** – die Firmware besitzt die Gesamtlautstärke (am Mäher gespeichert, funktioniert ohne ROS). Das Sabo-Display zeigt beim Ändern einen Toast, die Lautstärketasten des Panels stellen in 5-%-Schritten.
- **Mehr Sprachen** – Sound-Definitionen für Dänisch, Norwegisch, Tschechisch, Litauisch, Spanisch, Italienisch und Finnisch.
- **Ladestation** – „Ladestation erreicht" hängt jetzt am Dockkontakt, ein Nachladen in der Station wiederholt die Ansage also nicht mehr. Der volle Akku wird am Ende des Ladevorgangs weiterhin angesagt.

### YardForce-Plattformerkennung {#yardforce-plattformerkennung}

Die Firmware erkennt ihre Variante beim Booten: Sabo und xBot über das Trägerplatine-EEPROM, YardForce V4 über die YFR4-Statusframes am UART des Mähwerk-ESC (Stille bedeutet die VESC-Variante). Das behebt ein `YardForce`-Board, das mit dem falschen Mähwerk-Treiber bootete und in `SERVICE_NOT_READY` hängen blieb. Die Variante kommt über den neuen `GetRobotVariant`-RPC und wird von ROS einmal pro Verbindung geloggt (`Low level robot variant: YardForce-V4`).

Ab Trägerplatine v1.2.1 kommt die ADC-Skalierung aus der Hardware-Version, und der Software-EMA-Filter ist aus – der RC-Filter der Platine macht ihn überflüssig.

### 520 MHz für sicheren ECC-RAM {#takt}

Der Taktbaum des STM32H723 läuft jetzt mit 520 MHz (HCLK 260 MHz, PCLK 130 MHz) statt 550 MHz. Der niedrigere Takt gibt dem ECC-gesicherten RAM die Reserven, die er für einen sicheren Betrieb braucht. I2C-Timing und die PWM-Frequenz des Mähwerks wurden auf den neuen Taktbaum angepasst.

### Korrekturen & Interna {#korrekturen}

- **ESC-Diagnose** – ein nicht antwortender Mähwerk- oder Fahrantriebs-ESC wird jetzt (gedrosselt) geloggt, statt nur als hängender Not-Aus aufzufallen. Die ESC-Statuswerte sind auf beiden Seiten typisierte Enums.
- **Entfernt** – das zurückgezogene unsichere Bootloader-Image ist aus dem Baum verschwunden, ein Build erzeugt also kein altes Kombi-Image mehr.

**Änderungslisten:** [ROS v1.5.0 → v1.6.0](https://github.com/ClemensElflein/open_mower_ros/compare/v1.5.0...v1.6.0) · [Firmware v1.5.0 → v1.6.0](https://github.com/xtech/fw-openmower-v2/compare/v1.5.0...v1.6.0)
