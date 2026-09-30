# PROBLEM DEFINITION

## 1. Project Overview

The **Light Chaser Bot** is a small autonomous robot designed to detect a light source and move towards it. The basic idea is to make the bot sense which side has more light and then adjust its movement accordingly.

The bot uses **two LDRs (Light Dependent Resistors)** placed on the left and right sides. Their readings are compared by an **Arduino Uno**. Based on the difference between the two readings, the Arduino controls the motors through a **motor driver**.

The project mainly focuses on combining **sensing, decision making and movement** into one simple autonomous system.

---

## 2. Problem Definition

In a normal manually controlled robot, the direction and movement are controlled by a person. The aim of this project is to reduce this manual control and make the robot respond to its surroundings by itself.

The problem is to design a compact robot that can:

- Detect the presence of a light source.
- Compare the amount of light received from different directions.
- Identify the direction in which the light intensity is higher.
- Turn towards the brighter side.
- Move forward when the light is approximately centered.
- Stop or remain idle when sufficient light is not available.

The final system should be simple to assemble, easy to operate and capable of demonstrating the basic concept of an autonomous light-following robot.

### Main Objective

> **To design and build a small autonomous robot that detects the direction of a light source using LDR sensors and moves towards the brighter side automatically.**

The project also aims to provide practical understanding of:

- Sensors and their readings
- Arduino-based control
- Motor control
- Basic electronic circuits
- Autonomous decision making
- Mechanical movement of a robot
- Integration of hardware and software

---

## 3. Functions of the Bot

The functions describe what the bot is expected to do during operation.

| No. | Function |
|---:|---|
| 1 | Detect the presence of a light source. |
| 2 | Sense the intensity of light using LDRs. |
| 3 | Take readings from the left and right LDRs. |
| 4 | Compare the readings of the two LDRs. |
| 5 | Identify the brighter side. |
| 6 | Turn towards the side receiving more light. |
| 7 | Move approximately straight when both sides receive similar light. |
| 8 | Control the movement of the DC geared motors. |
| 9 | Stop or remain idle when sufficient light is not detected. |
| 10 | Continuously monitor changes in light intensity while moving. |
| 11 | Process the sensor readings using Arduino Uno. |
| 12 | Send suitable control signals to the motor driver. |

---

## 4. Constraints

The following constraints are considered while designing and building the bot.

| No. | Constraint | Target / Requirement |
|---:|---|---|
| 1 | Overall size | Approximately 20 × 15 × 10 cm |
| 2 | Weight | Preferably less than 1 kg |
| 3 | Power source | Battery powered |
| 4 | Battery voltage | Approximately 7.4 V |
| 5 | Operating surface | Smooth and relatively flat |
| 6 | Motor type | DC geared motors |
| 7 | Light sensor | LDR |
| 8 | Controller | Arduino Uno |
| 9 | Chassis | Lightweight and compact |
| 10 | Chassis material | Acrylic sheet or lightweight plastic |
| 11 | Wheel arrangement | Two driven wheels with a support wheel |
| 12 | Approximate operating speed | 0.1–0.2 m/s |
| 13 | Light detection distance | Approximately 1–3 m, depending on the light source |
| 14 | Assembly | Components should be easy to mount and connect |
| 15 | Stability | Bot should remain stable while moving and turning |

> **Note:** The actual performance may vary depending on the LDRs, motors, battery, surface and intensity of the light source.

---

## 5. Basic Working Principle

The Light Chaser Bot works by comparing the amount of light detected by two LDRs.

The two LDRs are positioned so that one mainly senses light from the **left side** and the other from the **right side**.

The general operation is:

1. Both LDRs sense the surrounding light.
2. Arduino reads the values from both sensors.
3. The two readings are compared.
4. If the left LDR detects more light, the bot turns towards the left.
5. If the right LDR detects more light, the bot turns towards the right.
6. If both readings are nearly equal, the bot moves forward.
7. If the light level is too low, the bot can stop or remain idle.
8. The readings are checked continuously while the bot is operating.

### Simple System Flow

```text
             LIGHT SOURCE
                  ↓
          ┌───────────────┐
          │   LDR 1  LDR 2│
          │   Left   Right │
          └───────┬───────┘
                  ↓
          Compare LDR Readings
                  ↓
            Arduino Uno
                  ↓
           Motor Driver
                  ↓
          DC Geared Motors
                  ↓
            Bot Movement

## 6. Decision Logic

The movement of the bot can be understood using the following simple conditions:

| LDR Condition | Bot Response |
|---|---|
| Left LDR > Right LDR | Turn towards the left |
| Right LDR > Left LDR | Turn towards the right |
| Left LDR ≈ Right LDR | Move approximately straight |
| Both LDR readings are very low | Stop / remain idle |

The bot continuously compares the sensor readings so that it can adjust its direction when the position of the light source changes.

This provides the basic decision-making mechanism required for autonomous movement.

---

## 7. Major Components and Their Role

| Component | Purpose in the Project |
|---|---|
| **Arduino Uno** | Reads the LDR values and controls the movement logic. |
| **2 × LDR** | Detect and compare light intensity from two directions. |
| **Motor Driver** | Controls the motors and provides the required current. |
| **2 × DC Geared Motors** | Provide movement to the bot. |
| **Battery** | Provides power to the electronic and motor system. |
| **Wheels** | Allow the bot to move and change direction. |
| **Support Wheel** | Provides balance and support to the chassis. |
| **Chassis** | Holds the motors, sensors, battery and electronic components. |
| **Connecting Wires** | Provide electrical connections between components. |

---

## 8. Input – Processing – Output

The system can be divided into three basic stages.

### Input

The **LDR sensors** detect the intensity of light from the surrounding environment.

### Processing

The **Arduino Uno** receives the sensor readings, compares them and decides the required movement.

### Output

The **motor driver and DC geared motors** execute the movement decided by the Arduino.

### System Flow

```text
INPUT
LDR Sensors
     ↓
PROCESSING
Arduino Uno
     ↓
CONTROL
Motor Driver
     ↓
OUTPUT
DC Geared Motors
     ↓
Bot Movement

