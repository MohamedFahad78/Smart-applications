# Experiment 3: Ultrasonic Distance and Proximity/Object Detection

**Name:** Mohamed Fahad S  
**Register Number:** 212224080037

## Aim
To measure distance using an HC-SR04 and use a threshold for object detection.

## Learning Objectives
- Generate a trigger pulse.
- Measure echo time.
- Convert time to distance.
- Use a distance threshold for automation.

## Required Components & Software
- Arduino Uno or ESP32
- HC-SR04 ultrasonic sensor
- LED + current-limiting resistor / buzzer
- Optional servo barrier
- Voltage divider / level shifter (required if using ESP32 with a 5 V ECHO output)
- Breadboard, jumper wires, and Arduino IDE

## Connection / Pin Table

| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| TRIG | Arduino D9 / ESP32 GPIO 5 | Output from microcontroller |
| ECHO | Arduino D10 / ESP32 GPIO 18 (via voltage divider/level shifter if 5 V) | Input to microcontroller |
| VCC | Sensor VCC per module specification | Power |
| GND | Sensor GND -> microcontroller GND | Common reference |
| Alarm | D8 / GPIO 2 -> resistor -> LED -> GND | Object-present indication |

## Procedure
1. Connect the HC-SR04 sensor, alarm LED, and common ground (add level shifting on ECHO for ESP32).
2. Generate a 10 µs trigger pulse on `TRIG`.
3. Use `pulseIn()` to measure the `ECHO` pulse duration.
4. Calculate distance from time-of-flight and the speed of sound.
5. Set an object threshold (such as `20.0` cm).
6. Move an object toward and away from the sensor and record the response.

## Program / Code

```cpp
const int TRIG = 9;
const int ECHO = 10;
const int LED = 8;
const float THRESHOLD_CM = 20.0;

void setup() {
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  pinMode(LED, OUTPUT);
  Serial.begin(115200);
}

void loop() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  long us = pulseIn(ECHO, HIGH, 30000);
  float distance = us > 0 ? (us * 0.0343f) / 2.0f : -1;

  if (distance > 0) {
    Serial.print("Distance = ");
    Serial.print(distance, 1);
    Serial.println(" cm");
    digitalWrite(LED, distance <= THRESHOLD_CM ? HIGH : LOW);
  }

  delay(100);
}
```

## Output

<img width="1920" height="978" alt="e5b" src="https://github.com/user-attachments/assets/25e70c22-02b2-448c-ac1c-8a030b3fa911" />
<img width="1920" height="972" alt="e5a" src="https://github.com/user-attachments/assets/00ad49f0-0a53-40f0-a69c-8b0669847241" />



## Result
Distance is measured and the object threshold is used to generate an output signal.

