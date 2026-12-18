# Experiment 1: ESP32 Digital/Analog I/O and PWM Fundamentals

**Name:** Mohamed Fahad S  
**Register Number:** 212224080037

## Aim
To develop a basic ESP32 application using GPIO, ADC, PWM, and serial monitoring.

## Learning Objectives
- Configure ESP32 GPIO as input or output.
- Read an analog voltage with ADC.
- Generate PWM using LEDC / `analogWrite()` according to the installed Arduino-ESP32 core.
- Understand 3.3 V logic levels and board pin restrictions.

## Required Components & Software
- ESP32 DevKit
- LED + 220 Ω / 330 Ω resistor
- Push button
- 10 kΩ potentiometer
- Breadboard and jumper wires
- USB cable and Arduino IDE (with ESP32 board support)

## Connection / Pin Table

| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| LED | GPIO 2 -> resistor -> LED -> GND | PWM / digital output (verify safe GPIO for board) |
| Button | GPIO 4 -> button -> GND | `INPUT_PULLUP` (active LOW when pressed) |
| Potentiometer | Wiper -> GPIO 34 (ADC-capable input) | Analog input (keep within 0–3.3 V range) |

## Procedure
1. Select the ESP32 board in Arduino IDE and verify the COM/serial port.
2. Wire the LED, button, and potentiometer on the breadboard (respecting 3.3 V limits).
3. Upload the sketch below.
4. Open the Serial Monitor at `115200` baud and rotate the potentiometer to observe ADC counts.
5. Press and release the button to verify PWM brightness gating.
6. Adjust GPIO numbers if using a different ESP32 variant pinout.

## Program / Code

```cpp
const int LED_PIN = 2;
const int BUTTON_PIN = 4;
const int ADC_PIN = 34; // Change to an ADC-capable input pin on your board

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  Serial.begin(115200);
}

void loop() {
  int button = digitalRead(BUTTON_PIN);
  int raw = analogRead(ADC_PIN);

  // Scale 12-bit ESP32 ADC (0-4095) to 8-bit PWM duty (0-255)
  int pwm = map(raw, 0, 4095, 0, 255);

  if (button == LOW) {
    analogWrite(LED_PIN, pwm);
  } else {
    analogWrite(LED_PIN, 0);
  }

  Serial.print("ADC=");
  Serial.print(raw);
  Serial.print(" PWM=");
  Serial.println(button == LOW ? pwm : 0);

  delay(200);
}
```
## Output
<img width="1920" height="978" alt="ex3a" src="https://github.com/user-attachments/assets/69304db2-78b2-4a5e-9fbd-9ddeaa1d19a2" />

<img width="1920" height="975" alt="ex3b" src="https://github.com/user-attachments/assets/c767c892-0e13-4e5a-9197-9f31f686d8bf" />

<img width="1920" height="976" alt="ex3c" src="https://github.com/user-attachments/assets/8fca5a56-6c36-4ac7-a174-eade8371d6c4" />



## Result
The student successfully uses ESP32 GPIO, ADC, and PWM in a simple control application.


