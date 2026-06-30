# 🔐 ESP32 Smart Security System with PIR Motion Sensor

## 📖 Project Overview

The **ESP32 Smart Security System** is an embedded security application designed to detect motion and trigger an alarm when unauthorized movement is detected. The system uses a **PIR (Passive Infrared) Motion Sensor** to detect human movement, an **ESP32 DevKit** as the main controller, a **buzzer** for audible alerts, an **LED** for visual indication, and a **push button** to arm or disarm the system.

When the system is armed, any motion detected by the PIR sensor activates both the LED and the buzzer. When disarmed, all alarms are disabled regardless of motion detection.

The project is fully compatible with **PlatformIO** and **Wokwi Simulator**, making it suitable for learning embedded systems, IoT fundamentals, and security system design.

---

# ✨ Features

- Motion detection using a PIR sensor
- Arm and disarm functionality using a push button
- Audible alarm using a piezo buzzer
- Visual alarm using an LED
- Serial Monitor status messages
- Software debounce for button input
- Simple and modular program structure
- PlatformIO support
- Wokwi simulation support
- Easy to expand with additional sensors or communication modules

---

# 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| ESP32 DevKit V1 | 1 |
| PIR Motion Sensor | 1 |
| Piezo Buzzer | 1 |
| Red LED | 1 |
| Push Button | 1 |
| 220Ω Resistor | 1 |
| Jumper Wires | Several |

---

# 🔌 Pin Configuration

## PIR Motion Sensor

| PIR Pin | ESP32 Pin |
|----------|-----------|
| VCC | 3.3V |
| GND | GND |
| OUT | GPIO13 |

---

## Buzzer

| Buzzer Pin | ESP32 Pin |
|------------|-----------|
| Positive | GPIO26 |
| Negative | GND |

---

## LED Indicator

| LED Pin | ESP32 Pin |
|----------|-----------|
| Anode | GPIO27 (through 220Ω resistor) |
| Cathode | GND |

---

## Push Button

| Button Pin | ESP32 Pin |
|------------|-----------|
| Signal | GPIO15 |
| Other Terminal | GND |

The button uses the ESP32's internal **INPUT_PULLUP** resistor.

---

# 💻 Software Requirements

- Visual Studio Code
- PlatformIO Extension
- Arduino Framework
- Wokwi Simulator (Optional)

---

# 📚 Required Libraries

This project only requires the standard Arduino framework.

No external libraries are needed.

---

# 📁 Project Structure

```
ESP32-Smart-Security-System/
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

# 🏗 System Architecture

```
                 +----------------------+
                 |   PIR Motion Sensor  |
                 +----------+-----------+
                            |
                            |
                            v
                     +--------------+
                     |    ESP32     |
                     +------+-------+
                            |
          +-----------------+-----------------+
          |                                   |
          |                                   |
          v                                   v
     LED Indicator                     Piezo Buzzer
          ^
          |
          |
    Push Button
 (Arm / Disarm)
```

---

# 🔄 System Workflow

```
Power ON
     │
     ▼
Initialize ESP32
     │
     ▼
Configure GPIO Pins
     │
     ▼
Wait for Button Press
     │
     ▼
System Armed?
     │
 ┌───┴─────────────┐
 │                 │
No               Yes
 │                 │
 │          Read PIR Sensor
 │                 │
 │          Motion Detected?
 │                 │
 │        ┌────────┴────────┐
 │        │                 │
 │       No                Yes
 │        │                 │
 │   LED OFF          LED ON
 │   Buzzer OFF       Buzzer ON
 │        │                 │
 └────────┴─────────────────┘
              │
              ▼
        Repeat Forever
