# Project 01: Smart Water Dosing System Using ESP32-C3 (ADS1115 & YF-S201)

- **Platform & Stack:** ESP32-C3 SuperMini (Arduino C++)
- **Domain:** Fluid Control & IoT
- **Libraries:** `Wire.h`, `Adafruit_ADS1X15.h`

## Components Required (Bill of Materials)

- ESP32-C3 SuperMini
- YF-S201 Hall-Effect Flow Sensor
- ADS1115 16-Bit I2C ADC
- L298N Motor Driver
- DC Water Pump
- 2x 10kΩ Potentiometers

## Working Principle

1. 16-Bit I2C Analog Acquisition: The ADS1115 reads two 10kΩ potentiometers on channels A0 (target volume/drops) and A1 (dosing duration/speed) over I2C (GPIO 8 SDA, GPIO 9 SCL) with 16-bit resolution, eliminating ESP32 internal ADC non-linearity.
2. Closed-Loop YF-S201 Flow Verification: As the ESP32-C3 drives the DC pump through the L298N H-bridge, the YF-S201 Hall-effect turbine sensor generates flow pulses counted via a hardware interrupt on GPIO 6 to measure real-time dispensed milliliters (~2.25 mL/pulse).
3. Automated Cutoff & Telemetry: Once the target volume or time interval completes, the pump halts automatically and streams flow telemetry to the Serial Monitor and local Wi-Fi web console.

## Connection Details (Pin Mapping Table)

| Source Device | Source Pin | Target Device | Target Pin | Signal / Function |
| :--- | :--- | :--- | :--- | :--- |
| ESP32-C3 | `GPIO 8 (SDA)` | ADS1115 | `SDA` | I2C Data |
| ESP32-C3 | `GPIO 9 (SCL)` | ADS1115 | `SCL` | I2C Clock |
| ESP32-C3 | `GPIO 6` | YF-S201 | `Signal (Yellow)` | Flow Pulse Interrupt (INPUT_PULLUP) |
| ESP32-C3 | `GPIO 3` | L298N | `IN1` | Motor Direction A |
| ESP32-C3 | `GPIO 4` | L298N | `IN2` | Motor Direction B |
| ESP32-C3 | `GPIO 2` | L298N | `ENA` | Pump Speed PWM |
| ADS1115 | `A0` | Potentiometer 1 | `Wiper` | Target Volume (10-500 mL) |
| ADS1115 | `A1` | Potentiometer 2 | `Wiper` | Pump Speed PWM (120-255) |
| L298N | `OUT1 / OUT2` | DC Pump | `+ / -` | Motor Power Output |
| Power | `3.3V / 5V / GND` | All Modules | `VCC / GND` | Common Ground & Supply |

## Circuit Diagram

![Circuit Diagram](./circuit_diagram.png)

## Firmware Files

- [`firmware.ino`](./firmware.ino)
