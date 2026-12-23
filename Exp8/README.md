# Experiment 14 – Web-Based HMI for Smart Automation

## Aim
To design a browser-based Human Machine Interface (HMI) using Node-RED to display machine process values, operating status and operator commands.

## Objectives
- Create a web-based machine monitoring dashboard.
- Display production count and machine temperature.
- Indicate machine RUNNING and STOPPED status.
- Implement START, STOP and RESET operator commands.
- Integrate MQTT for command publishing and reception.

## Software and Tools Required
- Node-RED
- Node-RED Dashboard (`node-red-dashboard`)
- HiveMQ Public MQTT Broker
- Web Browser
- JavaScript Function Nodes

## Dashboard Configuration

**Dashboard URL:** `http://localhost:1880/ui`

**Dashboard Tab:** Smart Machine HMI

**Dashboard Group:** Machine Overview

### HMI Components

| Component | Function |
|---|---|
| Production Count | Displays the number of simulated products |
| Temperature Gauge | Displays simulated machine temperature |
| Machine Status | Displays RUNNING or STOPPED |
| START Button | Starts the simulated machine |
| STOP Button | Stops the simulated machine |
| RESET Button | Resets production count and stops the machine |

## Machine Data Simulator

A Node-RED Inject node triggers the Function node every 2 seconds.

### Function Node Code

```javascript
let count = flow.get("count") || 0;
let running = flow.get("running") || false;

let temp = 30 + Math.floor(Math.random() * 15);

if (running) {
    count++;
}

flow.set("count", count);

let status = running ? "RUNNING" : "STOPPED";

return [
    { payload: count },
    { payload: temp },
    { payload: status }
];
```

### Functionality
- Generates simulated machine temperature between 30°C and 44°C.
- Increments production count only when the machine is running.
- Maintains machine status using Node-RED flow context.
- Sends count, temperature and status through three outputs.

## Command Authorization

The three dashboard buttons send START, STOP and RESET commands to a Function node.

### Function Node Code

```javascript
const cmd = String(msg.payload).toUpperCase();

if (!["START", "STOP", "RESET"].includes(cmd)) {
    return null;
}

if (cmd === "START") {
    flow.set("running", true);
}

if (cmd === "STOP") {
    flow.set("running", false);
}

if (cmd === "RESET") {
    flow.set("running", false);
    flow.set("count", 0);
}

msg.topic = "machine/cmd";
msg.payload = cmd;

return msg;
```

### Command Operations

| Command | Operation |
|---|---|
| START | Starts the simulated machine |
| STOP | Stops the simulated machine |
| RESET | Stops the machine and resets the production count |

## MQTT Configuration

**Broker:** `broker.hivemq.com`

**Port:** `1883`

**Protocol:** MQTT

**QoS:** 0

| MQTT Topic | Purpose |
|---|---|
| `machine/cmd` | Publishes operator commands |
 
### MQTT Communication

The validated commands are published through an MQTT OUT node.

An MQTT IN node subscribes to `machine/cmd` and receives the commands. Debug nodes are used to verify both the outgoing Function output and the incoming MQTT messages.

## Node-RED Flow Structure

```text
                 MACHINE DATA SIMULATION
                           |
                        Inject
                           |
                     Function Node
                    /      |       \
                   /       |        \
          Production   Temperature   Machine
             Count       Gauge       Status


                  OPERATOR CONTROL
                           |
              START / STOP / RESET
                           |
                  Command Authorization
                           |
                     MQTT OUT
                           |
                   HiveMQ Broker
                           |
                        MQTT IN
                           |
                         Debug
```

## Working Principle

1. The Inject node triggers the machine simulator every two seconds.
2. The simulator generates production count, temperature and machine status.
3. Node-RED dashboard widgets display the generated values.
4. The operator controls the machine using START, STOP and RESET buttons.
5. The Command Authorization Function validates the received command.
6. The machine state is updated using flow context.
7. Validated commands are published to the MQTT broker.
8. MQTT IN receives the published commands and Debug nodes verify communication.

## Output
<img width="1920" height="978" alt="1" src="https://github.com/user-attachments/assets/78d92df4-df8f-4317-bbbc-20d8dfb6a2dc" />
<img width="1920" height="977" alt="2" src="https://github.com/user-attachments/assets/842a2ddc-6fb7-4692-ab99-cefb0b738580" />



## Result

A browser-based Human Machine Interface was successfully developed using Node-RED. Live machine parameters were displayed, operator commands were implemented, and MQTT communication was successfully established and verified.

## Applications
- Industrial machine monitoring.
- Manufacturing process visualization.
- Production monitoring systems.
- Remote machine operation interfaces.
- Smart factory automation.

## Conclusion

The experiment demonstrates the development of a basic web-based HMI using Node-RED and MQTT. It provides real-time process visualization and operator control of a simulated machine, demonstrating an important concept used in industrial automation and smart manufacturing.

**Note:** This is a software simulation. Operator commands control the simulated machine state and are not connected to physical equipment.