```

---

# 🔒 System Operation

## 1. Power On

When powered, the ESP32 initializes:

- PIR sensor
- LED
- Buzzer
- Push button
- Serial Monitor

The Serial Monitor displays:

```
Security System Ready
Press button to ARM/DISARM
```

---

## 2. Arm the System

Press the push button once.

The system status changes to:

```
System ARMED
```

While armed:

- The PIR sensor continuously monitors movement.
- Any detected motion activates the alarm.

---

## 3. Motion Detection

If movement is detected:

- LED turns ON.
- Buzzer generates a 2 kHz alarm tone.
- Serial Monitor displays:

```
Motion Detected!
```

---

## 4. No Motion

If no movement is detected:

- LED remains OFF.
- Buzzer remains OFF.

---

## 5. Disarm the System

Press the push button again.

The system displays:

```
System DISARMED
```

When disarmed:

- Motion detection is ignored.
- LED remains OFF.
- Buzzer remains OFF.

---

# 🚨 Alarm Behavior

When the system is armed and motion is detected:

| Device | Status |
|----------|--------|
| PIR Sensor | Motion Detected |
| LED | ON |
| Buzzer | 2 kHz Tone |
| Serial Monitor | Motion Detected! |

---

# 📟 Serial Monitor Output

Example:

```
Security System Ready

Press button to ARM/DISARM

System ARMED

Motion Detected!

Motion Detected!

System DISARMED
```

---

# 🧠 Code Structure

The project is divided into two primary functions.

## `setup()`

Responsible for:

- Initializing Serial communication
- Configuring GPIO pins
- Enabling internal pull-up resistor
- Displaying startup messages

---

## `loop()`

Continuously performs:

1. Reads button state
2. Arms or disarms the system
3. Reads PIR sensor
4. Controls LED
5. Controls buzzer
6. Sends messages to Serial Monitor

---

# 🔘 Button Logic

The push button toggles between two operating modes.

| Button Press | System State |
|--------------|--------------|
| First Press | Armed |
| Second Press | Disarmed |
| Third Press | Armed |
| Fourth Press | Disarmed |

Software debouncing is implemented using a short delay to prevent multiple detections from a single press.

---

# 📡 PIR Sensor Operation

The PIR sensor detects changes in infrared radiation caused by moving people.

Sensor Output:

| PIR Output | Meaning |
|------------|---------|
| LOW | No Motion |
| HIGH | Motion Detected |

---

# 📊 State Diagram

```
           +----------------+
           |   DISARMED     |
           +-------+--------+
                   |
          Button Press
                   |
                   v
           +----------------+
           |     ARMED      |
           +-------+--------+
                   |
            Motion Detected
                   |
                   v
            Alarm Activated
                   |
          Motion Stops
                   |
                   v
               ARMED
                   |
          Button Press
                   |
                   v
             DISARMED
```

---

# 📡 Technologies Used

- C++
- Arduino Framework
- ESP32
- GPIO Programming
- PIR Motion Sensor
- Digital Input Processing
- Piezo Buzzer
- LED Control
- PlatformIO
- Wokwi Simulator
- Embedded Systems

---

# 🎯 Learning Objectives

This project demonstrates:

- ESP32 GPIO programming
- Digital input handling
- Motion detection using PIR sensors
- Embedded alarm systems
- Button debouncing
- State machine implementation
- Digital output control
- Security system fundamentals
- Modular embedded software design
- PlatformIO development workflow

---

# 🚀 Future Improvements

Possible future enhancements include:

- OLED status display
- Wi-Fi connectivity
- MQTT integration
- Blynk mobile application
- Email alerts
- SMS notifications
- Push notifications
- Camera integration (ESP32-CAM)
- RFID-based arming/disarming
- Keypad password protection
- Fingerprint authentication
- Magnetic door sensors
- Window sensors
- GSM module integration
- Cloud event logging
- Mobile dashboard
- Battery backup system
- Multiple PIR sensors
- Siren relay module
- Real-Time Clock (RTC) event logging

---

# 📸 Simulation

This project includes:

- `diagram.json`
- `wokwi.toml`

Run the project using **Wokwi Simulator** or **PlatformIO**. Press the button to arm or disarm the system, then trigger the PIR sensor in the simulator to observe the LED, buzzer, and Serial Monitor responses.

---

# 👨‍💻 Author

**Mohamed Saad**

Embedded Systems | IoT | ESP32 Developer

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.