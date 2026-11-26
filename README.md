# 🚗 CAN-Based Automotive Dashboard Using PIC18F4580 Microcontrollers

## 📌 Project Overview

The **CAN-Based Automotive Dashboard** is an embedded C project developed using three PIC18F4580 microcontrollers communicating through the Controller Area Network (CAN) protocol.

The project demonstrates multi-controller communication and real-time vehicle parameter monitoring. It collects vehicle speed, gear position, engine RPM, and indicator status through different ECUs and displays the received information on a 16x2 Character LCD (CLCD).

The system is divided into three ECUs, where each microcontroller performs a dedicated task and exchanges information through the CAN bus.

## 🎯 Project Objectives

- Understand and implement CAN bus communication between multiple microcontrollers.
- Monitor vehicle parameters using ADC and digital keypad interfacing.
- Transmit and receive vehicle data using CAN message identifiers.
- Display real-time vehicle information on a 16x2 CLCD.
- Implement indicator control using Timer0 and interrupt handling.
- Understand distributed embedded system architecture.

## 🏗️ System Architecture

The project consists of three PIC18F4580-based ECUs.

### ECU 1 – Speed and Gear Monitoring

**Responsibilities:**
- Reads vehicle speed using an ADC potentiometer.
- Converts the ADC value into a speed range of 0–100.
- Detects gear position using a digital keypad.
- Supports gear up and gear down operations.
- Detects collision input.
- Transmits speed and gear information to ECU3 through CAN communication.

### ECU 2 – RPM and Indicator Monitoring

**Responsibilities:**
- Reads engine RPM using an ADC potentiometer.
- Converts the ADC value into an RPM range of 0–6000.
- Detects left, right, hazard, and indicator OFF inputs using a digital keypad.
- Uses Timer0 and ISR for indicator blinking.
- Transmits RPM and indicator information to ECU3 through CAN communication.

### ECU 3 – Vehicle Dashboard and Display

**Responsibilities:**
- Receives speed and gear information from ECU1.
- Receives RPM and indicator information from ECU2.
- Displays vehicle parameters on a 16x2 CLCD.
- Controls left and right indicator LEDs.
- Uses Timer0 and ISR to generate indicator blinking.
- Updates the dashboard using the received CAN data.

## 🔄 CAN Communication

The project uses the built-in CAN controller of the PIC18F4580 microcontroller for communication between the three ECUs.

### CAN Message Identifiers

| Vehicle Parameter | CAN Message ID | Data Length |
|---|---|---|
| Speed | 0x10 | 2 Bytes |
| Gear | 0x20 | 1 Byte |
| RPM | 0x30 | 2 Bytes |
| Indicator | 0x40 | 1 Byte |

**Communication Flow:**

- ECU1 → ECU3: Speed and Gear
- ECU2 → ECU3: RPM and Indicator

ECU3 receives the transmitted messages, identifies the message type using its CAN ID, processes the received data, and updates the dashboard.

## ⚙️ Key Features

- Three-ECU distributed architecture.
- CAN-based communication between PIC18F4580 microcontrollers.
- ADC-based speed and RPM monitoring.
- Digital keypad-based gear selection.
- Collision condition detection.
- Left, right, and hazard indicator selection.
- Real-time vehicle parameter display.
- 16x2 CLCD interfacing.
- Timer0-based periodic interrupt handling.
- LED-based indicator blinking.
- Modular embedded C programming.

## 🛠️ Technologies and Tools Used

### Hardware
- PIC18F4580 Microcontrollers – 3 ECUs
- CAN Transceivers
- ADC Potentiometers
- Digital Keypads
- 16x2 Character LCD
- Indicator LEDs

### Software
- Embedded C
- MPLAB X IDE v5.35
- MPLAB XC8 Compiler v4.00
- PIC18F4580 Device Support

### Concepts Implemented
- CAN Protocol
- ADC Interfacing
- Digital Keypad Interfacing
- CLCD Interfacing
- Timer0 Configuration
- Interrupt Service Routine (ISR)
- Microcontroller Peripheral Programming

## 📟 Dashboard Display

The ECU3 dashboard displays the received vehicle information in the following format:

SPD:045  G:3
RPM:2500 I:L

**Display Information:**
- SPD – Vehicle Speed
- G – Gear Position
- RPM – Engine Speed
- I – Indicator Status

Indicator status is represented as:
- L – Left Indicator
- R – Right Indicator
- H – Hazard Indicator
- - – Indicator OFF

## 🔧 Working Principle

1. ECU1 reads vehicle speed and gear position from its connected input devices.
2. ECU1 transmits the collected information through CAN messages.
3. ECU2 reads engine RPM and indicator status.
4. ECU2 transmits RPM and indicator information through CAN messages.
5. ECU3 continuously checks for incoming CAN messages.
6. ECU3 identifies and processes the received vehicle parameters.
7. The latest values are displayed on the 16x2 CLCD.
8. Indicator LEDs are controlled according to the received indicator status.
9. Timer0 interrupts are used to generate the blinking pattern.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding CAN
