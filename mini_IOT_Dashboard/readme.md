# 🌐 ESP32 Mini IoT Dashboard with Web Server

## 📖 Project Overview

The **ESP32 Mini IoT Dashboard** is a real-time IoT monitoring and control system built using an **ESP32 DevKit**, **DHT22 Temperature & Humidity Sensor**, **Potentiometer**, **SSD1306 OLED Display**, and an **LED**.

The ESP32 connects to a Wi-Fi network and hosts a built-in web server that provides a responsive dashboard accessible from any device connected to the same network. The dashboard displays live environmental data and allows users to remotely adjust the LED brightness using a slider.

At the same time, the OLED display continuously shows sensor readings and LED brightness, providing local monitoring without requiring a web browser.

The project is fully compatible with **PlatformIO** and **Wokwi Simulator**, making it ideal for learning IoT concepts, embedded systems programming, and web-based device control.

---

# ✨ Features

- ESP32 Wi-Fi connectivity
- Built-in HTTP Web Server
- Responsive web dashboard
- Real-time temperature monitoring
- Real-time humidity monitoring
- Potentiometer monitoring
- Remote LED brightness control
- OLED live status display
- Automatic dashboard refresh every 5 seconds
- PWM LED brightness adjustment
- Serial Monitor debugging
- PlatformIO support
- Wokwi simulation support
- Modular and expandable software architecture

---

# 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| ESP32 DevKit V1 | 1 |
| DHT22 Temperature & Humidity Sensor | 1 |
| SSD1306 OLED Display (128×64 I2C) | 1 |
| Slide Potentiometer | 1 |
| LED | 1 |
| 220Ω Resistor | 1 |
| Jumper Wires | Several |

---

# 🔌 Pin Configuration

## DHT22 Sensor

| Pin | ESP32 |
|-----|--------|
| VCC | 3.3V |
| GND | GND |
| DATA | GPIO4 |

---

## Potentiometer

| Pin | ESP32 |
|-----|--------|
| VCC | 3.3V |
| GND | GND |
| SIG | GPIO34 |

---

## OLED Display (I2C)

| Pin | ESP32 |
|-----|--------|
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO21 |
| SCL | GPIO22 |

---

## LED

| Pin | ESP32 |
|-----|--------|
| Anode | GPIO25 (through 220Ω resistor) |
| Cathode | GND |

---

# 💻 Software Requirements

- Visual Studio Code
- PlatformIO Extension
- Arduino Framework
- Wokwi Simulator

---

# 📚 Required Libraries

Install the following libraries:

```
WiFi
WebServer
Wire
Adafruit GFX Library
Adafruit SSD1306
DHT Sensor Library
```

Or add them to **platformio.ini**

```ini
lib_deps =
    adafruit/Adafruit GFX Library
    adafruit/Adafruit SSD1306
    adafruit/DHT sensor library
```

---

# 📁 Project Structure

```
ESP32-Mini-IoT-Dashboard/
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
                   +-------------------+
                   |    DHT22 Sensor   |
                   +---------+---------+
                             |
                             |
                   +---------v---------+
                   |       ESP32       |
                   +---------+---------+
                             |
        +--------------------+----------------------+
        |                    |                      |
        |                    |                      |
        v                    v                      v
 Potentiometer        OLED Display          Wi-Fi Web Server
        |                    |                      |
        |                    |                      |
        +--------------------+----------------------+
                             |
                             v
                       Web Dashboard
                             |
                             v
                    LED Brightness Control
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
Connect to Wi-Fi
     │
     ▼
Start Web Server
     │
     ▼
Read Sensors
     │
     ├────────► Temperature
     │
     ├────────► Humidity
     │
     └────────► Potentiometer
     │
     ▼
Update OLED Display
     │
     ▼
Generate Web Dashboard
     │
     ▼
User Opens Browser
     │
     ▼
Adjust LED Brightness
     │
     ▼
ESP32 Updates PWM Output
     │
     ▼
Refresh Dashboard
     │
     ▼
Repeat Forever
```

---

