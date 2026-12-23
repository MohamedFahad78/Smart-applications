# EXPERIMENT 9 - Smart water treatment monitoring prototype

## Aim 

To build a small smart water-treatment prototype using level, 
turbidity/quality proxy, pump/valve control and dashboard visualization. 

## Learning Objectives 
• Combine multiple sensor tags. 
• Implement automatic pump and valve logic. 
• Display process state in a dashboard. 
• Generate high-level alarms. 

## Required Components / Software 
• ESP32 
• Ultrasonic water-level sensor or potentiometer as simulator 
• Turbidity sensor or potentiometer as simulator 
• Relay module 
• LED/buzzer 
• MQTT broker + Node-RED 

## Theory 

A water-treatment training model can represent a raw-water tank, filtration 
stage and clean-water tank. The prototype is a control-learning system, not a 
certified treatment plant. Students can simulate quality measurements with 
potentiometers when a physical turbidity/pH sensor is unavailable. The key learning 
point is the control sequence: level -> pump -> process -> quality check -> clean
water transfer -> alarm. 

 
## Procedure 

1) Create level and quality inputs. 

2) Set LOW_LEVEL and HIGH_LEVEL limits. 

3) Start raw-water pump when tank level is below target and safe conditions 
are met. 

4) Stop pump at high level. 

5) Only enable clean-water transfer when quality proxy is within the 
acceptable training range. 

6) Publish all values and states to MQTT. 

7) Build Node-RED dashboard cards for level, quality, pump and valve state.


## Program / Logic 

// ESP32 control skeleton 
const int LEVEL_PIN = 34; 
const int QUALITY_PIN = 35; 
const int PUMP = 25; 
const int VALVE = 26; 
const int LOW_LEVEL = 1200; 
75 
SMART APPLICATIONS LABORATORY MANUAL 
const int HIGH_LEVEL = 3000; 
const int QUALITY_LIMIT = 2200; 
void setup()  
{ 
} 
pinMode(PUMP, OUTPUT); 
pinMode(VALVE, OUTPUT); 
Serial.begin(115200); 
void loop()  
{ 
} 
int level = analogRead(LEVEL_PIN); 
int quality = analogRead(QUALITY_PIN); 
if (level < LOW_LEVEL) digitalWrite(PUMP, HIGH); 
if (level > HIGH_LEVEL) digitalWrite(PUMP, LOW); 
bool clean = quality < QUALITY_LIMIT; // Example training condition 
digitalWrite(VALVE, clean && level > LOW_LEVEL ? HIGH : LOW); 
Serial.printf("Level=%d Quality=%d Pump=%d Valve=%d\n", 
level, quality, digitalRead(PUMP), digitalRead(VALVE)); 
delay(500); 


## Expected Output 

Dashboard displays tank level and water-quality proxy. Pump/valve states 
change automatically according to the control sequence. Alarm state is generated 
when quality exceeds the limit or level reaches an unsafe condition. 

## Output
<img width="1920" height="1080" alt="Screenshot (165)" src="https://github.com/user-attachments/assets/cad5a0b1-5ca2-4b6f-989d-b461f550d479" />
<img width="1920" height="1080" alt="Screenshot (166)" src="https://github.com/user-attachments/assets/ccf181c6-289c-40bf-9956-6a1ba9d9ca95" />


## Result 

A functional smart water-treatment training prototype is implemented and 
visualized. 

## Viva Questions 

• Why should quality be checked before clean-water transfer? 
• How can a low-level interlock protect a pump? 
• Why should the valve be controlled through a driver? 
• How can Node-RED visualize a process sequence? 

## Troubleshooting 

• Pump chatters: add hysteresis. 
• Valve turns on during poor quality: verify the quality logic polarity. 
• Dashboard values freeze: verify MQTT connection and message rate. 
