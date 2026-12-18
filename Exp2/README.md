# Experiment 2: Temperature and Humidity Monitoring Using DHT11

**Name:** Mohamed Fahad S  
**Register Number:** 212224080037

## Aim
To interface a DHT11 sensor with Arduino/ESP32 and display temperature and humidity values.

## Learning Objectives
- Understand sensor data acquisition.
- Read temperature and relative humidity.
- Apply a threshold for high-temperature indication.

## Required Components & Software
- Arduino Uno or ESP32
- DHT11 module
- 10 kΩ pull-up resistor (if required by bare sensor)
- LED + current-limiting resistor
- Buzzer (optional)
- Breadboard and jumper wires
- Arduino IDE with DHT sensor library

## Connection / Pin Table

| Point | Connection / Tag | Purpose |
| :--- | :--- | :--- |
| VCC | DHT11 VCC -> 3.3 V or 5 V (per module/sensor spec) | Power |
| DATA | DHT11 DATA -> Arduino D7 / ESP32 GPIO 18 | Digital signal |
| GND | DHT11 GND -> GND | Common reference |
| Alarm LED | D8 (or GPIO) -> resistor -> LED -> GND | High-temperature indication |

## Procedure
1. Install the DHT sensor library supported by the lab environment.
2. Wire the DHT11 and alarm LED on the breadboard.
3. Upload the sketch below.
4. Open Serial Monitor at `115200` baud.
5. Verify stable temperature and humidity readings.
6. Change the temperature threshold and observe the alarm output.

## Program / Code

```cpp
// DHT11 example for Arduino / ESP32
#include <DHT.h>

#define DHTPIN 7
#define DHTTYPE DHT11
#define LED_PIN 8
#define TEMP_LIMIT 30.0

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  pinMode(LED_PIN, OUTPUT);
  dht.begin();
}

void loop() {
  float h = dht.readHumidity();
  float t = dht.readTemperature();

  if (isnan(h) || isnan(t)) {
    Serial.println("Sensor read failed");
    delay(2000);
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(t);
  Serial.println(" C");

  Serial.print("Humidity: ");
  Serial.print(h);
  Serial.println("%");

  digitalWrite(LED_PIN, t >= TEMP_LIMIT ? HIGH : LOW);
  delay(2500);
}
```

## Output

<img width="1920" height="975" alt="ex4a" src="https://github.com/user-attachments/assets/cd78bc01-aff6-4512-9f36-958fa2d46c42" />

<img width="1920" height="977" alt="ex4b" src="https://github.com/user-attachments/assets/595fc13f-d1ad-4800-aa5d-3021fc711d33" />




## Result
The DHT11 values are acquired successfully and the threshold alarm responds correctly.

