# Measuring Turbidity of Water using Arduino and Turbidity Sensor  

[![Arduino Badge](https://img.shields.io/badge/Board-Arduino%20UNO-blue?logo=arduino)](https://store.arduino.cc/products/arduino-uno-rev3) [![Language Badge](https://img.shields.io/badge/Language-Arduino%20C++-orange?logo=c%2B%2B)](https://www.arduino.cc/reference/en/)   [![Component Badge](https://img.shields.io/badge/Component-Turbidity%20Sensor-green)](https://circuitdigest.com/microcontroller-projects/measuring-turbidity-of-water-to-determine-water-quality-using-arduino-turbidity-sensor) [![Project Badge](https://img.shields.io/badge/Project-CircuitDigest-red)](https://circuitdigest.com/)   




---

## 📘 Tutorial Link  
🔗 [Measuring Turbidity of Water using Arduino and Turbidity Sensor](https://circuitdigest.com/microcontroller-projects/measuring-turbidity-of-water-to-determine-water-quality-using-arduino-turbidity-sensor)

---

## 📂 Project Type  
🔗 [Arduino Project](https://circuitdigest.com/arduino-projects)

---

## 🖼️ Main Project Image  
![Measuring Turbidity of Water using Arduino and Turbidity Sensor](https://circuitdigest.com/microcontroller-projects/measuring-turbidity-of-water-to-determine-water-quality-using-arduino-turbidity-sensor)

---

## 🚀 Features
- Real-time measurement of water turbidity.  
- LCD display for live turbidity percentage.  
- RGB LED indication for **Clear**, **Cloudy**, and **Dirty** water.  
- Analog sensor output directly compatible with Arduino.  
- Extendable with IoT or additional water quality sensors.  

---

## 🛠️ Hardware Requirements  

| Component                | Quantity | Purpose                |
|---------------------------|----------|------------------------|
| Turbidity Sensor Module   | 1        | Main sensing element   |
| Arduino Uno / Nano        | 1        | Microcontroller        |
| 16×2 I2C LCD Display      | 1        | Data visualization     |
| RGB LED (Common Cathode)  | 1        | Status indication      |
| Breadboard                | 1        | Circuit prototyping    |
| Jumper Wires              | 10–15    | Connections            |
| Resistors (220Ω)          | 3        | LED current limiting   |

---

## ⚙️ How It Works (Step by Step)  
1. The turbidity sensor shines light through the water sample using an IR LED.  
2. A photodiode/receiver detects the intensity of transmitted light.  
3. Cloudy water scatters the light, reducing intensity → higher turbidity.  
4. The sensor outputs an **analog voltage** proportional to water clarity.  
5. Arduino reads this voltage on pin **A0** and maps it to a 0–100% turbidity scale.  
6. Results are displayed on the **16×2 I2C LCD** and indicated with the RGB LED:  
   - Green → Clear water  
   - Blue → Cloudy water  
   - Red → Dirty water  

---

## 🔌 Circuit Connection  

![Arduino Turbidity Circuit Diagram](https://circuitdigest.com/sites/default/files/circuitdiagram_mic/Interfacing-Turbidity-Sensor-with-Arduino.png)  

| Module / Pin              | Arduino Pin |
|---------------------------|-------------|
| Turbidity Sensor VCC      | 5V          |
| Turbidity Sensor GND      | GND         |
| Turbidity Sensor OUT      | A0          |
| I2C LCD SDA               | A4          |
| I2C LCD SCL               | A5          |
| RGB LED (Red)             | D5          |
| RGB LED (Green)           | D3          |
| RGB LED (Blue)            | D4          |

---

## 🧠 Troubleshooting  

| Issue                          | Possible Cause                        | Solution                          |
|--------------------------------|---------------------------------------|-----------------------------------|
| LCD not displaying values       | Wrong I2C address                     | Scan and update LCD address        |
| Sensor always reads 0%          | Probe not submerged / loose wiring    | Check water sample & wiring        |
| Wrong LED indication            | Incorrect pin mapping in code         | Verify pin connections in sketch   |
| Unstable readings               | Electrical noise / loose wires        | Use shorter wires & proper GND     |

---

## 📱 Applications  
- Drinking water quality testing.  
- Industrial wastewater monitoring.  
- Environmental water pollution detection.  
- Educational water science experiments.  

---

## 🔮 Future Enhancements  
- Add **pH, TDS, and temperature sensors** for complete water quality analysis.  
- IoT integration with ESP8266/ESP32 for **remote monitoring**.  
- Data logging to **cloud or SD card**.  
- Calibration with standard turbidity solutions for higher accuracy.  

---

## 🧪 Technical Specifications  

| Parameter             | Value        | Notes                     |
|-----------------------|-------------|---------------------------|
| Operating Voltage     | 5V DC       | Arduino compatible        |
| Current Consumption   | ≤ 30mA      | Low power                 |
| Output Type           | Analog (0–5V)| Direct to Arduino         |
| Detection Range       | 0–4000 NTU  | Typical water range       |
| Response Time         | < 500ms     | Fast measurement          |
| Operating Temperature | -30°C to 80°C| Wide range                |

---

## 🔗 Links  
- 📘 [Measuring Turbidity of Water using Arduino and Turbidity Sensor](https://circuitdigest.com/microcontroller-projects/measuring-turbidity-of-water-to-determine-water-quality-using-arduino-turbidity-sensor)  
- 🔧 [Arduino IDE](https://www.arduino.cc/en/software)  
- 📄 [Arduino Uno Datasheet](https://content.arduino.cc/assets/UNO-TH_Rev3e_sch.pdf)  
- 📄 [Turbidity Sensor Datasheet](https://www.dfrobot.com/product-1394.html)  
- 💡 [IoT-based Water Quality Monitoring using ESP8266](https://circuitdigest.com/microcontroller-projects/arduino-nodemcu-based-smart-water-quality-monitoring-system-using-iot)  
- 💡 [Arduino pH Meter Project](https://circuitdigest.com/microcontroller-projects/arduino-ph-meter)  

---

## ⭐ Support  
For technical questions, visit the [CircuitDigest Forums](https://circuitdigest.com/forums).  
Explore more projects at [CircuitDigest](https://circuitdigest.com/).  

---

## 🔖 Keywords  
`Arduino Turbidity Sensor` `Water Quality Measurement` `Arduino Project` `IoT Water Monitoring` `NTU Measurement` `Arduino UNO` `Turbidity Meter`  
