🌱 ESP32-Based Smart Soil Moisture and Rain Monitoring System

📌 Project Overview

The ESP32-Based Smart Soil Moisture and Rain Monitoring System is an IoT-based engineering project developed to monitor soil moisture conditions and detect rainfall.

The system uses an ESP32 microcontroller integrated with soil moisture and rain detection sensors. It indicates different soil moisture levels using three LEDs (Red, Yellow, and Green), provides an audio alert through a buzzer during very high soil moisture conditions, and sends remote notifications through Telegram.

The main objective is to provide an effective soil monitoring solution that can support agricultural monitoring and awareness of potential soil erosion risks.

🎯 Project Objectives

- Monitor soil moisture levels using a soil moisture sensor.
- Detect rainfall using a rain detection sensor.
- Identify different soil moisture conditions.
- Provide visual indications using LED indicators.
- Generate audio alerts using a buzzer during very high soil moisture conditions.
- Send remote monitoring updates through Telegram.
- Explore the application of IoT in smart agriculture and environmental monitoring.

🔧 Components Used

- ESP32 Microcontroller
- Soil Moisture Detection Sensor
- Rain Detection Sensor
- Red LED
- Yellow LED
- Green LED
- Buzzer
- Connecting Wires
- Power Supply

💻 Technologies Used

- ESP32
- Embedded C/C++
- Internet of Things (IoT)
- Wi-Fi Communication
- Telegram Bot API

⚙️ Working Principle

The system uses sensors to monitor soil moisture conditions and detect rainfall. The ESP32 receives the sensor inputs, processes the readings, and controls the output devices according to the programmed conditions.

🌈 Soil Moisture Indication System

The system uses three LEDs to represent different soil moisture conditions.

Soil Condition| Output Indication
Very Wet / High Moisture| 🔴 Red LED + Buzzer
Slightly Moist| 🟡 Yellow LED
Dry Soil| 🟢 Green LED

🌧️ Rainfall Detection

A rain detection sensor is used to identify the presence of rainfall.

When rain falls on the sensor, it detects the rainfall condition and sends the corresponding input to the ESP32 for processing.

This allows the system to monitor rainfall alongside soil moisture conditions.

🔔 Audio Alert System

A buzzer is integrated into the system to provide an audio warning when very high soil moisture conditions are detected.

This makes the monitoring system useful for both visual and audible alerts.

📱 IoT-Based Telegram Notifications

The ESP32 uses Wi-Fi connectivity to communicate with a Telegram bot.

The system sends notifications to provide remote updates about monitored conditions, allowing users to receive information without continuously checking the physical setup.

🔄 System Workflow

1. The soil moisture sensor measures the moisture condition of the soil.
2. The rain detection sensor detects the presence of rainfall.
3. The ESP32 processes the sensor readings.
4. The appropriate LED glows according to the soil moisture condition.
5. When very high soil moisture is detected, the red LED glows and the buzzer produces an audio alert.
6. The ESP32 uses Wi-Fi connectivity to send Telegram notifications.

👩‍💻 My Contribution

This was a team-based engineering project.

My contributions included:

- Building and assembling electronic circuits.
- Working with sensor connections.
- Integrating electronic components with the ESP32 hardware setup.
- Participating in the development of the project prototype.

🚀 Future Improvements

- Develop a real-time soil monitoring dashboard.
- Store historical soil moisture and rainfall data.
- Integrate additional environmental sensors.
- Improve soil erosion risk assessment.
- Develop a dedicated mobile application.
- Add data analysis for better soil condition monitoring.

🏁 Conclusion

This project demonstrates the practical application of embedded systems and IoT technology in soil moisture and rainfall monitoring.

By combining ESP32, sensors, LED indicators, audio alerts, and Telegram notifications, the system provides a smart approach to monitoring soil conditions and supporting agricultural and environmental awareness.

Project Type: Team-Based Engineering Project

Domain: Embedded Systems | Internet of Things (IoT) | Smart Agriculture | Environmental Monitoring
## 📸 Project Photographs

### Hardware Setup
![Hardware Setup](project_hardware_setup.jpg)

### Telegram Alerts
![Telegram Alerts](telegram_alerts.jpg)

### ThingSpeak Dashboard
![ThingSpeak Dashboard](thingspeak_dashboard.jpg)

### Hardware Side View
![Hardware Side View](hardware_setup_side_view.jpg)
