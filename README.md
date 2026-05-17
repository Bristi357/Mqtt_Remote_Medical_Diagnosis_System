# MQTT based Remote Medical Diagnosis System

A real-time simulation of a remote medical diagnosis system using the MQTT protocol.

This project demonstrates how MQTT-based publish-subscribe communication can be used in healthcare monitoring systems where multiple patients continuously publish medical data and different specialist doctors receive only relevant information based on topic subscriptions.

The system also includes a modern visual dashboard that graphically represents:

* Patients as MQTT publishers
* Doctors as MQTT subscribers
* MQTT broker as the message router
* Real-time packet/message flow
* Topic-based routing
* Automated diagnosis alerts

---

# Features

## Real-Time MQTT Communication

* Uses MQTT publish-subscribe architecture
* Multiple patient simulators can run simultaneously
* Live data transmission through MQTT broker

## Topic-Based Medical Routing

Different doctors subscribe to different medical topics:

| Doctor            | Receives                   |
| ----------------- | -------------------------- |
| Cardiologist      | Heart Rate, Blood Pressure |
| Psychiatrist      | Mood, Sleep Data           |
| General Physician | Temperature, Fatigue       |

---

## Intelligent Diagnosis Alerts

Doctors only generate alerts when abnormal conditions are detected.

Examples:

* High BP / High Heart Rate → Cardiac Alert
* Anxiety / Low Sleep → Psychiatric Alert
* Fever / Fatigue → General Illness Alert

---

## Modern Interactive Dashboard

* Animated network-style UI
* Real-time patient nodes
* MQTT broker visualization
* Specialist doctor nodes
* Animated MQTT packet flow
* Live alerts and status updates

---

# Tech Stack

## Backend

* Python
* Flask
* Flask-SocketIO
* Paho MQTT

## Frontend

* HTML
* CSS
* JavaScript
* Socket.IO

## Messaging Protocol

* MQTT
* Eclipse Mosquitto Broker

---

# System Architecture

```text
Patient Simulators
        ↓
   MQTT Broker
        ↓
 Flask MQTT Subscriber
        ↓
 Socket.IO Events
        ↓
 Visual Dashboard
```

---

# Project Structure

```text
project/
│
├── app.py
├── patient_simulator.py
│
├── templates/
│   └── index.html
│
└── README.md
```

---

# Installation & Setup

## 1. Install Python Dependencies

```bash
pip install flask paho-mqtt
```

For Python 3.7 users:

```bash
pip install flask-socketio==5.4.1 python-socketio==5.11.0
```

For newer Python versions:

```bash
pip install flask-socketio
```

---

## 2. Install MQTT Broker

Install Eclipse Mosquitto:

[https://mosquitto.org/download/](https://mosquitto.org/download/)

---

## 3. Start MQTT Broker

```bash
mosquitto
```

---

## 4. Start Backend Server

```bash
python app.py
```

---

## 5. Open Dashboard

Visit:

```text
http://127.0.0.1:5000
```

---

## 6. Launch Patient Simulators

Open multiple terminals and run:

```bash
python patient_simulator.py
```

Each running simulator creates a new patient node in the dashboard.

---

# How It Works

## Patients

Each patient simulator continuously publishes:

* Heart Rate
* Blood Pressure
* Mood
* Sleep Duration
* Temperature
* Fatigue Status

---

## MQTT Broker

The broker routes all published messages to subscribed services.

---

## Doctors

Doctors subscribe to topic-specific medical data:

* Cardiologist → Cardiology-related data
* Psychiatrist → Mental health-related data
* General Physician → General health data

Doctors generate alerts only when abnormal values are detected.

---

# Example Workflow

```text
Patient publishes vitals
        ↓
MQTT Broker routes data
        ↓
Relevant doctor receives message
        ↓
Diagnosis alert appears on dashboard
```

---

