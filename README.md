# ☀️ Arduino MPPT Solar Charge Controller (Version 3)

An Arduino Nano-based **Maximum Power Point Tracking (MPPT) Solar Charge Controller** designed to charge a 12V lead-acid battery using solar energy.

The project uses an MPPT tracking algorithm, PWM-based power control, battery voltage monitoring, an LCD interface, LED status indicators, and optional ESP8266 Wi-Fi data logging through ThingSpeak.

---

## 📌 Project Overview

This project implements a solar charge controller using an Arduino Nano. It monitors solar panel voltage, solar current, and battery voltage to regulate charging efficiently.

The controller uses a perturb-and-observe-style power tracking algorithm to adjust PWM duty cycle and optimize the power extracted from the solar panel.

### ⚡ Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | Arduino Nano |
| Solar Panel Power | 50W |
| Battery Voltage | 12V |
| Battery Type | Lead-Acid |
| Maximum Charging Current | 5A |
| Maximum Load Current | 10A |
| Solar Panel Open Circuit Voltage | 17–25V |
| PWM Frequency | 50 kHz |
| Display | 20×4 I2C LCD |
| Current Sensor | ACS712 |
| Wi-Fi Module | ESP8266 (optional) |
| Data Logging | ThingSpeak (optional) |

---

## ✨ Features

- MPPT-based solar power tracking.
- Automatic PWM duty-cycle adjustment.
- Four-state battery charging control.
- Solar panel voltage and current monitoring.
- Battery voltage monitoring.
- 20×4 I2C LCD real-time display.
- Battery state-of-charge estimation.
- Three-color LED battery status indication.
- Automatic load control.
- Low Voltage Disconnect (LVD) functionality.
- Optional ESP8266 Wi-Fi connectivity.
- Optional ThingSpeak cloud data logging.

---

## 🔄 Charging Algorithm

The controller operates using four charging states:

| State | Description |
|---|---|
| OFF | Disables MOSFETs when solar power is insufficient. |
| ON | Handles low solar power conditions. |
| BULK | Performs MPPT tracking to maximize solar power. |
| FLOAT | Maintains battery voltage near the float threshold. |

### MPPT Tracking

The controller adjusts PWM duty cycle based on changes in measured solar power.

The algorithm compares the current solar power with the previous measurement and adjusts the PWM increment direction to seek maximum power.

### Default Charging Parameters

| Parameter | Value |
|---|---:|
| Minimum Solar Power | 1W |
| Low Solar Power | 5W |
| Minimum Battery Voltage | 11.0V |
| Maximum Battery Voltage | 14.1V |
| Battery Float Voltage | 13.6V |
| Low Voltage Disconnect | 11.5V |
| Initial PWM | 90% |
| Minimum PWM | 60% |
| Maximum PWM | 100% |

---

## 🔌 Hardware Requirements

1. Arduino Nano
2. 50W Solar Panel
3. 12V Lead-Acid Battery
4. ACS712 Current Sensor
5. Voltage Divider Circuits
6. IR2104 MOSFET Driver
7. Power MOSFETs and associated power components
8. 20×4 I2C LCD Display
9. ESP8266 Wi-Fi Module (optional)
10. Green, Yellow, and Red LEDs
11. Load control circuit
12. Suitable inductors, capacitors, and protection components

---

## 📍 Arduino Pin Configuration

| Arduino Pin | Connection |
|---|---|
| A0 | Solar Panel Voltage Sensor |
| A1 | ACS712 Current Sensor Output |
| A2 | Battery Voltage Sensor |
| A4 | LCD SDA |
| A5 | LCD SCL |
| D2 | ESP8266 TX |
| D3 | ESP8266 RX (through voltage divider) |
| D5 | LCD Backlight Control Button |
| D6 | Load Control |
| D8 | IR2104 MOSFET Driver Shutdown |
| D9 | PWM Output |
| D11 | Green LED |
| D12 | Yellow LED |
| D13 | Red LED |

