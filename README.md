![Proxon T300 ESPHome Integration Banner](banner.svg)

# Proxon T300 → ESPHome (Home Assistant)

[![ESPHome](https://img.shields.io/badge/ESPHome-2026.5%2B-blue)](https://esphome.io)
[![Hardware](https://img.shields.io/badge/Hardware-XIAO%20ESP32--C6%20%2B%20RS485-green)](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/)

Integration einer **Proxon T300 Frischluft-Wärmepumpe** in Home Assistant über ESPHome/Modbus.  
Basierend auf dem Reverse-Engineering von [zathras777/t300](https://github.com/zathras777/t300).

---

## 🎯 Was ist möglich?

| Funktion | Status |
|----------|--------|
| **7 Temperatursensoren** (Tank, Verdampfer, Kompressor, Saugleitung etc.) | ✅ Live |
| **Betriebsstunden** (Sekunden + 2h-Blöcke → Gesamtstunden) | ✅ Live |
| **Lüftergeschwindigkeit** | ✅ Live |
| **Status-Flags** (Kompressor, Heizstab, Lüfter, Abtau) | ✅ Live |
| **Schalter steuern** (Hauptschalter, Boost, PV, Legionellen) | ✅ Schreibbar |
| **Sollwerte setzen** (Temperatur, Standby, Heizstab-Soll) | ✅ Schreibbar |
| **ESP32-Chiptemperatur** + **Verfügbarkeits-Check** | ✅ Template |

> ⚡ Kommunikation läuft über **Thread** (OpenThread) direkt ins Home Assistant Netzwerk — kein WLAN nötig.

---

## 🔧 Hardware-Aufbau

### Benötigte Teile

| Bauteil | Empfehlung |
|---------|------------|
| Mikrocontroller | **Seeed Studio XIAO ESP32-C6** |
| RS485-Transceiver | **Waveshare TTL-zu-RS485** |
| Kabel | Jumperkabel (Dupont), 2-adriges geschirmtes Kabel zur Heizung |

### Verkabelung: XIAO ESP32-C6 ↔ Waveshare RS485

| XIAO Pin | Waveshare Pin | Farbe (Beispiel) | Hinweis |
|----------|--------------|------------------|---------|
| **5V** | **VCC** | Rot | Stromversorgung des Moduls |
| **GND** | **GND** | Schwarz | Gemeinsame Masse |
| **GPIO22** (D5) | **RXD** | Weiß | ESP-**TX** → Modul-**RX** |
| **GPIO23** (D4) | **TXD** | Rot | ESP-**RX** → Modul-**TX** |

> 📝 **Hinweis zu RX/TX:** Die Bezeichnung auf dem Waveshare-Modul bezieht sich auf die **Modul-Seite**. `RXD` bedeutet "Empfangs-Daten" — dort muss die **TX-Leitung** des ESP hineingehen. Wir haben `GPIO22` als `rx_pin` und `GPIO23` als `tx_pin` in der YAML definiert — das entspricht der physischen Verdrahtung.

### Verkabelung: Waveshare ↔ Proxon T300

An der grünen Schraubklemme des Waveshare-Moduls:

| Waveshare | T300 X17 | Hinweis |
|-----------|----------|---------|
| **A+** | **A** | ⚠️ Möglicherweise tauschen (siehe unten) |
| **B-** | **B** | ⚠️ Möglicherweise tauschen (siehe unten) |
| — | **GND (Pin 3)** | **MUSS** mit ESP-GND verbunden werden! |

### Wichtige Hardware-Tricks (gelernt durch Trial-and-Error)

1. **GND verbinden!**  
   ESP-GND → T300-X17-Pin3 (GND). Ohne diesen Bezugspunkt gibt es garantiert Timeouts (`Stop waiting for response`).

2. **A/B tauschen!**  
   RS485-Polarität ist herstellerabhängig. Wenn die blaue TX-LED am Waveshare zwar blinkt, aber im Log Timeouts stehen: A und B an der grünen Klemme einmal gegeneinander tauschen. Bei uns war die funktionierende Kombination: **Waveshare-A → T300-B** und **Waveshare-B → T300-A**.

3. **`register_count: 1`**  
   Der T300 unterstützt kein Multi-Register-Read. Jeder Sensor braucht `register_count: 1`.

---

## 💿 Software

### 1. Vorbereitung

Kopiere [`proxon-t300.yaml`](proxon-t300.yaml) in dein ESPHome-Verzeichnis (z.B. `/config/esphome/`).

Erstelle in deiner `secrets.yaml` folgende Einträge:

```yaml
proxon_api_encryption_key: "DEIN_API_KEY_HIER"
proxon_ota_password: "DEIN_OTA_PASSWORT_HIER"
proxon_thread_tlv: "DEIN_THREAD_TLV_HIER"
```

> **Thread TLV:** Findest du in Home Assistant unter *Einstellungen → Thread → dein Netzwerk → TLV*.

### 2. T300 vorbereiten

Stelle sicher, dass am T300-Display folgendes eingestellt ist:

- **Modbus-Adresse:** `20`
- **Baudrate:** `19200`
- **Parity:** `EVEN`
- **F17 "Modbus Write Enabled":** `EIN` (sonst funktionieren Schalter und Numbers nicht!)

### 3. Flashen

Über das ESPHome Dashboard oder CLI:

```bash
esphome run proxon-t300.yaml
```

---

## 📊 Verfügbare Entitäten

### Sensoren (Input Register)

| Entität | Register | Beschreibung | Einheit |
|---------|----------|--------------|---------|
| `T300 Wassertemperatur Tank Unten` | 13 | Tank unten | °C |
| `T300 Wassertemperatur Tank Mitte` | 14 | Tank mitte (Haupt-Temperatur) | °C |
| `T300 Verdampfertemperatur` | 12 | Verdampfer | °C |
| `T300 Temp Vor Verdampfer` | 11 | Vor dem Verdampfer | °C |
| `T300 Kompressortemperatur` | 15 | Kompressor | °C |
| `T300 Saugleitungstemperatur` | 16 | Saugleitung | °C |
| `T300 Heizelementwert` | 23 | Heizelement-Temperatur | °C |
| `T300 Lüftergeschwindigkeit` | 38 | Lüfterdrehzahl | U/min |
| `T300 Betriebssekunden` | 59 | Sekunden im aktuellen Block | s |
| `T300 Betriebsstunden 2h-Blöcke` | 60 | Anzahl 2-Stunden-Blöcke | ×7200s |
| `T300 Betriebsstunden Gesamt` | — | Template: Blöcke × 7200 + Sekunden | h |
| `T300 ESP32 Chip Temperatur` | — | Interner ESP32-Temperatursensor | °C |

### Binary Sensoren (Status-Flags)

| Entität | Register | Bedeutung |
|---------|----------|-----------|
| `T300 Kompressor Aktiv` | 24 | Kompressor läuft |
| `T300 Zusatzheizung Aktiv` | 25 | Zusatzheizung an |
| `T300 Heizelement Läuft` | 26 | Heizelement aktiv |
| `T300 Lüfter Aktiv` | 27 | Lüfter läuft |
| `T300 Abtau-Status` | 28 | Abtau-Modus aktiv |
| `T300 Online` | — | ESP32 erreichbar |
| `T300 Verfügbar` | — | Modbus-Kommunikation OK |

### Schalter (Holding Register)

| Entität | Register | Funktion |
|---------|----------|----------|
| `T300 Hauptschalter` | 2 | Ein/Aus |
| `T300 Heizstab Boost` | 1 | Sofort-Heizung |
| `T300 PV-Funktion` | 10 | Solar-PV-Modus |
| `T300 Legionellenfunktion` | 25 | Legionellenschutz |

### Einstellwerte (Holding Register)

| Entität | Register | Bereich | Einheit |
|---------|----------|---------|---------|
| `T300 Soll-Temperatur` | 0 | 10–65 | °C |
| `T300 Display Standby` | 9 | 1–300 | s |
| `T300 Heizstab Soll-Temperatur` | 3 | 10–80 | °C |

---

## 📋 Modbus-Register-Tabelle

Quelle: [github.com/zathras777/t300](https://github.com/zathras777/t300)

> **Hinweis:** Die "human readable" Adressen in der Tabelle sind 1-basiert. In ESPHome/Modbus-Adressen **immer 1 abziehen**.

### Input-Register (Read-Only)

| Tabelle | Modbus | Beschreibung | Encoding | Status |
|---------|--------|--------------|----------|--------|
| 12 | 11 | Temp vor Verdampfer | Negativ: -1000, dann ÷10 | ✅ Getestet |
| 13 | 12 | Verdampfertemperatur | Negativ: -1000, dann ÷10 | ✅ Getestet |
| 14 | 13 | Tank unten | Negativ: -1000, dann ÷10 | ✅ Getestet |
| 15 | 14 | Tank mitte | Negativ: -1000, dann ÷10 | ✅ Getestet |
| 16 | 15 | Kompressortemperatur | Negativ: -1000, dann ÷10 | ✅ Getestet |
| 17 | 16 | Saugleitungstemperatur | Negativ: -1000, dann ÷10 | ✅ Getestet |
| 18 | 17 | AUX-Kreistemperatur | Negativ: -1000, dann ÷10 | ❌ Unplausibel (~157°C) |
| 23 | 22 | Zusatzfühler | Negativ, dann ÷10 | ❌ Nicht angeschlossen (0°C) |
| 24 | 23 | Heizelementwert | Negativ, dann ÷10 | ✅ Getestet |
| 25 | 24 | Kompressor aktiv | Flag | ✅ Getestet |
| 26 | 25 | Zusatzheizung aktiv | Flag | ✅ Getestet |
| 27 | 26 | Heizelement läuft | Flag | ✅ Getestet |
| 28 | 27 | Lüfter aktiv | Flag | ✅ Getestet |
| 29 | 28 | Abtau-Status | Flag | ✅ Getestet |
| 39 | 38 | Lüftergeschwindigkeit | Unsigned | ✅ Getestet |
| 60 | 59 | Betriebssekunden | Unsigned (0–7199) | ✅ Getestet |
| 61 | 60 | 2h-Blöcke | Unsigned | ✅ Getestet |

### Holding-Register (Read/Write)

| Tabelle | Modbus | Beschreibung | Encoding | Status |
|---------|--------|--------------|----------|--------|
| 1 | 0 | Soll-Temperatur | Zehntel — **multiply: 10** | ✅ Getestet |
| 2 | 1 | Boost/Heizstab | Unsigned | ✅ Getestet |
| 3 | 2 | System-Status | Flag | ✅ Getestet |
| 4 | 3 | Heizstab Soll-Temp | Zehntel — **multiply: 10** | ✅ Getestet |
| 5 | 4 | Lüfter Stufe 1 | Unsigned | 🔬 Experimentell |
| 6 | 5 | Lüfter Stufe 2 | Unsigned | 🔬 Experimentell |
| 7 | 6 | Sprache | Unsigned (0=DE, 1=EN) | 🔬 Experimentell |
| 10 | 9 | Display Standby | Unsigned (Sekunden) | ✅ Getestet |
| 11 | 10 | Solar PV aktiv | Flag | ✅ Getestet |
| 12 | 11 | Heizstab-Schwelle | Negativ: -100, dann ÷10 | 🔬 Experimentell |
| 13 | 12 | Heizstab-Exklusivmodus | Flag | 🔬 Experimentell |
| 25 | 24 | Filterwechsel-Zyklus | Unsigned (Tage) | 🔬 Experimentell |
| 26 | 25 | Legionellenfunktion | Flag | ✅ Getestet |
| 27 | 26 | Tieftemperatur-Sollwert | Zehntel (÷10) | ❌ Unplausibel (85°C) |
| 28 | 27 | AUX-Modus aktiv | Flag | 🔬 Experimentell |

---

## 🛠️ Troubleshooting

| Symptom | Ursache | Lösung |
|---------|---------|--------|
| `Stop waiting for response` / Timeouts | **GND fehlt** | ESP-GND → T300-X17-Pin3 (GND) verbinden |
| `CRC check failed` | **A/B falsch herum** | A und B an der grünen Klemme tauschen |
| Werte sind `unknown` / `NaN` | `register_count > 1` | Auf `register_count: 1` setzen |
| Negative Temperaturen falsch (z.B. -100°C) | Lambda fehlt | Siehe `lambda` in der Config für negative Temperatur-Korrektur |
| Number zeigt 5000 statt 50°C | `multiply` falsch verstanden | Bei `number.modbus_controller` ist `multiply` ein **DIVISOR** auf Read. `multiply: 10` → Rohwert 500 / 10 = 50°C |
| Schalter reagieren nicht | **F17 ist AUS** | T300-Display → Einstellungen → F17 "Modbus Write Enabled" = **EIN** |
| Wert ist unplausibel (z.B. 157°C) | Sensor/Register existiert nicht | Entität entfernen oder prüfen, ob Hardware vorhanden ist |
| ESPHome compiliert nicht | `device_class: fan` bei binary_sensor | `fan` ist kein gültiger `device_class` für binary_sensor. `running` verwenden. |

---

## ⚙️ Technische Details

### Skalierung & Negative Temperaturen

Der T300 speichert Temperaturen mit einer Dezimalstelle als Ganzzahl (×10).  
Negative Werte werden als **Offset** kodiert:

- **"Large"** (z.B. Verdampfer): Wert > 700 → `return (x - 1000.0) * 0.1`
- **"Small"** (z.B. Heizstab-Schwelle): Wert > 70 → `return (x - 100.0) * 0.1`

### `multiply` bei Numbers

ESPHome's `number.modbus_controller` verwendet `multiply` als **DIVISOR** beim Lesen:

```
Display-Wert = Rohwert / multiply
```

Beispiel: Soll-Temperatur 50°C → Register-Rohwert 500 → `multiply: 10` → 500 / 10 = 50°C

---

## 📝 Changelog

| Version | Datum | Änderungen |
|---------|-------|------------|
| **3.0** | 2026-06-01 | Finale Version: korrigierte Register-Adressen, Glättung (Moving Average), Icons, `device_class`, Template-Sensoren (Betriebsstunden, Verfügbarkeit), entfernt: unplausible Entitäten |
| 2.0 | 2026-05-31 | Hardware-Fixes: GND-Verbindung, A/B-Swap, RX/TX-Pins GPIO22/23 |
| 1.0 | 2026-05-30 | Erste Version basierend auf zathras777/t300 Doku |

---

## 📚 Quellen

- [github.com/zathras777/t300](https://github.com/zathras777/t300) — Modbus-Register-Dokumentation
- [wiki.seeedstudio.com/xiao_esp32c6_getting_started](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/) — XIAO ESP32C6 Pinout
- [esphome.io/components/modbus_controller](https://esphome.io/components/modbus_controller/) — ESPHome Modbus Controller Doku

---

## 🏠 Autor

Erstellt von [alexheckmann](https://github.com/alexheckmann) für die Proxon T300 Community.

> ⚠️ **Haftungsausschluss:** Dieses Projekt wird ohne Gewähr bereitgestellt. Die Verwendung erfolgt auf eigene Gefahr. Stelle sicher, dass du die Modbus-Verkabelung korrekt durchführst, um Beschädigungen an der Heizung zu vermeiden.
