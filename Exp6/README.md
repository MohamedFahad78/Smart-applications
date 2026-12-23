# Experiment 12 – MQTT Broker Configuration and ESP32 Publish/Subscribe

## Aim
To configure an MQTT broker and establish communication between an ESP32 and Node-RED using the MQTT publish/subscribe protocol.

## Objectives
- Understand MQTT architecture, including broker, publisher and subscriber.
- Establish Wi-Fi connectivity using ESP32.
- Publish sensor data from ESP32 to an MQTT broker.
- Receive sensor data in Node-RED using MQTT IN.
- Control an ESP32 LED remotely using MQTT OUT.

## Software and Tools Required
- Wokwi ESP32 Simulator
- Arduino IDE / Wokwi Code Editor
- Node-RED
- Public MQTT Broker (HiveMQ)

## Components Used
| Component | Purpose |
|---|---|
| ESP32 | Microcontroller |
| Potentiometer | Analog input simulation |
| LED | Output indication |
| Resistor | LED current limiting |
| Node-RED | MQTT monitoring and control |
| HiveMQ Broker | MQTT communication |

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| Potentiometer VCC | 3.3V |
| Potentiometer GND | GND |
| Potentiometer Signal | GPIO 34 |
| LED Anode (through resistor) | GPIO 2 |
| LED Cathode | GND |

## MQTT Configuration

**Broker:** `broker.hivemq.com`  
**Port:** `1883`

### MQTT Topics

| Topic | Direction | Function |
|---|---|---|
| `lab/esp32/analog` | ESP32 → Node-RED | Publishes potentiometer readings |
| `lab/esp32/led/cmd` | Node-RED → ESP32 | Receives LED control commands |

## Procedure

### 1. ESP32 Configuration
- Configured ESP32 Wi-Fi using the Wokwi virtual network.
- Connected ESP32 to the HiveMQ public MQTT broker.
- Configured GPIO 34 as an analog input for the potentiometer.
- Configured GPIO 2 as an LED output.

### 2. MQTT Publishing
- Read analog values from the potentiometer.
- Published the readings to `lab/esp32/analog`.
- Configured a five-second publishing interval.

### 3. Node-RED Integration
- Created an MQTT IN node.
- Connected it to the HiveMQ broker.
- Subscribed to `lab/esp32/analog`.
- Connected the MQTT IN node to a Debug node to display incoming sensor values.

### 4. Remote LED Control
- Created two Inject nodes in Node-RED.
- Configured the first Inject node to send `ON`.
- Configured the second Inject node to send `OFF`.
- Connected both nodes to an MQTT OUT node.
- Configured the output topic as `lab/esp32/led/cmd`.
- Implemented an MQTT callback in ESP32 to process commands and control the LED.

## Output
<img width="1920" height="981" alt="e12 a" src="https://github.com/user-attachments/assets/9369a0ec-e222-4a81-a6af-7bf9fe059b54" />
<img width="1920" height="976" alt="e12b" src="https://github.com/user-attachments/assets/7af3fbb3-f056-4742-9940-08ee5963f889" />
<img width="1920" height="977" alt="e12d" src="https://github.com/user-attachments/assets/5b2a7474-83fd-4839-bd01-05d27b42bfd4" />
<img width="1917" height="973" alt="e12c" src="https://github.com/user-attachments/assets/f78aaed4-e307-48f0-9518-7387ad003e60" />
<img width="1920" height="977" alt="e12e" src="https://github.com/user-attachments/assets/923c6f1a-1215-4140-aa12-6bd11ae503a5" />



## Result
Successfully established MQTT communication between ESP32 and Node-RED using the HiveMQ public broker. Demonstrated real-time analog sensor data publishing, subscription and remote LED control through MQTT.

## Applications
- IoT-based sensor monitoring.
- Remote device control.
- Smart home automation.
- Industrial machine monitoring.
- Wireless data acquisition systems.

## Note
A public MQTT broker is used for educational simulation. It does not provide private or authenticated communication by default. Sensitive information should not be transmitted through this broker.
