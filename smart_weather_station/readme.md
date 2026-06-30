# 🌦️ ESP32 Smart Weather Station

## 📖 Project Overview

The **ESP32 Smart Weather Station** is an embedded systems project that monitors environmental conditions in real time using a **DHT22 Temperature and Humidity Sensor**. The system displays temperature, humidity, and weather status on an **SSD1306 OLED Display** while also sending the same information to the Serial Monitor.

A push button allows the user to switch between **Celsius (°C)** and **Fahrenheit (°F)** temperature units instantly, making the interface more user-friendly.

The project is fully compatible with **PlatformIO** and **Wokwi Simulator**, making it an excellent learning project for embedded systems, sensor integration, and user interface development.

---

# ✨ Features

- Real-time temperature monitoring
- Real-time humidity monitoring
- OLED display for live data
- Temperature unit switching (°C / °F)
- Push-button user interface
- Automatic weather condition classification
- Serial Monitor output
- Simple and modular code structure
- PlatformIO support
- Wokwi simulation support

---

# 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| ESP32 DevKit V1 | 1 |
| DHT22 Temperature & Humidity Sensor | 1 |
| SSD1306 OLED Display (128×64 I2C) | 1 |
| Push Button | 1 |
| Jumper Wires | Several |

---

# 🔌 Pin Configuration

## DHT22 Sensor

| DHT22 Pin | ESP32 Pin |
|------------|-----------|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO4 |

---

## OLED Display (I2C)

| OLED Pin | ESP32 Pin |
|----------|-----------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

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
DHT Sensor Library
```

Or add them to **platformio.ini**:

```ini
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit SSD1306
    adafruit/DHT sensor library
```

---

# 📁 Project Structure

```
ESP32-Smart-Weather-Station/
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
               |      DHT22 Sensor    |
               | Temperature/Humidity |
               +----------+-----------+
                          |
                          |
                          v
                    +-------------+
                    |    ESP32    |
                    +------+------+ 
                           |
        +------------------+------------------+
        |                                     |
        |                                     |
        v                                     v
 OLED Display                         Serial Monitor
        ^
        |
        |
 Push Button
 (°C / °F Switch)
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
Configure Push Button
     │
     ▼
Read Temperature
     │
     ▼
Read Humidity
     │
     ▼
Determine Weather Status
     │
     ▼
Check Button Press
     │
     ├────────► Celsius
     │
     └────────► Fahrenheit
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

# 🌡 Temperature Measurement

The DHT22 sensor provides temperature in both Celsius and Fahrenheit.

### Celsius Mode

```
24.8 °C
```

### Fahrenheit Mode

```
76.6 °F
```

Users can switch between the two units at any time by pressing the push button.

---

# 💧 Humidity Measurement

The DHT22 continuously measures the relative humidity.

Example:

```
Humidity: 48.5%
```

---

# 🌤 Weather Status Classification

The weather status is determined based on the measured humidity.

| Humidity (%) | Status |
|--------------|--------|
| Below 30% | DRY |
| 30% – 60% | OK |
| Above 60% | HUMID |

Examples:

```
Humidity = 22%

Status = DRY
```

```
Humidity = 48%

Status = OK
```

```
Humidity = 74%

Status = HUMID
```

---

# 🖥 OLED Display

The OLED continuously displays:

```
24.8 C

Humidity: 48.5%

Status: OK
```

If Fahrenheit mode is selected:

```
76.6 F

Humidity: 48.5%

Status: OK
```

---

# 🔘 Button Function

The push button toggles the temperature display unit.

| Button Press | Display Mode |
|--------------|--------------|
| First Press | Fahrenheit (°F) |
| Second Press | Celsius (°C) |
| Third Press | Fahrenheit (°F) |
| ... | Repeat |

A software debounce delay is implemented to prevent multiple triggers from a single press.

---

# 📟 Serial Monitor Output

Example:

```
Smart Weather Station Started

Temperature: 24.8 C | Humidity: 48.3% | Status: OK

Button Pressed

Temperature: 76.6 F | Humidity: 48.3% | Status: OK
```

---

# 🧠 Code Structure

The project is organized into two primary functions.

## `setup()`

Responsible for:

- Initializing Serial communication
- Initializing the DHT22 sensor
- Configuring the push button
- Initializing the OLED display

---

## `loop()`

Continuously performs:

1. Reads the push button state
2. Switches between Celsius and Fahrenheit
3. Reads temperature
4. Reads humidity
5. Determines weather status
6. Updates the OLED display
7. Sends data to the Serial Monitor

---

# 📡 Technologies Used

- C++
- Arduino Framework
- ESP32
- DHT22 Sensor
- SSD1306 OLED Display
- I2C Communication
- GPIO Programming
- Embedded Systems
- PlatformIO
- Wokwi Simulator

---

# 🎯 Learning Objectives

This project demonstrates:

- ESP32 programming
- Digital sensor integration
- Temperature and humidity measurement
- OLED graphics programming
- User input handling with push buttons
- Unit conversion (°C ↔ °F)
- Weather condition classification
- Embedded user interface design
- Modular programming
- PlatformIO development workflow

---

# 🚀 Future Improvements

Possible future enhancements include:

- Wi-Fi connectivity
- MQTT cloud integration
- Web dashboard
- Mobile application support
- Blynk integration
- Data logging to SD card
- ThingSpeak cloud storage
- Firebase integration
- Real-Time Clock (RTC)
- Weather history graphs
- OLED menu system
- Automatic brightness control
- Pressure sensor (BMP280/BME280)
- Air quality monitoring
- Rain sensor integration
- Wind speed measurement
- NTP time synchronization
- OTA firmware updates
- Push notifications for extreme weather conditions

---

# 📸 Simulation

This project includes:

- `diagram.json`
- `wokwi.toml`

Run the project in **Wokwi Simulator** or **PlatformIO**. Press the push button to switch between Celsius and Fahrenheit while monitoring the live sensor data on the OLED display and Serial Monitor.

---

# 👨‍💻 Author

**Mohamed Saad**

Embedded Systems | IoT | ESP32 Developer

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.