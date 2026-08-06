# AI Vehicle Copilot

> **An AI-powered Driver Assistance and Vehicle Safety Monitoring System that combines Computer Vision, Artificial Intelligence, IoT, and Embedded Systems to improve road safety through real-time driver monitoring, vehicle health diagnostics, and multilingual voice alerts.**

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Landmarks-orange)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow-Lite-FF6F00?logo=tensorflow)
![ESP32](https://img.shields.io/badge/ESP32-IoT-red)
![Flask](https://img.shields.io/badge/Flask-Web%20Application-black?logo=flask)
![Blynk](https://img.shields.io/badge/Blynk-IoT-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

---

# Overview

Road accidents caused by driver fatigue and unnoticed vehicle faults remain one of the leading causes of road fatalities worldwide.

**AI Vehicle Copilot** is an intelligent driver assistance system that integrates **Artificial Intelligence, Computer Vision, IoT, and Embedded Systems** into a unified platform for monitoring both the driver's condition and vehicle health in real time.

The system continuously analyzes the driver's facial movements using AI-based computer vision while simultaneously monitoring vehicle sensor data through an ESP32 microcontroller. Whenever an unsafe condition is detected, the application immediately generates multilingual voice alerts, updates a live Blynk IoT dashboard, and provides real-time notifications.

This project demonstrates the practical application of Edge AI, Computer Vision, Embedded Systems, IoT, and Real-Time Data Processing in intelligent transportation systems.

---

# Key Features

- AI-Based Driver Drowsiness Detection
- Real-Time Yawning Detection
- Engine Temperature Monitoring
- Gas Leak Detection
- Alcohol Detection
- Rain Detection
- Obstacle Detection
- Seat Belt Monitoring
- ESP32 Wi-Fi Communication
- Live Blynk IoT Dashboard
- Multilingual Voice Alerts
- Real-Time Fault Detection
- Modular and Scalable Software Architecture

---

# System Architecture

```text
                           AI Vehicle Copilot

                     +-------------------------+
                     |      USB Camera         |
                     +-----------+-------------+
                                 |
                                 v
                    +---------------------------+
                    | OpenCV + MediaPipe        |
                    | Face & Eye Detection      |
                    +------------+--------------+
                                 |
                                 v
                    +---------------------------+
                    | AI Detection Engine       |
                    | Drowsiness & Yawning      |
                    +------------+--------------+
                                 |
               +-----------------+------------------+
               |                                    |
               v                                    v
      +-------------------+              +----------------------+
      | Voice Alert       |              | Flask Dashboard      |
      +-------------------+              +----------+-----------+
                                                    |
                                                    v
                                          +----------------------+
                                          | Blynk IoT Cloud      |
                                          +----------+-----------+
                                                     ^
                                                     |
                                          +----------+-----------+
                                          | ESP32 Controller     |
                                          +----------+-----------+
                                                     |
                                          Vehicle Sensor Data
```

---

# Project Workflow

```text
USB Camera
      │
      ▼
Face Detection
      │
      ▼
Facial Landmark Detection
      │
      ▼
Eye & Mouth Analysis
      │
      ▼
AI Decision Engine
      │
      ├── Voice Alerts
      ├── Dashboard Updates
      └── Warning Notifications

ESP32
      │
      ▼
Vehicle Sensor Data
      │
      ▼
Python Application
      │
      ▼
Real-Time Monitoring
```

---

# Features

## Driver Monitoring

- Driver Drowsiness Detection
- Yawning Detection
- Continuous Face Monitoring
- AI-Based Facial Landmark Analysis

## Vehicle Monitoring

- Engine Temperature Monitoring
- Gas Leak Detection
- Alcohol Detection
- Rain Detection
- Obstacle Detection
- Seat Belt Monitoring

## Alert System

- Real-Time Voice Alerts
- Dashboard Notifications
- ESP32 Wi-Fi Communication
- Live Fault Monitoring

## Supported Languages

- English
- Hindi
- Tamil
- Spanish
- German
- French

Voice alerts automatically adapt based on the selected language.

---

# AI Processing Pipeline

```text
Video Capture
      │
      ▼
Face Detection
      │
      ▼
Facial Landmark Extraction
      │
      ▼
Eye Aspect Ratio Analysis
      │
      ▼
Yawning Detection
      │
      ▼
Decision Engine
      │
      ▼
Alert Generation
```

---

# Technology Stack

## Programming Languages

- Python
- C++ (Arduino)

## Artificial Intelligence & Computer Vision

- OpenCV
- MediaPipe
- TensorFlow Lite

## Backend

- Flask

## IoT & Embedded Systems

- ESP32
- Arduino IDE
- Blynk IoT

## Python Libraries

- OpenCV
- NumPy
- Flask
- pySerial
- gTTS
- playsound

---

# Repository Structure

```text
AI-Vehicle-Copilot/
│
├── app.py
├── detect_fault.py
├── voice.py
├── requirements.txt
├── README.md
│
├── Arduino/
├── model/
├── static/
└── templates/
```

---

# Installation

## Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Vehicle-Copilot.git
```

## Navigate to the Project Directory

```bash
cd AI-Vehicle-Copilot
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Configure ESP32

1. Open the Arduino project.
2. Select the ESP32 board.
3. Configure your Wi-Fi credentials.
4. Update the Blynk Authentication Token.
5. Upload the firmware.

## Run the Application

```bash
python app.py
```

Open your browser:

```
http://localhost:5000
```

---

# How It Works

1. ESP32 continuously collects data from connected vehicle sensors.
2. Sensor values are transmitted to the Python application through Wi-Fi.
3. The USB camera captures the driver's face in real time.
4. OpenCV and MediaPipe extract facial landmarks.
5. AI algorithms analyze eye and mouth movements to detect drowsiness and yawning.
6. Vehicle sensor data is monitored simultaneously.
7. If an abnormal condition is detected:
   - Voice alerts are generated.
   - Dashboard notifications are updated.
   - Warning messages are displayed.
8. Once the issue is resolved, the system resumes normal monitoring.

---

# Fault Detection

| Fault | Detection Method |
|---------|------------------|
| Driver Drowsiness | Computer Vision |
| Yawning | Computer Vision |
| Engine Overheating | Temperature Sensor |
| Seat Belt Status | Digital Sensor |

---

# Dashboard

The Flask application and Blynk IoT dashboard provide:

- Live Driver Status
- Vehicle Health Monitoring
- Sensor Readings
- Fault Notifications
- Alert History
- System Status
- Real-Time Monitoring

---

# Skills Demonstrated

This project demonstrates practical experience in:

- Artificial Intelligence
- Computer Vision
- Edge AI
- Embedded Systems
- Internet of Things (IoT)
- Sensor Fusion
- Python Development
- ESP32 Programming
- Flask Web Development
- Real-Time Systems
- Serial & Wi-Fi Communication
- Hardware–Software Integration
- Modular Software Architecture

---

# Applications

- Advanced Driver Assistance Systems (ADAS)
- Smart Vehicles
- Fleet Management
- Driver Health Monitoring
- Intelligent Transportation Systems
- Commercial Vehicle Safety
- Road Accident Prevention
- Automotive Research

---

# Future Enhancements

- GPS-Based Vehicle Tracking
- Cloud Database Integration
- Android & iOS Mobile Application
- Driver Face Recognition
- Automatic Emergency Calling
- Predictive Vehicle Maintenance
- MQTT Cloud Integration
- AI-Based Driver Behavior Analytics

---

# Contributing

Contributions are welcome.

1. Fork this repository.
2. Create a feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

---

# License

This project is licensed under the MIT License.

---

# Author

**Amitabh M S V**

Electronics and Communication Engineering

**Areas of Interest**

- Artificial Intelligence
- Computer Vision
- Embedded Systems
- Internet of Things
- Edge AI
- Intelligent Transportation Systems

---

If you found this project useful, consider giving the repository a star.
