# IoT Smart Home Project - Final Team 25
## ESP32-Based AI-Powered Smart Home System

---

##  Project Overview

This IoT project integrates **ESP32 microcontrollers**, **AI-powered chatbot control**, **cloud services (Supabase)**, and a **mobile Flutter app** to create a fully connected smart home automation system. Users can interact with the system through natural language commands via an AI assistant, while real-time sensor monitoring and device control are handled through MQTT messaging.

---

##  System Architecture

```
┌─────────────────┐      ┌──────────────────┐      ┌────────────────┐
│   ESP32         │──────│    MQTT Broker   │──────│  FastAPI + AI  │
│   (Hardware)     │      │  (Broker.hivemq) │      │   Chatbot API  │
└─────────────────┘      └──────────────────┘      └────────────────┘
       │                            │                         │
       │    MQTT                    │                         │   REST API
       ▼                            ▼                         ▼
┌─────────────┐              ┌─────────────┐             ┌─────────────┐
│   Flutter   │◄────────────►│     Supabase│◄───────────►│  LangChain  │
│   Mobile App│              │  (Database) │              │    Agent API │
└─────────────┘              └─────────────┘             └─────────────┘
```

---

##  Hardware Components

### Sensors & Devices
| Component | Pin | Description | Function |
|-----------|-----|-------------|----------|
| LDR (Photoresistor) | 23 | Light sensor | Controls LED based on ambient light |
| LED (Indicating) | 27 | Status LED | Turns ON when it's DARK, OFF when LIGHT |
| DHT22 Sensor | 4 | Temperature & Humidity | Monitors environmental conditions |
| Gas Sensor | 35 | Gas concentration | Detects gas leaks (>2000 ppm triggers alert) |
| Servo Motor | 14 | Door control | Opens/Closes remotely or via keypad |
| Keypad | Row/Col Pins | Manual override | Password protected door access (PIN: 1306) |

### Communication Protocols
- **MQTT Topic `esp32/sensors/data`** - Sensor readings from ESP32
- **MQTT Topic `esp32/led/control`** - Remote LED control commands
- **MQTT Topic `esp32/door/control`** - Door servo control commands

---

##  Network Configuration

### Supabase Cloud Database
- **URL:** `https://qroeztvhjoydenryhxfl.supabase.co`
- **API Key:** Configure locally; never commit a Supabase secret/service-role key.

**Database Tables:**
| Table | Data Inserted Every | Frequency |
|-------|---------------------|------------|
| `dht22` | Temperature & Humidity | 15 sec |
| `gas-sensor` | Gas reading (PPM) | 15 sec |
| `led` | LED status (ON/OFF) | 15 sec |
| `photoresistor-sensor` | Ambient light value | 15 sec |

### MQTT Broker
- **Server:** `broker.hivemq.com`
- **Port:** 1883

---

##  AI Chatbot Backend (FastAPI + LangChain)

The Python FastAPI server acts as a bridge between user commands and IoT devices through an AI-powered agent.

### Tech Stack
- **Backend Framework:** FastAPI + uvicorn
- **AI Agent:** LangChain with Gemini 2.5 Flash LLM
- **IoT Protocol:** Paho MQTT client
- **Port:** `8884` (localhost)

### Available Tools & Commands
| Tool | Description | Parameters |
|------|-------------|------------|
| `get_sensors_reading()` | Returns latest sensor values | None |
| `turn_led_on()` | Activates the LED | None |
| `turn_led_off()` | Deactivates the LED | None |
| `move_servo(command)` | Controls door servo position | `"OPEN"` or `"CLOSE"` |

### Example User Queries
- "What are the current sensor readings?" → Calls `get_sensors_reading()`
- "Turn on the light" → Calls `turn_led_on()`
- "Open the door" → Calls `move_servo("OPEN")`
- "Is it safe to enter?" → Checks gas + LED status via sensors

---

##  Mobile App (Flutter - TODO)

The Flutter app will provide a mobile interface for IoT control through WebSocket and MQTT integration.

### Planned Features
1. **Dashboard** - Display real-time sensor values (T, H, G, LDR)
2. **Device Controls** - LED toggle, door open/close buttons
3. **MQTT Listener** - Subscribe to `esp32/sensors/data` for live updates
4. **User Authentication** - Secure login before control access
5. **Notification System** - Gas alerts & critical warnings

### Tech Stack (Planned)
- **Dart/Flutter:** Mobile development framework
- **MQTT Client:** Flutter mqtt package for device communication
- **State Management:** `Provider` or `Riverpod`
- **UI Framework:** Material Design 3

---

##  ESP32 Arduino Sketch

### Core Functions
1. **Sensor Reading** - DHT22, Gas sensor, LDR continuously polled
2. **LED Logic** - Automatically turns ON when it's DARK (LDR = HIGH)
3. **Door Control** - Opens on password (1306) or MQTT command
4. **Gas Alert** - Triggers visual LCD alert when gas > 2000 ppm
5. **Manual Override** - Keypad allows manual door/LED control (timeout: 5s)
6. **MQTT Publishing** - Sends sensor data every loop cycle to broker

### Keypad Interface
```
1   2   3   A
4   5   6   B
7   8   9   C
*   0   #   D
```

