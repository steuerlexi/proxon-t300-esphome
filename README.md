![Proxon T300 ESPHome Integration Banner](banner.svg)

# Proxon T300 → ESPHome (Home Assistant)

[![ESPHome](https://img.shields.io/badge/ESPHome-2026.5%2B-blue)](https://esphome.io)
[![Hardware](https://img.shields.io/badge/Hardware-XIAO%20ESP32--C6%20%2B%20RS485-green)](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/)

ESPHome / Modbus integration for the **Proxon T300 fresh-air heat pump water heater** into Home Assistant.

Based on reverse-engineering work by [zathras777/t300](https://github.com/zathras777/t300).

> 🇩🇪 *Deutsche Übersetzung siehe unten / German translation below*

---

## ⚠️ Disclaimer — Use at your own risk

**This project is provided as-is without any warranty. All modifications to your heat pump are done entirely at your own risk.**

- Incorrect wiring can **damage your T300** or void its warranty.
- Writing holding registers (switches, setpoints) can **change operating parameters** of a running appliance.
- Always verify your Modbus wiring before powering on.
- Do not attempt this if you are not comfortable working with mains-connected equipment.

**By using this project, you accept full responsibility for any consequences.**

---

## 🎯 What works

| Feature | Status |
|---------|--------|
| **7 temperature sensors** (tank, evaporator, compressor, suction line, etc.) | ✅ Live |
| **Operating hours** (seconds + 2h blocks → total hours) | ✅ Live |
| **Fan speed** | ✅ Live |
| **Status flags** (compressor, heater, fan, defrost) | ✅ Live |
| **Control switches** (main power, boost, PV mode, legionella) | ✅ Writable |
| **Setpoints** (temperature, standby timeout, heater target) | ✅ Writable |
| **ESP32 chip temperature** + **availability check** | ✅ Template |

> ⚡ Communication runs over **Thread** (OpenThread) directly into the Home Assistant network — no Wi-Fi required.

---

## 🔧 Hardware Setup

### Required Parts

| Component | Recommendation |
|-----------|---------------|
| Microcontroller | **Seeed Studio XIAO ESP32-C6** |
| RS485 Transceiver | **Waveshare TTL-to-RS485** |
| Cables | Jumper wires (Dupont), 2-wire shielded cable to heat pump |

**T300 main PCB** (X17 connector bottom right — Modbus port):

![T300 PCB](images/t300-pcb.jpg)

### Waveshare RS485 Module

![Waveshare RS485 — front](images/waveshare-rs485-1.jpg)
![Waveshare RS485 — side/pins](images/waveshare-rs485-2.jpg)

### XIAO ESP32-C6 (back side)

![ESP32-C6 back](images/esp32-back-1.jpg)
![ESP32-C6 back detail](images/esp32-back-2.jpg)

### Wiring: XIAO ESP32-C6 ↔ Waveshare RS485

| XIAO Pin | Waveshare Pin | Example Color | Note |
|----------|--------------|---------------|------|
| **5V** | **VCC** | Red | Module power supply |
| **GND** | **GND** | Black | Common ground |
| **GPIO22** (D5) | **RXD** | White | ESP-**TX** → Module-**RX** |
| **GPIO23** (D4) | **TXD** | Red | ESP-**RX** → Module-**TX** |

> 📝 **RX/TX note:** The labels on the Waveshare module refer to the **module side**. `RXD` means "receive data" — the ESP's **TX line** must go here. In the YAML we defined `GPIO22` as `rx_pin` and `GPIO23` as `tx_pin`, which matches the physical wiring.

### Wiring: Waveshare ↔ Proxon T300

At the green screw terminal of the Waveshare module:

| Waveshare | T300 X17 | Note |
|-----------|----------|------|
| **A+** | **A** | ⚠️ May need swapping (see below) |
| **B-** | **B** | ⚠️ May need swapping (see below) |
| — | **GND (Pin 3)** | **MUST** be connected to ESP-GND! |

### Critical Hardware Lessons (learned the hard way)

1. **Connect GND!**  
   ESP-GND → T300-X17-Pin3 (GND). Without this reference point you **will** get timeouts (`Stop waiting for response`).

2. **Swap A/B!**  
   RS485 polarity is manufacturer-dependent. If the blue TX LED on the Waveshare blinks but you see timeouts in the log: swap A and B on the green terminal once. Our working combination was: **Waveshare-A → T300-B** and **Waveshare-B → T300-A**.

3. **`register_count: 1`**  
   The T300 does **not** support multi-register reads. Every sensor needs `register_count: 1`.

**Fully wired ESP32-C6 + Waveshare RS485** (ready for installation):

![ESP32-C6 + RS485 wired](images/esp32-rs485-wired.jpg)

---

## 💿 Software

### 1. Preparation

Copy [`proxon-t300.yaml`](proxon-t300.yaml) into your ESPHome directory (e.g. `/config/esphome/`).

Create these entries in your `secrets.yaml`:

```yaml
proxon_api_encryption_key: "YOUR_API_KEY_HERE"
proxon_ota_password: "YOUR_OTA_PASSWORD_HERE"
proxon_thread_tlv: "YOUR_THREAD_TLV_HERE"
```

> **Thread TLV:** Found in Home Assistant under *Settings → Thread → your network → TLV*.

### 2. Configure the T300

Ensure the following is set on the T300 display:

- **Modbus Address:** `20`
- **Baud Rate:** `19200`
- **Parity:** `EVEN`
- **F17 "Modbus Write Enabled":** `ON` (switches and numbers will not work without this!)

### 3. Flash

Via ESPHome Dashboard or CLI:

```bash
esphome run proxon-t300.yaml
```

---

## 📊 Available Entities

### Sensors (Input Registers)

| Entity | Register | Description | Unit |
|--------|----------|-------------|------|
| `T300 Water Temperature Tank Bottom` | 13 | Bottom of tank | °C |
| `T300 Water Temperature Tank Middle` | 14 | Middle of tank (main temperature) | °C |
| `T300 Evaporator Temperature` | 12 | Evaporator | °C |
| `T300 Temp Before Evaporator` | 11 | Before evaporator | °C |
| `T300 Compressor Temperature` | 15 | Compressor | °C |
| `T300 Suction Line Temperature` | 16 | Suction line | °C |
| `T300 Heating Element Value` | 23 | Heating element temperature | °C |
| `T300 Fan Speed` | 38 | Fan RPM | U/min |
| `T300 Operating Seconds` | 59 | Seconds in current block | s |
| `T300 Operating Hours 2h Blocks` | 60 | Number of 2-hour blocks | ×7200s |
| `T300 Total Operating Hours` | — | Template: blocks × 7200 + seconds | h |
| `T300 ESP32 Chip Temperature` | — | Internal ESP32 temperature sensor | °C |

### Binary Sensors (Status Flags)

| Entity | Register | Meaning |
|--------|----------|---------|
| `T300 Compressor Active` | 24 | Compressor running |
| `T300 Supplementary Heater Active` | 25 | Supplementary heater on |
| `T300 Heating Element Running` | 26 | Heating element active |
| `T300 Fan Active` | 27 | Fan running |
| `T300 Defrost Status` | 28 | Defrost mode active |
| `T300 Online` | — | ESP32 reachable |
| `T300 Available` | — | Modbus communication OK |

### Switches (Holding Registers)

| Entity | Register | Function |
|--------|----------|----------|
| `T300 Main Switch` | 2 | On/Off |
| `T300 Heater Boost` | 1 | Instant heating |
| `T300 PV Function` | 10 | Solar PV mode |
| `T300 Legionella Function` | 25 | Legionella protection |

### Numbers (Setpoints — Holding Registers)

| Entity | Register | Range | Unit |
|--------|----------|-------|------|
| `T300 Target Temperature` | 0 | 10–65 | °C |
| `T300 Display Standby` | 9 | 1–300 | s |
| `T300 Heater Target Temperature` | 3 | 10–80 | °C |

---

## 📋 Modbus Register Tables

Source: [github.com/zathras777/t300](https://github.com/zathras777/t300)

> **Note:** The "human readable" addresses in the table are 1-based. In ESPHome / Modbus addresses **always subtract 1**.

### Input Registers (Read-Only)

| Table | Modbus | Description | Encoding | Status |
|-------|--------|-------------|----------|--------|
| 12 | 11 | Temp before evaporator | Negative: -1000, then ÷10 | ✅ Verified |
| 13 | 12 | Evaporator temperature | Negative: -1000, then ÷10 | ✅ Verified |
| 14 | 13 | Tank bottom | Negative: -1000, then ÷10 | ✅ Verified |
| 15 | 14 | Tank middle | Negative: -1000, then ÷10 | ✅ Verified |
| 16 | 15 | Compressor temperature | Negative: -1000, then ÷10 | ✅ Verified |
| 17 | 16 | Suction line temperature | Negative: -1000, then ÷10 | ✅ Verified |
| 18 | 17 | AUX circuit temperature | Negative: -1000, then ÷10 | ❌ Implausible (~157°C) |
| 23 | 22 | Additional sensor | Negative, then ÷10 | ❌ Not connected (0°C) |
| 24 | 23 | Heating element value | Negative, then ÷10 | ✅ Verified |
| 25 | 24 | Compressor active | Flag | ✅ Verified |
| 26 | 25 | Supplementary heater active | Flag | ✅ Verified |
| 27 | 26 | Heating element running | Flag | ✅ Verified |
| 28 | 27 | Fan active | Flag | ✅ Verified |
| 29 | 28 | Defrost status | Flag | ✅ Verified |
| 39 | 38 | Fan speed | Unsigned | ✅ Verified |
| 60 | 59 | Operating seconds | Unsigned (0–7199) | ✅ Verified |
| 61 | 60 | 2h blocks | Unsigned | ✅ Verified |

### Holding Registers (Read/Write)

| Table | Modbus | Description | Encoding | Status |
|-------|--------|-------------|----------|--------|
| 1 | 0 | Target temperature | Tenths — **multiply: 10** | ✅ Verified |
| 2 | 1 | Boost / heater | Unsigned | ✅ Verified |
| 3 | 2 | System status | Flag | ✅ Verified |
| 4 | 3 | Heater target temp | Tenths — **multiply: 10** | ✅ Verified |
| 5 | 4 | Fan stage 1 | Unsigned | 🔬 Experimental |
| 6 | 5 | Fan stage 2 | Unsigned | 🔬 Experimental |
| 7 | 6 | Language | Unsigned (0=DE, 1=EN) | 🔬 Experimental |
| 10 | 9 | Display standby | Unsigned (seconds) | ✅ Verified |
| 11 | 10 | Solar PV active | Flag | ✅ Verified |
| 12 | 11 | Heater threshold | Negative: -100, then ÷10 | 🔬 Experimental |
| 13 | 12 | Heater exclusive mode | Flag | 🔬 Experimental |
| 25 | 24 | Filter change cycle | Unsigned (days) | 🔬 Experimental |
| 26 | 25 | Legionella function | Flag | ✅ Verified |
| 27 | 26 | Low-temperature setpoint | Tenths (÷10) | ❌ Implausible (85°C) |
| 28 | 27 | AUX mode active | Flag | 🔬 Experimental |

---

## 🛠️ Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `Stop waiting for response` / timeouts | **GND missing** | Connect ESP-GND → T300-X17-Pin3 (GND) |
| `CRC check failed` | **A/B reversed** | Swap A and B on the green terminal |
| Values show `unknown` / `NaN` | `register_count > 1` | Set `register_count: 1` |
| Negative temperatures wrong (e.g. -100°C) | Lambda missing | See `lambda` in config for negative temp correction |
| Number shows 5000 instead of 50°C | `multiply` misunderstood | In `number.modbus_controller`, `multiply` is a **DIVISOR** on read. `multiply: 10` → raw 500 / 10 = 50°C |
| Switches do not respond | **F17 is OFF** | T300 display → Settings → F17 "Modbus Write Enabled" = **ON** |
| Value is implausible (e.g. 157°C) | Sensor/register does not exist | Remove entity or verify hardware is present |
| ESPHome does not compile | `device_class: fan` on binary_sensor | `fan` is not a valid `device_class` for binary_sensor. Use `running`. |

---

## ⚙️ Technical Details

### Scaling & Negative Temperatures

The T300 stores temperatures with one decimal place as an integer (×10).  
Negative values are encoded as an **offset**:

- **"Large"** (e.g. evaporator): value > 700 → `return (x - 1000.0) * 0.1`
- **"Small"** (e.g. heater threshold): value > 70 → `return (x - 100.0) * 0.1`

### `multiply` in Numbers

ESPHome's `number.modbus_controller` uses `multiply` as a **DIVISOR** when reading:

```
Displayed value = Raw value / multiply
```

Example: Target temperature 50°C → register raw value 500 → `multiply: 10` → 500 / 10 = 50°C

---

## 📝 Changelog

| Version | Date | Changes |
|---------|------|---------|
| **3.0** | 2026-06-01 | Final version: corrected register addresses, smoothing (moving average), icons, `device_class`, template sensors (operating hours, availability), removed: implausible entities |
| 2.0 | 2026-05-31 | Hardware fixes: GND connection, A/B swap, RX/TX pins GPIO22/23 |
| 1.0 | 2026-05-30 | First version based on zathras777/t300 docs |

---

## 📚 Sources

- [github.com/zathras777/t300](https://github.com/zathras777/t300) — Modbus register documentation
- [wiki.seeedstudio.com/xiao_esp32c6_getting_started](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/) — XIAO ESP32C6 Pinout
- [esphome.io/components/modbus_controller](https://esphome.io/components/modbus_controller/) — ESPHome Modbus Controller docs

---

## 🏠 Author

Created by [steuerlexi](https://github.com/steuerlexi) for the Proxon T300 community.

---

---

# 🇩🇪 Deutsche Übersetzung

> **Hinweis:** Die englische Version ist die primäre Dokumentation. Diese Übersetzung dient als zusätzliche Hilfe.

## ⚠️ Haftungsausschluss — Auf eigene Gefahr

**Dieses Projekt wird ohne jegliche Gewährleistung bereitgestellt. Alle Modifikationen an Ihrer Wärmepumpe erfolgen ausschließlich auf eigene Gefahr.**

- Falsche Verkabelung kann die **T300 beschädigen** oder die Garantie erlöschen lassen.
- Das Schreiben von Holding-Registern (Schalter, Sollwerte) kann **Betriebsparameter** eines laufenden Geräts verändern.
- Überprüfen Sie immer die Modbus-Verkabelung vor dem Einschalten.
- Versuchen Sie dies nicht, wenn Sie sich nicht mit netzbetriebenen Geräten auskennen.

**Mit der Nutzung dieses Projekts übernehmen Sie die volle Verantwortung für alle Folgen.**

## 🎯 Was ist möglich?

Siehe englische Feature-Matrix oben.

## 🔧 Hardware-Aufbau

### Benötigte Teile

| Komponente | Empfehlung |
|-----------|------------|
| Mikrocontroller | **Seeed Studio XIAO ESP32-C6** |
| RS485-Transceiver | **Waveshare TTL-zu-RS485** |
| Kabel | Jumperkabel (Dupont), 2-adriges geschirmtes Kabel zur Heizung |

**T300 Hauptplatine** (X17-Anschluss unten rechts — Modbus-Port):

![T300 PCB](images/t300-pcb.jpg)

### Waveshare RS485 Modul

![Waveshare RS485 — Vorderseite](images/waveshare-rs485-1.jpg)
![Waveshare RS485 — Seite/Anschlüsse](images/waveshare-rs485-2.jpg)

### XIAO ESP32-C6 (Rückseite)

![ESP32-C6 Rückseite](images/esp32-back-1.jpg)
![ESP32-C6 Rückseite Detail](images/esp32-back-2.jpg)

### Verkabelung: XIAO ESP32-C6 ↔ Waveshare RS485

| XIAO Pin | Waveshare Pin | Beispiel-Farbe | Hinweis |
|----------|--------------|---------------|---------|
| **5V** | **VCC** | Rot | Modul-Stromversorgung |
| **GND** | **GND** | Schwarz | Gemeinsame Masse |
| **GPIO22** (D5) | **RXD** | Weiß | ESP-**TX** → Modul-**RX** |
| **GPIO23** (D4) | **TXD** | Rot | ESP-**RX** → Modul-**TX** |

> 📝 **RX/TX Hinweis:** Die Beschriftung auf dem Waveshare-Modul bezieht sich auf die **Modul-Seite**. `RXD` bedeutet "Empfangs-Daten" — dort muss die **TX-Leitung** des ESP hineingehen. In der YAML haben wir `GPIO22` als `rx_pin` und `GPIO23` als `tx_pin` definiert, was der physischen Verdrahtung entspricht.

### Verkabelung: Waveshare ↔ Proxon T300

An der grünen Schraubklemme des Waveshare-Moduls:

| Waveshare | T300 X17 | Hinweis |
|-----------|----------|---------|
| **A+** | **A** | ⚠️ Möglicherweise tauschen (siehe unten) |
| **B-** | **B** | ⚠️ Möglicherweise tauschen (siehe unten) |
| — | **GND (Pin 3)** | **MUSS** mit ESP-GND verbunden werden! |

### Kritische Hardware-Lektionen (durch Trial-and-Error gelernt)

1. **GND verbinden!**  
   ESP-GND → T300-X17-Pin3 (GND). Ohne diesen Bezugspunkt gibt es garantiert Timeouts (`Stop waiting for response`).

2. **A/B tauschen!**  
   RS485-Polarität ist herstellerabhängig. Wenn die blaue TX-LED am Waveshare zwar blinkt, aber im Log Timeouts stehen: A und B an der grünen Klemme einmal gegeneinander tauschen. Bei uns war die funktionierende Kombination: **Waveshare-A → T300-B** und **Waveshare-B → T300-A**.

3. **`register_count: 1`**  
   Der T300 unterstützt kein Multi-Register-Read. Jeder Sensor braucht `register_count: 1`.

**Vollständig verdrahteter ESP32-C6 + Waveshare RS485** (einsatzbereit):

![ESP32-C6 + RS485 verdrahtet](images/esp32-rs485-wired.jpg)

## 💿 Software

### 1. Vorbereitung

Kopieren Sie [`proxon-t300.yaml`](proxon-t300.yaml) in Ihr ESPHome-Verzeichnis (z.B. `/config/esphome/`).

Erstellen Sie diese Einträge in Ihrer `secrets.yaml`:

```yaml
proxon_api_encryption_key: "IHR_API_KEY_HIER"
proxon_ota_password: "IHR_OTA_PASSWORT_HIER"
proxon_thread_tlv: "IHR_THREAD_TLV_HIER"
```

> **Thread TLV:** Finden Sie in Home Assistant unter *Einstellungen → Thread → Ihr Netzwerk → TLV*.

### 2. T300 vorbereiten

Stellen Sie sicher, dass am T300-Display folgendes eingestellt ist:

- **Modbus-Adresse:** `20`
- **Baudrate:** `19200`
- **Parity:** `EVEN`
- **F17 "Modbus Write Enabled":** `EIN` (sonst funktionieren Schalter und Numbers nicht!)

### 3. Flashen

Über das ESPHome Dashboard oder CLI:

```bash
esphome run proxon-t300.yaml
```

## 📊 Verfügbare Entitäten

Siehe englische Entitäten-Tabellen oben.

## 📋 Modbus-Register-Tabelle

> **Hinweis:** Die "human readable" Adressen in der Tabelle sind 1-basiert. In ESPHome/Modbus-Adressen **immer 1 abziehen**.

### Input-Register (Nur Lesen)

| Tabelle | Modbus | Beschreibung | Kodierung | Status |
|---------|--------|-------------|-----------|--------|
| 12 | 11 | Temp vor Verdampfer | Negativ: -1000, dann ÷10 | ✅ Verifiziert |
| 13 | 12 | Verdampfertemperatur | Negativ: -1000, dann ÷10 | ✅ Verifiziert |
| 14 | 13 | Tank unten | Negativ: -1000, dann ÷10 | ✅ Verifiziert |
| 15 | 14 | Tank mitte | Negativ: -1000, dann ÷10 | ✅ Verifiziert |
| 16 | 15 | Kompressortemperatur | Negativ: -1000, dann ÷10 | ✅ Verifiziert |
| 17 | 16 | Saugleitungstemperatur | Negativ: -1000, dann ÷10 | ✅ Verifiziert |
| 18 | 17 | AUX-Kreistemperatur | Negativ: -1000, dann ÷10 | ❌ Unplausibel (~157°C) |
| 23 | 22 | Zusatzfühler | Negativ, dann ÷10 | ❌ Nicht angeschlossen (0°C) |
| 24 | 23 | Heizelementwert | Negativ, dann ÷10 | ✅ Verifiziert |
| 25 | 24 | Kompressor aktiv | Flag | ✅ Verifiziert |
| 26 | 25 | Zusatzheizung aktiv | Flag | ✅ Verifiziert |
| 27 | 26 | Heizelement läuft | Flag | ✅ Verifiziert |
| 28 | 27 | Lüfter aktiv | Flag | ✅ Verifiziert |
| 29 | 28 | Abtau-Status | Flag | ✅ Verifiziert |
| 39 | 38 | Lüftergeschwindigkeit | Unsigned | ✅ Verifiziert |
| 60 | 59 | Betriebssekunden | Unsigned (0–7199) | ✅ Verifiziert |
| 61 | 60 | 2h-Blöcke | Unsigned | ✅ Verifiziert |

### Holding-Register (Lesen/Schreiben)

| Tabelle | Modbus | Beschreibung | Kodierung | Status |
|---------|--------|-------------|-----------|--------|
| 1 | 0 | Soll-Temperatur | Zehntel — **multiply: 10** | ✅ Verifiziert |
| 2 | 1 | Boost/Heizstab | Unsigned | ✅ Verifiziert |
| 3 | 2 | System-Status | Flag | ✅ Verifiziert |
| 4 | 3 | Heizstab Soll-Temp | Zehntel — **multiply: 10** | ✅ Verifiziert |
| 5 | 4 | Lüfter Stufe 1 | Unsigned | 🔬 Experimentell |
| 6 | 5 | Lüfter Stufe 2 | Unsigned | 🔬 Experimentell |
| 7 | 6 | Sprache | Unsigned (0=DE, 1=EN) | 🔬 Experimentell |
| 10 | 9 | Display Standby | Unsigned (Sekunden) | ✅ Verifiziert |
| 11 | 10 | Solar PV aktiv | Flag | ✅ Verifiziert |
| 12 | 11 | Heizstab-Schwelle | Negativ: -100, dann ÷10 | 🔬 Experimentell |
| 13 | 12 | Heizstab-Exklusivmodus | Flag | 🔬 Experimentell |
| 25 | 24 | Filterwechsel-Zyklus | Unsigned (Tage) | 🔬 Experimentell |
| 26 | 25 | Legionellenfunktion | Flag | ✅ Verifiziert |
| 27 | 26 | Tieftemperatur-Sollwert | Zehntel (÷10) | ❌ Unplausibel (85°C) |
| 28 | 27 | AUX-Modus aktiv | Flag | 🔬 Experimentell |

## 🛠️ Troubleshooting

Siehe englische Troubleshooting-Tabelle oben.

## ⚙️ Technische Details

### Skalierung & Negative Temperaturen

Der T300 speichert Temperaturen mit einer Dezimalstelle als Ganzzahl (×10).  
Negative Werte werden als **Offset** kodiert:

- **"Large"** (z.B. Verdampfer): Wert > 700 → `return (x - 1000.0) * 0.1`
- **"Small"** (z.B. Heizstab-Schwelle): Wert > 70 → `return (x - 100.0) * 0.1`

### `multiply` bei Numbers

ESPHome's `number.modbus_controller` verwendet `multiply` als **DIVISOR** beim Lesen:

```
Angezeigter Wert = Rohwert / multiply
```

Beispiel: Soll-Temperatur 50°C → Register-Rohwert 500 → `multiply: 10` → 500 / 10 = 50°C

## 🏠 Autor

Erstellt von [steuerlexi](https://github.com/steuerlexi) für die Proxon T300 Community.

> ⚠️ **Haftungsausschluss:** Dieses Projekt wird ohne jegliche Gewährleistung bereitgestellt. Die Verwendung erfolgt auf eigene Gefahr. Stellen Sie sicher, dass Sie die Modbus-Verkabelung korrekt durchführen, um Beschädigungen an der Heizung zu vermeiden.
