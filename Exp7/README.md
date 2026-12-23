# Experiment 13 – Node-RED Integration with MQTT

## Aim
To build a Node-RED flow that receives MQTT data, processes it and displays live sensor values through a browser-based dashboard.

## Learning Objectives
- Use MQTT input nodes.
- Process messages using a Function node.
- Display sensor readings using Dashboard Gauge and Chart widgets.
- Deploy and test a reusable Node-RED flow.

## Software and Tools Required
- Wokwi ESP32 Simulator
- Node-RED
- HiveMQ Public MQTT Broker
- Node-RED Dashboard (`node-red-dashboard`)
- Web Browser

## Components Used

| Component | Purpose |
|---|---|
| ESP32 | Microcontroller |
| Potentiometer | Analog input simulation |
| MQTT Broker | Message communication |
| Node-RED | Data processing and visualization |
| Dashboard Gauge | Displays current sensor value |
| Dashboard Chart | Displays sensor value trends |

## MQTT Configuration

**Broker:** `broker.hivemq.com`  
**Port:** `1883`

**MQTT Topic:**
```text
lab/esp32/analog
```

## Procedure

### 1. MQTT Input Configuration
- Started Node-RED and opened the flow editor.
- Configured an MQTT IN node with the HiveMQ broker.
- Subscribed to the topic `lab/esp32/analog`.
- Connected the MQTT IN node to a Function node.

### 2. Function Node Configuration

The Function node processes incoming MQTT messages.

**Program:**
```javascript
// Convert numeric MQTT payload
let v = Number(msg.payload);

if (Number.isNaN(v)) {
    return null;
}

// Add value and timestamp
msg.payload = {
    value: v,
    timestamp: new Date().toISOString()
};

return msg;
```

**Function:**
- Converts the incoming payload into a numerical value.
- Rejects invalid sensor readings.
- Adds a timestamp to each reading.
- Forwards the processed message to the next node.

### 3. Change Node Configuration

The Change node extracts the numerical value from the processed message.

**Configuration:**

| Property | Value |
|---|---|
| Action | Set |
| Property | `msg.payload` |
| Value | `payload.value` |
| Value Type | `msg` |

This converts the processed object back into a numerical payload suitable for dashboard widgets.

### 4. Dashboard Configuration

Installed the `node-red-dashboard` package and created a dashboard tab named **Smart Applications**.

Created a group named **Sensor Monitoring**.

#### Gauge Configuration

| Parameter | Value |
|---|---|
| Widget | Gauge |
| Label | Potentiometer |
| Units | ADC |
| Minimum | 0 |
| Maximum | 4095 |

The Gauge displays the current potentiometer reading in real time.

#### Chart Configuration

| Parameter | Value |
|---|---|
| Widget | Chart |
| Label | Potentiometer Trend |
| Chart Type | Line Chart |
| X-axis | Last 5 minutes |
| Y-axis Minimum | 0 |
| Y-axis Maximum | 4095 |

The Chart displays the variation in potentiometer readings over time.

## Node-RED Flow Structure

```text
MQTT IN
   |
   v
FUNCTION
   |
   |---------------------> DEBUG
   |
   v
CHANGE NODE
   |
   |---------------------> GAUGE
   |
   |---------------------> CHART
```

## Working Principle

1. The ESP32 reads the analog value from the potentiometer.
2. The sensor reading is published to the MQTT broker.
3. Node-RED receives the message through the MQTT IN node.
4. The Function node converts and processes the incoming data.
5. The Change node extracts the numerical value.
6. The Gauge displays the current reading.
7. The Chart plots the changing readings over time.

## Output
<img width="1920" height="972" alt="1" src="https://github.com/user-attachments/assets/a5f1333a-69bb-40eb-b959-8bd044e736c6" />
<img width="1920" height="973" alt="2" src="https://github.com/user-attachments/assets/28359245-413d-4c5a-87a7-e4aefbbe56f9" />
<img width="1920" height="982" alt="3" src="https://github.com/user-attachments/assets/a2ec7552-da09-4d4f-a95c-e2bfc887e726" />



## Result
Successfully developed a Node-RED flow for MQTT-based sensor monitoring. Incoming ESP32 potentiometer data was processed using a Function node and visualized through a live Gauge and Chart dashboard.

## Applications
- Industrial IoT monitoring.
- Smart factory automation.
- Real-time sensor monitoring.
- Machine condition monitoring.
- Remote data visualization.

## Conclusion
Node-RED provides a low-code platform for receiving, processing and visualizing MQTT sensor data. The experiment demonstrates the integration of an ESP32 with a real-time IoT monitoring dashboard.

## Note
The demonstration uses a public MQTT broker for educational purposes. Sensitive data should not be transmitted through unsecured public brokers.
