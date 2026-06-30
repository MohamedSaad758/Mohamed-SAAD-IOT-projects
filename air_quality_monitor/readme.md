# 🌿 ESP32 Smart Air Quality Monitoring System

## 📖 Project Overview

The **ESP32 Smart Air Quality Monitoring System** is an embedded IoT project designed to monitor indoor environmental conditions in real time. The system measures **air quality**, **temperature**, and **humidity** using a gas sensor and a DHT22 sensor. The collected data is displayed on an **SSD1306 OLED Display**, while visual and audible alarms notify users when poor air quality is detected.

To improve user awareness, the system classifies the air quality into three levels:

- 🟢 GOOD
- 🟡 MODERATE
- 🔴 BAD

When dangerous gas concentrations are detected, a **buzzer** sounds and a **warning LED** turns on, providing immediate alerts.

The project is fully compatible with **PlatformIO** and **Wokwi Simulator**, making it suitable for learning, testing, and demonstration purposes.

---

# ✨ Features

- Real-time air quality monitoring
- Temperature measurement using DHT22
- Humidity measurement using DHT22
- Gas concentration detection
- OLED display for live sensor readings
- Air quality classification (Good / Moderate / Bad)
- LED warning indicator
- Audible buzzer alarm
- Serial Monitor debugging
- PlatformIO support
- Wokwi simulation support
- Modular and easy-to-expand code structure

---

# 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| ESP32 DevKit V1 | 1 |
| DHT22 Temperature & Humidity Sensor | 1 |
| Gas Sensor (Analog) | 1 |
| SSD1306 OLED Display (128×64 I2C) | 1 |
| Piezo Buzzer | 1 |
| Red LED | 1 |
| 220Ω Resistor | 1 |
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

## DHT22 Sensor

| DHT22 Pin | ESP32 Pin |
|------------|-----------|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO4 |

---

## Gas Sensor

| Gas Sensor Pin | ESP32 Pin |
|----------------|-----------|
| VCC | 5V |
| GND | GND |
| Analog Output | GPIO34 |

---

## Buzzer

| Buzzer Pin | ESP32 Pin |
|------------|-----------|
| Positive | GPIO26 |
| Negative | GND |

---

## Warning LED

| LED Pin | ESP32 Pin |
|----------|-----------|
| Anode | GPIO27 (through 220Ω resistor) |
| Cathode | GND |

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
DHT Sensor Library
```

Or add them to your **platformio.ini**:

```ini
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit SSD1306
    adafruit/DHT sensor library
```

---

# 📁 Project Structure

```
ESP32-Air-Quality-Monitor/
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
                +--------------------+
                |      DHT22         |
                | Temperature/Humidity|
                +----------+---------+
                           |
                           |
                           v
                    +-------------+
                    |   ESP32 MCU |
                    +------+------+ 
                           |
      +--------------------+---------------------+
      |                    |                     |
      v                    v                     v
 Gas Sensor          OLED Display          Alarm System
      |                    |              (LED + Buzzer)
      |                    |                     |
      +--------------------+---------------------+
                           |
                           v
                   Air Quality Analysis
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
Initialize DHT22
    │
    ▼
Read Temperature
    │
    ▼
Read Humidity
    │
    ▼
Read Gas Sensor
    │
    ▼
Analyze Air Quality
    │
    ├──────────► GOOD
    │             │
    │             ▼
    │        LED OFF
    │        Buzzer OFF
    │
    ├──────────► MODERATE
    │             │
    │             ▼
    │        LED OFF
    │        Buzzer OFF
    │
    └──────────► BAD
                  │
                  ▼
            LED ON
            Buzzer Alarm
                  │
                  ▼
         Update OLED Display
                  │
                  ▼
      Print Data to Serial Monitor
                  │
                  ▼
             Repeat Forever
```

---

# 🌡 Air Quality Classification

The system determines the air quality based on the analog gas sensor reading.

| Gas Sensor Value | Air Quality | LED | Buzzer |
|------------------|-------------|-----|---------|
| Less than 1000 | 🟢 GOOD | OFF | OFF |
| 1000 – 2499 | 🟡 MODERATE | OFF | OFF |
| 2500 or higher | 🔴 BAD | ON | ON |

---

# 🖥 OLED Display

The OLED updates every two seconds and displays:

```
Air: GOOD

Gas: 845

Temp: 26.3 C

Hum: 48.5 %
```

Example when dangerous gas is detected:

```
Air: BAD

Gas: 3120

Temp: 30.1 C

Hum: 57.8 %
```

---

# 🚨 Alarm System

When poor air quality is detected:

- The warning LED turns ON.
- The buzzer emits an audible alarm.
- The OLED immediately displays **BAD** air quality.
- The Serial Monitor logs the event.

When air quality returns to a safe level:

- LED turns OFF.
- Buzzer stops.
- OLED updates automatically.

---

# 📟 Serial Monitor Output

Example output:

```
Air Quality Monitor Started

Gas: 845 | Air: GOOD | Temp: 25.8 C | Humidity: 45.3%

Gas: 1780 | Air: MODERATE | Temp: 26.4 C | Humidity: 46.8%

Gas: 3050 | Air: BAD | Temp: 28.1 C | Humidity: 52.0%
```

---

# 🧠 Code Structure

The project is organized into two main functions:

## `setup()`

Initializes:

- Serial communication
- DHT22 sensor
- OLED display
- GPIO pins
- Alarm outputs

---

## `loop()`

Continuously:

1. Reads temperature.
2. Reads humidity.
3. Reads gas sensor.
4. Determines air quality level.
5. Controls LED and buzzer.
6. Updates OLED display.
7. Sends data to the Serial Monitor.

---

# 📊 Sensor Data

## DHT22

Measures:

- Ambient temperature (°C)
- Relative humidity (%)

---

## Gas Sensor

Measures:

- Analog gas concentration
- Used to estimate indoor air quality

---

# 🚀 Future Improvements

Possible future enhancements include:

- Wi-Fi connectivity
- MQTT cloud integration
- Mobile application monitoring
- Web dashboard
- Blynk IoT support
- Automatic ventilation control
- Relay-controlled exhaust fan
- Data logging to SD card
- ThingSpeak integration
- Firebase cloud database
- Email notifications
- SMS alerts
- Push notifications
- AQI (Air Quality Index) calculation
- Additional sensors (CO₂, PM2.5, VOC)
- Historical graphs and trends
- Automatic calibration
- Low-power mode for battery operation

---

# 📡 Technologies Used

- C++
- Arduino Framework
- ESP32
- PlatformIO
- Wokwi Simulator
- I2C Communication
- DHT22 Sensor
- SSD1306 OLED Display
- Analog Sensor Interface
- GPIO Programming
- Embedded Systems

---

# 🎯 Learning Objectives

This project demonstrates:

- ESP32 programming
- Sensor integration
- Analog-to-Digital Conversion (ADC)
- Digital sensor communication
- OLED graphics programming
- Environmental monitoring
- Alarm system implementation
- GPIO control
- Modular embedded software design
- PlatformIO development workflow

---

# 📸 Simulation

The project includes:

- `diagram.json`
- `wokwi.toml`

Open the project in **Wokwi Simulator** or **PlatformIO** and start the simulation to observe live sensor readings and alarm behavior.

---

# 👨‍💻 Author

**Mohamed Saad**

Embedded Systems | IoT | ESP32 Developer

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.