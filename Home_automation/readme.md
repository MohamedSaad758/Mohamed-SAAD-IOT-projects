# 🏠 ESP32 Smart Home Automation System

## 📖 Project Overview

The **ESP32 Smart Home Automation System** is an embedded systems project designed to simulate a basic home automation controller. The system allows users to control two household appliances—a **Light** and a **Fan**—using physical push buttons connected to an ESP32 development board.

The project uses an **SSD1306 OLED Display** to provide real-time status updates, **relay modules** to simulate switching AC loads, **LED indicators** to represent appliance states visually, and the ESP32's **Non-Volatile Storage (NVS)** to save the device states even after power loss or restart.

The project is fully compatible with **PlatformIO** and **Wokwi Simulator**, making it easy to develop, test, and demonstrate without requiring physical hardware.

---

# ✨ Features

- Control two home appliances independently
- Light control using Push Button 1
- Fan control using Push Button 2
- OLED display showing appliance status
- LED indicators for each device
- Relay module simulation
- Automatic state saving using ESP32 NVS (Preferences)
- Automatic restoration of previous states after restart
- Serial Monitor debugging
- Wokwi simulation support
- PlatformIO project structure
- Easy to expand for additional devices

---

# 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| ESP32 DevKit V1 | 1 |
| SSD1306 OLED Display (128×64 I2C) | 1 |
| Relay Module | 2 |
| Push Button | 2 |
| LED | 2 |
| 220Ω Resistor | 2 |
| Jumper Wires | Several |

---

# 🔌 Pin Configuration

## OLED Display (I2C)

| OLED Pin | ESP32 Pin |
|----------|-----------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

---

## Push Buttons

| Button | GPIO | Function |
|---------|------|----------|
| Button 1 | GPIO15 | Toggle Light |
| Button 2 | GPIO4 | Toggle Fan |

---

## Relay Modules

| Relay | GPIO | Controlled Device |
|--------|------|-------------------|
| Relay 1 | GPIO26 | Light |
| Relay 2 | GPIO25 | Fan |

---

## LED Indicators

| LED | GPIO | Indicates |
|-----|------|-----------|
| LED 1 | GPIO27 | Light Status |
| LED 2 | GPIO14 | Fan Status |

---

# 💻 Software Requirements

- Visual Studio Code
- PlatformIO Extension
- Arduino Framework
- Wokwi Simulator (Optional)

---

# 📚 Required Libraries

Install the following libraries:

```
Wire
Preferences
Adafruit GFX Library
Adafruit SSD1306
```

Or add them to **platformio.ini**

```ini
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit SSD1306
```

---

# 📁 Project Structure

```
ESP32-Home-Automation/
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

# ⚙ System Architecture

```
          +----------------------+
          |      Push Buttons    |
          +----------+-----------+
                     |
                     v
              +-------------+
              |   ESP32 MCU |
              +------+------+ 
                     |
      +--------------+--------------+
      |              |              |
      v              v              v
 OLED Display     Relay Modules   LED Indicators
      |              |              |
      |              |              |
 Status Display   Device Control  Visual Feedback
                     |
                     v
               Home Appliances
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
Initialize OLED Display
    │
    ▼
Initialize GPIO Pins
    │
    ▼
Open NVS Storage
    │
    ▼
Load Saved Device States
    │
    ▼
Update Relays & LEDs
    │
    ▼
Display Current Status
    │
    ▼
Wait for Button Press
    │
    ├─────────────► Button 1
    │                  │
    │                  ▼
    │            Toggle Light
    │
    └─────────────► Button 2
                       │
                       ▼
                 Toggle Fan
                       │
                       ▼
                Save New States
                       │
                       ▼
             Update OLED Display
                       │
                       ▼
                Repeat Forever
```

---

# 🧠 Program Logic

The software continuously monitors both push buttons.

### When Button 1 is pressed

- Toggle Light state.
- Turn Relay 1 ON/OFF.
- Turn LED 1 ON/OFF.
- Save the new state in flash memory.
- Update OLED display.
- Print status to Serial Monitor.

---

### When Button 2 is pressed

- Toggle Fan state.
- Turn Relay 2 ON/OFF.
- Turn LED 2 ON/OFF.
- Save the new state in flash memory.
- Update OLED display.
- Print status to Serial Monitor.

---

# 💾 Non-Volatile Storage (NVS)

The project uses the **Preferences** library to permanently store device states inside the ESP32 flash memory.

Stored values:

| Key | Description |
|-----|-------------|
| light | Light ON/OFF state |
| fan | Fan ON/OFF state |

Example:

```
Light = ON

Restart ESP32

↓

Light = ON
```

The device automatically restores its previous state after reboot.

---

# 🖥 OLED Display

The OLED continuously displays:

```
HOME CONTROL

Light: ON

Fan: OFF
```

Whenever a button is pressed, the display updates instantly.

---

# 📟 Serial Monitor Output

Example output:

```
Saved Light State: 0
Saved Fan State: 1

Home Automation Started

Light: ON

States Saved

Fan: OFF

States Saved
```

---

# 🔄 State Persistence

Unlike ordinary embedded projects, this system remembers the previous appliance status after:

- Reset button
- ESP32 reboot
- Power OFF / ON

This feature is achieved using the ESP32's internal flash memory.

---

# 📂 Code Structure

The project is organized into several functions:

### `setup()`

- Initialize Serial communication
- Configure GPIO pins
- Initialize OLED display
- Open Preferences storage
- Restore saved states
- Update outputs

---

### `loop()`

- Monitor button presses
- Toggle appliances
- Save new states
- Refresh OLED display

---

### `updateOutputs()`

Updates:

- Relay outputs
- LED indicators

---

### `saveStates()`

Stores appliance states in ESP32 flash memory.

---

### `updateDisplay()`

Refreshes OLED information.

---

# 🚀 Future Improvements

Possible future enhancements include:

- Wi-Fi remote control
- MQTT integration
- Blynk mobile application
- Web dashboard
- Voice assistant integration
- Google Home support
- Amazon Alexa support
- Automatic scheduling
- RTC timer control
- Temperature-based fan automation
- Motion sensor integration
- Light sensor automation
- Multiple relay channels
- Energy consumption monitoring
- Mobile notifications
- Cloud database logging

---

# 📡 Technologies Used

- C++
- Arduino Framework
- ESP32
- PlatformIO
- Wokwi Simulator
- I2C Communication
- SSD1306 OLED
- GPIO Programming
- Relay Control
- ESP32 Preferences (NVS)
- Embedded Systems

---

# 🎯 Learning Objectives

This project demonstrates:

- ESP32 GPIO programming
- Embedded Systems development
- OLED graphics programming
- Digital input handling
- Relay control
- LED control
- State management
- Non-Volatile Storage (NVS)
- Modular programming
- PlatformIO workflow
- Hardware abstraction
- User interface design

---

# 📸 Simulation

The project includes:

- `diagram.json`
- `wokwi.toml`

Open the project in **Wokwi Simulator** or **PlatformIO** and start the simulation.

---

# 👨‍💻 Author

**Mohamed Saad**

Embedded Systems | IoT | ESP32 Developer

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.