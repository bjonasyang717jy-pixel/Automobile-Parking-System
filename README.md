# 🚗 Automobile Parking System

A digital parking management system designed using **Finite State Machine (FSM)** principles and implemented with **Altera Quartus II** on the **DE2 FPGA Development Board**. The system automates vehicle entry, parking occupancy tracking, payment verification, and exit gate control through sequential digital logic.

---

## 📖 Project Overview

The **Automobile Parking System** was developed as part of the **NDJ20103 Digital System II** course at Universiti Malaysia Perlis (UniMAP).

The project focuses on designing a complete digital parking management system using sequential logic circuits instead of software programming. The system controls vehicle entry and exit, monitors parking availability, verifies payment status, and automatically operates the entrance and exit gates.

This project demonstrates practical applications of digital logic design, including finite state machine (FSM) modelling, JK Flip-Flop implementation, Karnaugh Map optimization, Boolean expression derivation, and FPGA hardware implementation.

---

## 🎯 Objectives

- Design a digital parking management system using Finite State Machine (FSM).
- Implement vehicle entry and exit control using sequential logic.
- Monitor parking space occupancy in real time.
- Design and simplify digital circuits using Karnaugh Maps.
- Implement and verify the system on the Altera DE2 FPGA Board.

---

## ❗ Problem Statement

Modern shopping malls and public parking facilities often experience traffic congestion due to inefficient parking management. Drivers spend unnecessary time searching for available parking spaces, while manual gate operations reduce traffic efficiency.

This project addresses these issues by developing an automated parking management system capable of:

- Tracking vehicle entry and exit
- Managing parking occupancy
- Controlling entry and exit gates
- Verifying payment before allowing vehicles to leave

---

## ✨ Key Features

- Vehicle Entry Control
- Vehicle Exit Control
- Parking Occupancy Counter
- Automatic Gate Control
- Payment Verification
- Real-Time Parking Monitoring
- Sequential Logic Design
- Finite State Machine (FSM)
- JK Flip-Flop Based Counter
- FPGA Hardware Implementation

---

## 🛠 Hardware

| Component | Function |
|-----------|----------|
| Altera DE2 Board | FPGA Development Platform |
| Seven-Segment Display | Parking Count Display |
| Toggle Switches | Input Simulation |
| LEDs | System Status |
| Clock Signal | FSM Synchronization |

---

## 💻 Software & Development Tools

- Altera Quartus II
- FPGA Design
- Digital Logic Design
- JK Flip-Flop
- Boolean Algebra
- Karnaugh Map
- State Machine Design

---

## ⚙ System Workflow

```text
Vehicle Arrives
        │
        ▼
Available Parking?
        │
 ┌──────┴──────┐
 │             │
Yes            No
 │             │
 ▼             ▼
Open Gate    Reject Entry
 │
 ▼
Increase Parking Counter
 │
 ▼
Vehicle Parks
 │
 ▼
Payment Required
 │
 ▼
Payment Verified?
 ┌──────┴──────┐
 │             │
No             Yes
 │             │
 ▼             ▼
Wait        Open Exit Gate
               │
               ▼
Decrease Parking Counter
               │
               ▼
Return to Idle
```

---

## 🔄 Finite State Machine

The parking system is designed using a Finite State Machine (FSM) that manages the transitions between different operating states.

Main system states include:

- Idle
- Vehicle Detection
- Entry Processing
- Parking Occupied
- Payment Verification
- Exit Processing
- Return to Idle

The FSM ensures that all operations occur in the correct sequence while maintaining system reliability.

---

## 📊 Digital Logic Design

The system development followed a structured digital design methodology:

1. State Diagram
2. Next-State Table
3. Transition Table
4. JK Flip-Flop Excitation Table
5. Karnaugh Map Simplification
6. Boolean Expression Derivation
7. Circuit Design
8. FPGA Simulation
9. Hardware Verification

---

## 🧮 Logic Design Techniques

The project applies several important digital design concepts:

- Finite State Machine (FSM)
- Sequential Logic
- Combinational Logic
- JK Flip-Flop Design
- Karnaugh Map Optimization
- Boolean Expression Simplification

---

## 🚀 Results

The Automobile Parking System successfully demonstrated:

- Accurate vehicle counting
- Reliable parking occupancy tracking
- Automatic gate operation
- Payment verification logic
- Stable FSM state transitions
- Correct sequential circuit implementation
- Successful FPGA simulation and hardware testing

---

## 📚 Skills Demonstrated

- Digital System Design
- Finite State Machine (FSM)
- Sequential Logic Design
- Combinational Logic Design
- JK Flip-Flop
- Boolean Algebra
- Karnaugh Map (K-Map)
- State Diagram Design
- FPGA Development
- Altera Quartus II
- Hardware Verification
- Digital Circuit Simulation
- Problem Solving
- Engineering Design

---

## 🔮 Future Improvements

- Parking slot detection using sensors
- LCD/OLED parking display
- RFID vehicle authentication
- Automatic barrier motor control
- IoT parking monitoring
- Mobile parking reservation
- Cloud database integration
- AI-based parking prediction

---

## 👨‍💻 Author

**Jonas Chin Jie Yang**

Diploma in Electronic Engineering

Universiti Malaysia Perlis (UniMAP)

📧 Email: bjonasyang717.jy@gmail.com

💼 LinkedIn: https://linkedin.com/in/jonaschinjieyang

---

## 📄 License

This repository is intended for educational and academic purposes.
