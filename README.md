# Computer Toolkit Project - StudyBuddy

## Concept
My project is a small device called StudyBuddy that helps students study better. StudyBuddy sits on the student's desk. It detects if the student is sitting at the desk and measures if the environment is good for studying (temperature, humidity and light level). An RGB LED shows the comfort level (green / yellow / red) and a buzzer gives alerts. A tilt switch in the phone holder notices when the student picks up their phone.

In addition, the Node-RED dashboards turns the numbers into useful information for the student, like how long they have studied today,how often they picked up their phone, a Pomodoro timer and a comfort score. Also, the thresholds can be changed from the dashboard.

To sum up, StudyBuddy is a device for students who want to study more effectively and in a healthy environment. 

## Tier

# Tier 1 checklist
[x] Clear creative concept
[x] At least 2 different sensors (DHT11, LDR, HCR-SR04 ultrasonic)
[x] At least 1 output reacting to sensor data (RGB LED, buzzer)
[x] Arduino sends data over serial (USB, 9600 baud)
[x] Node-RED validates and splits messages; malformed messages are ignored (validate and parse)
[x] Dashboard: real-time values, at least 1 chart and 1 gauge (4 gauges, history chart)
[x] At least 2 live statistics (min, max, average)
[x] At least 1 threshold alert (status banner, notification, LED and buzzer)
[x] Raw value (0–1023) of the LDR shown next to the converted value, with explanation
[x] Clean, commented Arduino code using functions


# Tier 2 checklist
[x] At least 3 input components, at least 1 not used in class (DHT11, LDR, ultrasonic, push button and tilt switch)
[x] At least 2 dashboard controls that change something on the Arduino (Pomodoro buttons → buzzer, mute switch, threshold sliders → LED)
[x] Adjustable thresholds from the dashboard 
[x] At least 2 richer statistics + reset button (moving average + trend, alert count, time with an alert, study time, min/max with timestamp, phone pickups, time on the phone)
[x] Dashboard with at least 2 pages/tabs (Live view, Statistics, Settings)
[x] Custom HTML/CSS styling in a template node (status banner + CSS for the whole dashboard)


## Hardware
| Component | Arduino pin |
| HC-SR04 distance sensor – Trig | D7 |
| HC-SR04 distance sensor – Echo | D8 |
| DHT11 – Signal | D2 |
| LDR (light sensor) with 10 kΩ resistor | A0 |
| Push button (INPUT_PULLUP) | D4 |
| Tilt switch – phone detector (INPUT_PULLUP) | D3 |
| RGB LED  – Red / Green / Blue | D9 / D10 / D11 |
| Active buzzer | D12 |
| 5V and GND | Breadboard power rails (+ / −) |

## Wiring diagram
![Wiring diagram](docs/diagram.png)


## Live statistics
| Statistic | Why it is useful |
| **Min / average / max** (last 60 readings) | Shows if the conditions are stable or change a lot |
| **Moving average + trend** (temperature) | Shows if the room is getting warmer or colder |
| **Number of comfort alerts** | Shows how often the study place was not good |
| **Time with an alert** | Shows how long the student studied in bad conditions |
| **Study time at the desk** (distance < 60 cm) | Shows how long the student really sat at the desk |
| **Lowest / highest temperature with time** | Shows when the room was too cold or too warm |
| **Phone pickups** and **time on the phone** | Shows when the student are distracted |
| **Comfort score (0–100)** | One number for the whole environment: 100 minus points for every value outside its range (temperature −10 per °C, humidity −1 per %, light up to −30) |

All statistics can be reset with the **Reset statistics** button.

## How to run
**Arduino**
1. Install the Arduino IDE (2.3.11 used).
2. Install the libraries (Library Manager): **DHT sensor library** by Adafruit (1.4.7) and **Adafruit Unified Sensor**.
3. Open `arduino/studybuddy/studybuddy.ino`, select **Arduino Uno** and the port (**COM5** on my computer), and upload.


**Node-RED**
1. Install Node-RED and start it with `node-red`.
2. Install the extra nodes: 
   - `node-red-node-serialport`
   - `@flowfuse/node-red-dashboard` (Dashboard 2.0)
3. Import `node-red/flows.json` (Menu → Import).
4. Open the *Arduino in* node and set the serial port to your COM port (9600 baud), then **Deploy**.
5. Open the dashboard: http://127.0.0.1:1880/dashboard


## Process and reflection
TODO: plan vs reality

TODO: biggest problem and how I fixed it

TODO: what I would do differently

## Sources and tools
- Arduino IDE 2.3.11 and the ELEGOO UNO R3 starter kit tutorials
- Adafruit DHT sensor library documentation
- Node-RED and FlowFuse Dashboard 2.0 documentation
- Tinkercad (wiring diagram and simulation)
- VS Code, Git and GitHub
- AI: I used Claude to plan the project, and help the tutorial videos to explain Node-RED functions, debug wiring and code problems, and design the dashboard.