# 🌐 Web Dashboard

The ESP32 hosts a local web server that can be accessed through the board's IP address.

Example:

```
http://192.168.1.100
```

The dashboard displays:

- Temperature
- Humidity
- Potentiometer value
- LED brightness percentage

It also includes a slider that allows remote adjustment of LED brightness.

---

# 📱 Dashboard Features

The web interface includes:

- Responsive design
- Mobile-friendly layout
- Live sensor values
- LED brightness slider
- Automatic refresh every 5 seconds
- Instant LED control using HTTP requests

Example interface:

```
Mini IoT Dashboard

Temperature: 26.4 °C

Humidity: 48.7 %

Potentiometer: 63 %

LED Brightness: 75 %

-------------------------
|      Slider           |
-------------------------
```

---

# 💡 LED Brightness Control

The LED brightness is controlled using PWM.

Slider Range:

```
0%   → LED OFF

50%  → Medium Brightness

100% → Maximum Brightness
```

Internally:

```
0–100%

↓

Mapped to

0–255 PWM
```

---

# 🌡 Sensor Monitoring

## DHT22

Measures:

- Temperature (°C)
- Relative Humidity (%)

---

## Potentiometer

The analog value is converted into a percentage.

```
Raw ADC (0–4095)

↓

Percentage (0–100%)
```

---

# 🖥 OLED Display

The OLED updates continuously and displays:

```
Temp: 26.5 C

Hum: 48.2%

Pot: 65%

LED: 75%
```

---

# 🌐 HTTP Endpoints

## Root Page

```
GET /
```

Returns the complete dashboard page.

---

## LED Brightness

```
GET /set?value=75
```

Updates LED brightness to 75%.

---

# 📟 Serial Monitor Output

Example:

```
Connecting...

Connected

IP Address:
192.168.1.105

Web Server Started
```

---

# 🧠 Code Structure

## `setup()`

Initializes:

- Serial communication
- GPIO pins
- DHT22 sensor
- OLED display
- Wi-Fi connection
- HTTP server

---

## `loop()`

Continuously:

- Handles incoming web requests
- Reads sensors
- Updates OLED display
- Refreshes displayed information

---

## `createWebPage()`

Generates the HTML dashboard dynamically using current sensor values.

---

## `handleRoot()`

Reads all sensors and sends the generated HTML page to the client.

---

## `handleLED()`

Processes slider requests and adjusts LED brightness using PWM.

---

# 📡 Technologies Used

- C++
- Arduino Framework
- ESP32
- Wi-Fi
- HTTP Web Server
- HTML
- CSS
- JavaScript
- PWM
- ADC
- I2C Communication
- SSD1306 OLED
- DHT22 Sensor
- PlatformIO
- Wokwi Simulator

---

# 🎯 Learning Objectives

This project demonstrates:

- ESP32 Wi-Fi programming
- HTTP server implementation
- Embedded web development
- HTML generation from C++
- Dynamic web interfaces
- Sensor integration
- ADC reading
- PWM control
- OLED graphics programming
- Client-server communication
- IoT dashboard development
- PlatformIO workflow

---

# 🚀 Future Improvements

Possible future enhancements include:

- MQTT integration
- Blynk mobile application
- Firebase database
- ThingSpeak cloud logging
- REST API with JSON responses
- WebSocket real-time updates
- Authentication and login system
- Dark mode dashboard
- Historical charts
- Multiple sensor support
- Relay control
- RGB LED control
- Email alerts
- Push notifications
- OTA firmware updates
- NTP time synchronization
- SD card data logging
- Mobile app integration
- Voice assistant support (Google Home / Alexa)

---

# 📸 Simulation

This project includes:

- `diagram.json`
- `wokwi.toml`

Run the project in **Wokwi Simulator** or **PlatformIO**, connect to the simulated Wi-Fi network, open the displayed IP address in a browser, and interact with the dashboard.

---

# 👨‍💻 Author

**Mohamed Saad**

Embedded Systems | IoT | ESP32 Developer

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project for educational and personal purposes.