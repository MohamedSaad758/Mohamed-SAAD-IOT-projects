# ⏰ Smart Alarm Clock using ESP32, RTC DS1307 and OLED Display

## 📌 Project Overview

This project is a **Smart Digital Alarm Clock** built using an **ESP32 DevKit**, **DS1307 Real-Time Clock (RTC)**, **SSD1306 OLED Display**, and a **Piezo Buzzer**.

The system continuously displays the current time and date, allows users to configure an alarm using physical push buttons, supports a snooze function, and can permanently stop the alarm with a long button press.

The project is fully compatible with **PlatformIO** and **Wokwi Simulator**, making it easy to test without physical hardware.

---

# Features

- Real-Time Clock using DS1307
- OLED display for time, date, and alarm information
- Alarm setting interface
- Adjustable alarm hour and minute
- Continuous buzzer alarm
- Snooze function (+1 minute)
- Long press to stop alarm permanently
- User-friendly button controls
- Serial Monitor debugging messages
- Wokwi simulation support
- PlatformIO project structure

---

# Hardware Components

| Component | Quantity |
|-----------|----------|
| ESP32 DevKit V1 | 1 |
| DS1307 RTC Module | 1 |
| SSD1306 OLED Display (128x64 I2C) | 1 |
| Piezo Buzzer | 1 |
| Push Buttons | 3 |
| Jumper Wires | Several |

---

# Pin Configuration

## OLED Display

| OLED Pin | ESP32 Pin |
|----------|-----------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

---

## RTC DS1307

| RTC Pin | ESP32 Pin |
|---------|-----------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

---

## Buzzer

| Buzzer Pin | ESP32 Pin |
|------------|-----------|
| Positive | GPIO25 |
| Negative | GND |

---

## Push Buttons

| Button | ESP32 Pin | Function |
|---------|-----------|----------|
| SET | GPIO15 | Enter/Exit setting mode, Snooze, Stop alarm |
| UP | GPIO4 | Increase selected value |
| NEXT | GPIO16 | Switch field / Save alarm |

---

# Software Requirements

- PlatformIO
- Visual Studio Code
- Arduino Framework
- Wokwi Simulator (Optional)

---

# Required Libraries

Install the following libraries:

```
Adafruit GFX Library
Adafruit SSD1306
RTClib
Wire
```

Or add them inside **platformio.ini**

```ini
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit SSD1306
    adafruit/RTClib
```

---

# Project Structure

```
Smart-Alarm-Clock/
│
├── src/
│   └── main.cpp
│
├── diagram.json
│
├── wokwi.toml
│
├── platformio.ini
│
└── README.md
```

---

# System Workflow

```
Start
   │
   ▼
Initialize ESP32
   │
   ▼
Initialize OLED
   │
   ▼
Initialize RTC
   │
   ▼
Read Current Time
   │
   ▼
Display Time & Date
   │
   ▼
Check Buttons
   │
   ├──────────────► Alarm Setting Mode
   │
   ▼
Compare Current Time with Alarm
   │
   ├────────► Match?
   │             │
   │             ▼
   │       Activate Alarm
   │             │
   │             ▼
   │      User Presses SET
   │             │
   │     ┌───────┴────────┐
   │     ▼                ▼
Short Press        Long Press
   │                  │
Snooze           Stop Alarm
   │                  │
   └──────────────┬───┘
                  ▼
            Continue Loop
```

---

# Alarm Setting Procedure

1. Press **SET** to enter alarm setting mode.
2. The hour field becomes editable.
3. Press **UP** to increase the hour.
4. Press **NEXT** to move to the minute field.
5. Press **UP** to increase the minute.
6. Press **NEXT** again to save the alarm.
7. The system returns to normal clock mode.

---

# Alarm Behavior

When the current time matches the stored alarm time:

- The buzzer starts ringing continuously.
- "Alarm Started" is printed to the Serial Monitor.

Two user actions are available:

### Short Press (SET)

- Stops the buzzer.
- Adds **1 minute** to the alarm.
- Activates Snooze mode.

Example:

```
Alarm: 07:30

↓

Short Press

↓

New Alarm: 07:31
```

---

### Long Press (SET for 3 Seconds)

- Stops the buzzer.
- Disables the current alarm.
- Prints

```
Alarm Stopped
```

to the Serial Monitor.

---

# OLED Display

## Normal Mode

The OLED displays:

```
08:45:16

30/06/2026

Alarm: 07:30
```

---

## Alarm Setting Mode

```
SET ALARM

Hour: 07

Minute: 30

Editing Hour
```

or

```
Editing Minute
```

---

# Serial Monitor Output

Examples:

```
Smart Clock Started

Alarm Saved

Alarm Started

Alarm Snoozed To 07:31

Alarm Stopped
```

---

# Wokwi Simulation

This project includes:

- diagram.json
- wokwi.toml

Simply open the project in Wokwi and start the simulation.

---

# Code Explanation

The software consists of several main sections:

- Hardware initialization
- OLED initialization
- RTC initialization
- Button handling
- Alarm setting logic
- Alarm comparison
- Buzzer control
- Snooze function
- Long press detection
- OLED display update

The main loop continuously:

1. Reads the current RTC time.
2. Updates the OLED display.
3. Checks button inputs.
4. Handles alarm configuration.
5. Compares current time with alarm time.
6. Activates or stops the buzzer.

---

# Future Improvements

Possible future enhancements include:

- Multiple alarms
- Alarm repeat by weekdays
- Temperature and humidity monitoring
- Wi-Fi time synchronization (NTP)
- Mobile app control
- MQTT integration
- EEPROM/Flash memory alarm storage
- Touch buttons
- Melody alarm instead of a fixed tone
- Battery level indicator
- Automatic brightness adjustment
- Web configuration page

---

# Technologies Used

- C++
- Arduino Framework
- ESP32
- PlatformIO
- Wokwi Simulator
- I2C Communication
- RTC DS1307
- SSD1306 OLED
- Embedded Systems

---

# Learning Objectives

This project demonstrates:

- Embedded Systems Programming
- ESP32 GPIO Programming
- I2C Communication
- Real-Time Clock Integration
- OLED Graphics Programming
- User Interface Design
- Button Debouncing
- State Machine Programming
- Alarm Logic Design
- PlatformIO Development

---

# Author

**Mohamed Saad**

Embedded Systems & IoT Developer

---

# License

This project is released under the MIT License.

You are free to use, modify, and distribute this project for educational and personal purposes.