- Enter `1306` then press `#` → Door opens (OPEN)
- Press `*` at any time → Clear input/clear screen

---

##  Simulation Environment (Wokwi)

The ESP32 simulation is hosted on [Wokwi](https://wokwi.com/), providing a hardware-in-the-loop testing platform:

**Simulation Link:** `https://wokwi.com/p/IOT-final-project-team-25`

In Wokwi you can:
- See real-time sensor values in serial monitor
- Control LED & Door via web interface
- Test MQTT connectivity issues
- Debug Arduino sketch without physical hardware

---

##  System Workflow Diagram

```mermaid
sequenceDiagram
    participant User as User
    participant Chatbot as FastAPI AI Bot
    participant ESP32 as ESP32
    participant MQTT as Broker
    participant App as Flutter App
    
    User->>Chatbot: "Turn on LED"
    Chatbot->>MQTT: publish esp32/led/control { "led": 1 }
    MQTT->>ESP32: callback received
    ESP32-->>ESP32: digitalWrite(LED_PIN, HIGH)
    
    User->>App: View Dashboard
    App->>MQTT: subscribe esp32/sensors/data
    MQTT->>App: JSON payload { "T": 25, "H": 60, ... }
    App-->>User: Display sensor values
    
    User->>Chatbot: "Open door"
    Chatbot->>MQTT: publish esp32/door/control { "door": "OPEN" }
    MQTT->>ESP32: callback received
    ESP32-->>ESP32: doorServo.write(90)
```

---

##  API Reference

### FastAPI Endpoints

| Endpoint | Method | Description | Request/Response |
|----------|--------|-------------|------------------|
| `/chat` | POST | Chat with AI agent | JSON input: `{"text": "..."}`<br>JSON output: `{"reply": "..."}` |

### MQTT Payload Format

#### Sensor Data (from ESP32)
```json
{
  "T": 25,           // Temperature (°C)
  "H": 60,           // Humidity (%)
  "LDR": "DARK",    // Light status
  "LED": 1,          // LED ON/OFF state
  "DOOR": 0,         // Door OPEN/CLOSED state
  "Gas": 1500        // Gas concentration (PPM)
}
```

#### Control Commands (to ESP32)
**LED Control:**
```json
{"led": 1}      // Turn ON
{"led": 0}      // Turn OFF
```

**Door Control:**
```json
{"door": "OPEN"}     // Open door servo to 90°
{"door": "CLOSE"}    // Close door servo to 0°
```

---

##  Development Instructions

### ESP32 Arduino Sketch
1. **Edit Pin Configuration** - Modify `#define` statements for custom PCB
2. **Adjust Sensor Thresholds** - Gas alert at line 209: `gasValue > 2000`
3. **Custom MQTT Topics** - Change topic names in `callback()` function (lines 72, 87)

### FastAPI Backend
1. **Change API Key** - Update Google Gemini key at line 107
2. **Modify Broker Config** - Change broker address/port at lines 10-14
3. **Deploy to Cloud** - Use `uvicorn` with production host/port

### Flutter App (Planned)
```bash
flutter create iot_flutter_app
cd iot_flutter_app
# Add MQTT package:
flutter pub add mqtt flutter_service
# Configure connection in main.dart
```

---

##  Security Considerations

1. **MQTT Client ID** - Dynamic client ID generated on connect (line 116)
2. **Keypad Password** - PIN `1306` protected manually entered password
3. **Supabase Key** - Use restricted API keys with row-level security
4. **Manual Override Timeout** - 5-second timer prevents unauthorized auto-control

---

##  Monitoring & Debugging

### Serial Output Example
```
Temp: 25 Hum: 60 LED: ON Door: CLOSE LDR: DARK Gas: 1500
```

### LCD Display (Gas Alert)
```
!! GAS ALERT !!
Gas: 3200
```

### Wokwi Serial Monitor
View real-time debugging output through Wokwi's built-in serial terminal.

---

##  Future Enhancements

1. **Voice Control** - Speech-to-text integration for natural interactions
2. **Offline Mode** - Local fallback when MQTT unavailable
3. **Push Notifications** - Firebase Cloud Messaging for gas alerts
4. **Energy Metering** - Additional power consumption tracking
5. **Machine Learning** - Predictive sensor analytics with TensorFlow Lite
6. **Dashboard UI** - Custom Flutter dashboard with charts & animations

---

##  References & Resources

- [ESP32 Arduino Library](https://github.com/espressif/esp32)
- [MQTT-Python (Paho)](https://paho.org/wiki/mqtt-implementation)
- [LangChain Documentation](https://python.langchain.com/docs/)
- [Wokwi ESP32 IDE](https://wokwi.com/)
- [Supabase IoT Databases](https://supabase.com/docs)

---

##  License & Credits

**Project:** IoT Smart Home Final Team 25  
**Date:** December 2024  
**Author:** Omar Elrayes  
**Technologies:** ESP32, Arduino, FastAPI, LangChain, Flutter (planned), Supabase, Wokwi

---

##  Support

For technical questions or debugging:
1. Check Wokwi serial monitor for errors
2. Review MQTT broker logs at `broker.hivemq.com`
3. Test each component independently before integration

---

*Built with ❤️ for IoT automation and AI-powered home systems*
