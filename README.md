# Arduino-Based Traffic Light System

## Project Overview

This project demonstrates the implementation of a basic automated traffic light prototype using an Arduino Uno R3 microcontroller and three light-emitting diodes (LEDs).

The system uses embedded C++ programming to control the sequential operation of red, yellow and green LEDs through digital output signals and predefined timing intervals.

This project was completed as part of my personal robotics and embedded systems portfolio to develop practical skills in electronics, microcontroller programming, automated sequencing and circuit integration.

## Project Demonstration

[Watch the project demonstration video](https://youtube.com/shorts/7ZcCUKZbabM?feature=share)

## Project Image

![Setup](IMG_5203.JPG)

## Project Objectives

- Implement an automated LED sequencing system.
- Develop practical Arduino programming skills.
- Understand digital input/output configurations.
- Implement time-based control using predefined delays.
- Develop electronic circuit assembly and troubleshooting skills.
- Demonstrate fundamental automation and control logic.

## Key Features

- Automated red, yellow and green LED sequencing.
- Predefined two-second timing intervals.
- Continuous operation without manual intervention.
- Individual digital output control.
- Repeating six-second operating cycle.
- Low-cost hardware implementation.

## Hardware Components

| Component | Quantity |
|---|---:|
| Arduino Uno R3-compatible microcontroller | 1 |
| Red LED | 1 |
| Yellow LED | 1 |
| Green LED | 1 |
| Current-limiting resistors | 3 |
| Breadboard | 1 |
| Jumper wires | As required |
| USB cable | 1 |

## Software and Technologies

| Technology | Application |
|---|---|
| Arduino IDE | Program development and uploading |
| Embedded C/C++ | Microcontroller programming |
| Digital GPIO | LED output control |
| Timing functions | Automated sequencing |
| Breadboard prototyping | Electronic circuit assembly |

## Technical Specifications

| Parameter | Value |
|---|---|
| Microcontroller | Arduino Uno R3 |
| Number of controlled outputs | 3 |
| LED operating states | HIGH and LOW |
| Timing interval | 2 seconds per stage |
| Total cycle duration | Approximately 6 seconds |
| Operating mode | Continuous automatic sequencing |
| Power source | USB connection |

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| Red LED | D13 |
| Yellow LED | D12 |
| Green LED | D11 |
| Common Ground | GND |

## System Operation

The Arduino microcontroller configures three digital pins as outputs during the initialisation stage.

The program then executes a continuous sequence in which the red, yellow and green LEDs are individually activated for predefined intervals.

The digitalWrite() function controls the output state of each LED, while the delay() function determines the duration of each operating stage.

Once all three stages have been completed, the sequence automatically repeats.

## Operating Sequence

| Stage | Red LED | Yellow LED | Green LED | Duration |
|---|---|---|---|---|
| 1 | ON | OFF | OFF | 2 seconds |
| 2 | OFF | ON | OFF | 2 seconds |
| 3 | OFF | OFF | ON | 2 seconds |

The system demonstrates basic time-based automation and sequential control through a miniature educational prototype.


## Repository Structure

- Arduino — Microcontroller source code.
- Images — Photographs of the completed project.
- Videos — Functional project demonstration.
- README.md — Technical project documentation.


## Testing and Validation

The prototype was assembled to demonstrate automated LED sequencing and digital output control.

Functional testing focused on the activation of each LED, the timing of transitions and the continuous repetition of the programmed sequence.

Photographs and video demonstrations document the physical implementation and operation of the system.

## Technical Skills Demonstrated

- Embedded C/C++ programming
- Arduino microcontroller programming
- Digital output control
- Electronic circuit assembly
- GPIO configuration
- Automated sequencing
- Time-based control logic
- Hardware-software integration
- Functional testing
- Technical documentation

## Future Improvements

- Implement non-blocking timing using millis().
- Introduce a pedestrian crossing request button.
- Integrate a seven-segment countdown display.
- Develop a miniature two-direction intersection.
- Introduce ultrasonic vehicle detection.
- Implement configurable timing intervals.
- Develop a finite state machine for more advanced control logic.

## Project Limitations

The current implementation is an educational prototype that demonstrates basic sequential LED control. It does not represent a complete or certified real-world traffic management system.

## Acknowledgements

This project was completed as part of my personal Arduino and robotics learning activities.

Tutorial reference: https://www.youtube.com/watch?v=l2yrDmrPW70
## Project Status

Completed — December 2026.