---

## 📚 Required Arduino Libraries

Install the following libraries through the Arduino IDE Library Manager or their respective repositories:

- **TimerOne** – Hardware Timer1 and PWM control.
- **LiquidCrystal_I2C** – I2C LCD interface.
- **Wire** – I2C communication.
- **SoftwareSerial** – Serial communication with ESP8266.

---

## ⚙️ Installation and Setup

1. Install the Arduino IDE.
2. Install the required libraries.
3. Download or clone this repository.
4. Open the Arduino `.ino` source file.
5. Select **Arduino Nano** from Tools → Board.
6. Select the appropriate processor and COM port.
7. Verify the pin connections and sensor calibration constants.
8. Upload the sketch to the Arduino Nano.
9. Connect the LCD and other hardware modules.
10. Monitor the controller through the LCD or Serial Monitor.

---

## 📡 Optional Wi-Fi Data Logging

The project includes optional ESP8266 connectivity for sending solar panel measurements to ThingSpeak.

To enable data logging, change:

```cpp
#define ENABLE_DATALOGGER 0
```

to:

```cpp
#define ENABLE_DATALOGGER 1
```

Configure your ThingSpeak API key and connect the ESP8266 using the specified serial pins.

The current implementation sends solar panel voltage to ThingSpeak at approximately 16-second intervals.

---

## 🔋 Load Control Modes

The firmware supports two load control algorithms.

### 1. Night Light Mode (Default)

```cpp
#define LOAD_ALGORITHM 0
```

Turns the load ON when solar power is unavailable and battery voltage is above the Low Voltage Disconnect threshold.

### 2. Power Dump Mode

```cpp
#define LOAD_ALGORITHM 1
```

Turns the load ON when solar power is available and battery voltage exceeds the float threshold.

---

## 💡 LED Status Indication

| LED | Condition |
|---|---|
| 🔴 Red | Battery voltage at or below 11.9V |
| 🟢 Green | Battery voltage above 11.9V and up to 14.1V |
| 🟡 Yellow | Battery voltage above 14.1V |

---

## 📟 LCD Monitoring

The 20×4 LCD displays:

- Solar panel voltage (V)
- Solar panel current (A)
- Solar panel power (W)
- Battery voltage (V)
- Charging state
- Battery state-of-charge estimate
- PWM duty cycle
- Load ON/OFF status

---

## ⚠️ Safety Notice

**Important:** This is an experimental electronics project. The original firmware parameters are intended for a 12V lead-acid battery system.

Before connecting a solar panel or battery:

- Verify all voltage divider and current sensor calibration values.
- Use appropriately rated MOSFETs, drivers, inductors, capacitors, and wiring.
- Provide suitable fuses and reverse-polarity protection.
- Verify thermal performance and current limits.
- Implement independent overvoltage, overcurrent, and temperature protection.
- Confirm the charging profile is appropriate for your specific battery.
- Test the circuit with a current-limited power supply before connecting the battery.

The firmware's voltage thresholds and software controls alone do not constitute complete hardware protection. Do not assume the stated 5A or 10A ratings are guaranteed without validating the complete hardware design.

---

## 📖 References

- Original MPPT sample code: http://www.timnolan.com
- Open Green Energy: https://www.opengreenenergy.in
- Original circuit schematic: [Instructables PDF](http://www.instructables.com/files/orig/F9A/LLR8/IAPASVA1/F9ALLR8IAPASVA1.pdf)
- Arduino TimerOne Library: https://github.com/PaulStoffregen/TimerOne
- ThingSpeak: https://thingspeak.com

---

## 👨‍💻 Author

**Debasish Dutta (deba168)**

Project: Arduino MPPT Solar Charge Controller – Version 3

Website: https://www.opengreenenergy.in

---

## 📜 License

Please check the original source-code license and obtain any necessary permissions before redis
