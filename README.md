# Arduino-Based Self-Balancing Boat

## Project Overview

Developed an Arduino-based boat stabilization system using an **ADXL345 accelerometer** to detect angular tilt along the X and Y axes. The system uses four DC motors and an H-bridge motor driver to generate corrective movements and maintain the boat's balance.

The project focuses on real-time tilt detection, motor direction control, and PWM-based speed regulation.

## Key Features

- Real-time tilt detection using the ADXL345 three-axis accelerometer.
- X-axis and Y-axis monitoring for forward-backward and side-to-side tilt detection.
- Four-motor corrective mechanism for active stabilization.
- Bidirectional DC motor control using an H-bridge driver.
- PWM-based motor speed regulation according to detected tilt.
- Threshold-based control logic for corrective motor activation.

## Hardware Components

- Arduino development board
- ADXL345 3-axis accelerometer
- Four DC motors
- H-bridge motor driver
- Battery and power supply
- Boat prototype and connecting wires

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| Motor 1 (A, B) | 2, 3 |
| Motor 2 (A, B) | 4, 5 |
| Motor 3 (A, B) | 6, 7 |
| Motor 4 (A, B) | 8, 9 |
| Motor Enable 1 | 10 (PWM) |
| Motor Enable 2 | 11 (PWM) |
| ADXL345 | I2C (SDA, SCL) |

## Working Principle

1. The ADXL345 accelerometer continuously measures acceleration along the X, Y, and Z axes.
2. Arduino reads the sensor data through the I2C communication protocol.
3. X-axis and Y-axis readings are compared against predefined tilt thresholds.
4. Based on the detected tilt direction, the controller determines the required motor directions.
5. PWM signals regulate motor speed to generate corrective movements.
6. The four-motor arrangement provides corrective action against forward-backward and side-to-side tilting.

## Control Logic

- **X-axis tilt:** Controls Motor 3 and Motor 4.
- **Y-axis tilt:** Controls Motor 1 and Motor 2.
- **Deadband:** Motor correction is disabled when the measured acceleration remains within ±0.08 g.
- **PWM control:** Motor speed is adjusted according to the magnitude of detected tilt, subject to minimum and maximum limits.

## Software and Technologies

- Arduino IDE
- Embedded C/C++
- I2C Communication
- ADXL345 Accelerometer
- PWM Motor Control
- H-Bridge Motor Driver

## Future Improvements

- Implement PID-based stabilization for smoother corrective control.
- Integrate a gyroscope and sensor fusion algorithm for improved tilt estimation.
- Optimize response time and motor control accuracy.
- Perform real-world stability testing under different water conditions.

## Project Details

**Domain:** Embedded Systems and Robotics  
**Duration:** January 2025 – April 2025  
**Laboratory:** HWS LAB
