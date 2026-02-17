# ESP32 Based Air Quality Index (AQI) Monitoring System

## Overview
This project implements a real-time Air Quality Index (AQI) monitoring system using an ESP32 microcontroller and multiple environmental sensors. It measures particulate matter and harmful gases, computes AQI based on Indian CPCB standards, and provides live visual and alert indications.

The system continuously monitors air quality parameters and displays pollutant values and AQI levels on an OLED display with LED and buzzer alerts.

---

## Features

- Real-time air quality monitoring
- AQI calculation based on Indian CPCB standards
- Multi-sensor integration (PM + gas pollutants)
- OLED display interface with auto-cycling pages
- LED and buzzer alert system
- Custom PCB design using KiCAD
- Portable battery-powered system

---

## System Architecture

The ESP32 acts as the central controller and interfaces with sensors via UART, ADC, and I2C protocols. It collects data, computes pollutant sub-indices, determines overall AQI, and displays results.

The overall AQI is calculated as the **maximum sub-index** among PM2.5, PM10, NO₂, and CO according to CPCB guidelines. :contentReference[oaicite:0]{index=0}

---

## Hardware Components

### Microcontroller
- ESP32 DevKitC

### Sensors Used
- PMS5003 — PM1, PM2.5, PM10 measurement
- MQ-7 — Carbon Monoxide (CO)
- MiCS-2714 — Nitrogen Dioxide (NO₂)
- BMP280 — Temperature & Pressure

### Output Devices
- SH1106 OLED Display (128×64)
- RGB LED Indicators
- Piezo Buzzer

### Power System
- Dual 3.7V Li-ion Batteries
- Buck Converter for voltage regulation

---

## Working Principle

1. Sensors continuously measure particulate and gaseous pollutants.
2. ESP32 processes raw sensor data.
3. Pollutant sub-indices are computed.
4. Overall AQI is determined.
5. Results are displayed on OLED.
6. LEDs and buzzer provide alert indications when AQI exceeds safe limits.

The display cycles through:
- Particulate matter readings
- Gas concentration values
- Overall AQI and air quality category :contentReference[oaicite:1]{index=1}

---

## Pin Connections

| Component | Interface | ESP32 Pins |
|-----------|-----------|------------|
| PMS5003 | UART | GPIO16, GPIO17 |
| OLED Display | I2C | GPIO21, GPIO22 |
| MiCS-2714 | ADC | GPIO34 |
| MQ-7 | ADC | GPIO35 |
| LEDs | Digital | GPIO25-27 |
| Buzzer | Digital | GPIO14 |

---

## Software & Tools

- Arduino IDE (ESP32 programming)
- Embedded C++
- KiCAD (PCB design)
- Sensor libraries
- AQI computation algorithms

---

## Outputs

The system provides:
- Real-time pollutant concentration values
- AQI numerical value
- AQI category (Good, Moderate, Unhealthy)
- LED color indication
- Audible buzzer alerts

---

## Challenges Faced

- Sensor warm-up time stabilization
- Serial data checksum errors
- Power supply noise affecting ADC readings
- Accurate sensor calibration

These were solved using warm-up routines, serial buffer validation, decoupling capacitors, and repeated calibration tests. :contentReference[oaicite:2]{index=2}

---

## Future Enhancements

- Wi-Fi cloud data logging
- Mobile app dashboard
- GPS integration
- Additional gas sensors
- Weatherproof enclosure

---

## Team Members

- Vikram Ranjeet Patil  
- Yedupati Harsha Vardhan  
- Gorthy Hari Krishna Sai  
- Nutalapati Cherish  

---

## References

- CPCB National AQI Standards
- ESP32 Datasheet
- PMS5003 Documentation
- MQ-7 & MiCS Sensor Guides

---

## License

This project is for educational and research purposes and has been done as a course project for Electronic Systems Design LAB
