# 📏 ESP32 Smart Distance Monitoring System

## 📖 Project Overview

The **ESP32 Smart Distance Monitoring System** is an embedded systems project that measures the distance between the sensor and nearby objects using an **HC-SR04 Ultrasonic Sensor**. The measured distance is displayed on an **SSD1306 OLED Display** while an **LED** and a **Piezo Buzzer** provide visual and audible alerts whenever an object is detected within a predefined safety distance.

A push button allows the user to **enable or disable** the monitoring system at any time. When the system is disabled, all alarms are turned off and the OLED displays a **SYSTEM OFF** message.

The project is fully compatible with **PlatformIO** and **Wokwi Simulator**, making it ideal for learning embedded systems, sensor interfacing, distance measurement, and alarm system implementation.

---

# ✨ Features

- Real-time distance measurement
- HC-SR04 ultrasonic sensor integration
- OLED display for live distance readings
- LED warning indicator
- Audible buzzer alarm
- Enable/Disable system using a push button
- Serial Monitor debugging
- Simple and modular software architecture
- PlatformIO support
- Wokwi simulation support
- Easy to expand with additional sensors or IoT connectivity

---

# 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| ESP32 DevKit V1 | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| SSD1306 OLED Display (128×64 I2C) | 1 |
| Piezo Buzzer | 1 |
| Red LED | 1 |
| Push Button | 1 |
| 220Ω Resistor | 1 |
| Jumper Wires | Several |

---

# 🔌 Pin Configuration

## HC-SR04 Ultrasonic Sensor

| Sensor Pin | ESP32 Pin |
|------------|-----------|
| VCC | 5V |
| GND | GND |
| TRIG | GPIO5 |
| ECHO | GPIO18 |

---

## OLED Display (I2C)

| OLED Pin | ESP32 Pin |
|----------|-----------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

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

Install the following libraries:

```
Wire
Adafruit GFX Library
Adafruit SSD1306
```

Or add them to **platformio.ini**:

```ini
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit SSD1306
```

---

# 📁 Project Structure

```
ESP32-Smart-Distance-Monitor/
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
                 | HC-SR04 Ultrasonic   |
                 |      Sensor          |
                 +----------+-----------+
                            |
                            |
                            v
                     +--------------+
                     |    ESP32     |
                     +------+-------+
                            |
          +-----------------+------------------+
          |                 |                  |
          |                 |                  |
          v                 v                  v
    OLED Display      LED Indicator      Piezo Buzzer
          ^
          |
          |
    Push Button
 (Enable / Disable)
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
Initialize OLED
     │
     ▼
Configure GPIO Pins
     │
     ▼
Wait for Button Press
     │
     ▼
System Enabled?
     │
 ┌───┴─────────────┐
 │                 │
No               Yes
 │                 │
 │         Display SYSTEM OFF
 │                 │
 │          Read HC-SR04 Sensor
 │                 │
 │         Calculate Distance
 │                 │
 │      Distance < 20 cm ?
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
       Update OLED Display
              │
              ▼
      Print to Serial Monitor
              │
              ▼
         Repeat Forever
```

---

# 📏 Distance Measurement

The HC-SR04 sensor measures the distance by transmitting an ultrasonic pulse and calculating the time required for the echo to return.

Distance is calculated using the following formula:

```
Distance (cm) = Duration × 0.034 / 2
```

Where:

- **Duration** = Echo pulse time (µs)
- **0.034 cm/µs** = Speed of sound
- Division by **2** accounts for the round-trip travel time.

---

# 🚨 Alarm Logic

The system continuously compares the measured distance with a predefined threshold.

| Distance | System Status | LED | Buzzer |
|----------|---------------|-----|---------|
| ≥ 20 cm | Area Clear | OFF | OFF |
| < 20 cm | Object Nearby | ON | ON |

---

# 🔘 System Enable / Disable

The push button toggles the monitoring system.

| Button Press | System State |
|--------------|--------------|
| First Press | OFF |
| Second Press | ON |
| Third Press | OFF |
| Fourth Press | ON |

When the system is disabled:

- Distance measurements stop.
- LED turns OFF.
- Buzzer turns OFF.
- OLED displays **SYSTEM OFF**.

---

# 🖥 OLED Display

### Normal Operation

```
18.6 cm

Object Nearby!
```

or

```
56.3 cm

Area Clear
```

---

### System Disabled

```
SYSTEM

OFF
```

---

# 📟 Serial Monitor Output

Example:

```
Distance Logger Started

Distance: 54.2 cm

Distance: 32.5 cm

Distance: 15.8 cm

System: OFF

System: ON
```

---

# 🧠 Code Structure

The project is divided into two primary functions.

## `setup()`

Responsible for:

- Initializing Serial communication
- Configuring GPIO pins
- Initializing the OLED display
- Displaying startup messages

---

## `loop()`

Continuously performs:

1. Reads the push button state
2. Enables or disables the system
3. Measures the distance
4. Calculates object distance
5. Controls LED and buzzer
6. Updates the OLED display
7. Sends distance readings to the Serial Monitor

---

# 📡 Technologies Used

- C++
- Arduino Framework
- ESP32
- HC-SR04 Ultrasonic Sensor
- SSD1306 OLED Display
- I2C Communication
- GPIO Programming
- Distance Measurement
- Embedded Systems
- PlatformIO
- Wokwi Simulator

---

# 🎯 Learning Objectives

This project demonstrates:

- ESP32 programming
- Ultrasonic distance measurement
- GPIO input and output handling
- OLED graphics programming
- Alarm system implementation
- Push-button state control
- Real-time monitoring
- Embedded user interface design
- Modular programming
- PlatformIO development workflow

---

# 🚀 Future Improvements

Possible future enhancements include:

- Wi-Fi connectivity
- MQTT integration
- Mobile application support
- Web dashboard
- OLED menu system
- Adjustable alarm distance threshold
- Multiple ultrasonic sensors
- Servo motor integration for automatic scanning
- Data logging to SD card
- Firebase or ThingSpeak cloud storage
- Email or SMS notifications
- Camera integration (ESP32-CAM)
- RGB LED status indication
- Battery level monitoring
- Voice alerts
- Real-Time Clock (RTC) event logging
- OTA firmware updates

---

# 📸 Simulation

This project includes:

- `diagram.json`
- `wokwi.toml`

Run the project using **Wokwi Simulator** or **PlatformIO**. Adjust the distance of the virtual object in the HC-SR04 simulator to observe real-time distance updates, LED and buzzer activation, and OLED status messages. Use the push button to enable or disable the monitoring system.

---

# 👨‍💻 Author

**Mohamed Saad**

Embedded Systems | IoT | ESP32 Developer

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.