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

## 6. Decision Logic

The movement of the bot is decided by comparing the readings received from the two LDR sensors. The Arduino continuously checks the difference between the left and right LDR values and gives the required command to the motor driver.

| LDR Condition | Bot Response |
|---|---|
| Left LDR receives more light than Right LDR | Bot turns towards the left |
| Right LDR receives more light than Left LDR | Bot turns towards the right |
| Both LDRs receive approximately equal light | Bot moves approximately straight |
| Both LDR readings are very low | Bot stops or remains idle |

The sensor readings are continuously monitored so that the bot can adjust its direction when the position of the light source changes.

This decision logic forms the basic control mechanism of the autonomous Light Chaser Bot.

---

## 7. Major Components and Their Role

The Light Chaser Bot consists of electronic, mechanical and power components. Each component has a specific role in sensing, processing or movement.

| Component | Purpose in the Project |
|---|---|
| **Arduino Uno** | Reads the LDR values, compares the readings and controls the movement of the bot. |
| **2 × LDR** | Detect and compare the intensity of light from the left and right sides. |
| **Motor Driver** | Controls the DC motors and provides the required current for their operation. |
| **2 × DC Geared Motors** | Provide the required movement and turning of the bot. |
| **Battery** | Supplies electrical power to the Arduino, motor driver and motors. |
| **Wheels** | Allow the bot to move and change its direction. |
| **Support Wheel** | Provides additional balance and support to the bot. |
| **Chassis** | Holds and supports the motors, sensors, battery and other components. |
| **Connecting Wires** | Provide electrical connections between the different components. |

### Component Interaction

The components work together in the following sequence:

**LDR Sensors → Arduino Uno → Motor Driver → DC Geared Motors → Bot Movement**

---

## 8. Input – Processing – Output

The working of the Light Chaser Bot can be divided into three main stages: **Input, Processing and Output**.

### Input

The two LDR sensors act as the input of the system. They detect the amount of light falling on them from the surrounding environment.

### Processing

The Arduino Uno receives the LDR readings and compares the light intensity detected by the left and right sensors. Based on the difference between the readings, it decides whether the bot should move straight, turn left, turn right or stop.

### Output

The Arduino sends control signals to the motor driver. The motor driver then controls the DC geared motors according to the required movement.

### System Flow

| Stage | Component | Function |
|---|---|---|
| **Input** | LDR Sensors | Detect light intensity |
| **Processing** | Arduino Uno | Compare readings and make a movement decision |
| **Control** | Motor Driver | Control the motors according to Arduino signals |
| **Output** | DC Geared Motors | Produce the required movement |

### Overall System Flow

**Light Source → LDR Sensors → Light Intensity Comparison → Arduino Uno → Motor Driver → DC Geared Motors → Bot Movement**

---

## 9. Question–Answer and Requirement Check

The following questions are used to check the important requirements of the Light Chaser Bot. Each question is classified as a **Function, Constraint or Objective** depending on what it represents.

| No. | Question | Answer | Function | Constraint | Objective |
|---:|---|---|:---:|:---:|:---:|
| 1 | What is the main aim of the Light Chaser Bot? | To move towards a light source. | No | No | Yes |
| 2 | Which sensor is used to detect light? | LDR (Light Dependent Resistor). | Yes | No | No |
| 3 | How many LDRs can be used in a simple bot? | Two LDRs can be used. | Yes | No | No |
| 4 | What does the bot detect? | The intensity and direction of light. | Yes | No | No |
| 5 | Should the bot be easy to assemble? | Yes, it should have a simple and practical design. | No | Yes | No |
| 6 | Why should the bot be small in size? | To keep it compact and easy to handle. | No | Yes | No |
| 7 | What provides power to the bot? | A battery. | No | Yes | No |
| 8 | What is the role of Arduino? | It processes the LDR readings and controls the motors. | Yes | No | No |
| 9 | What type of surface should the bot preferably operate on? | A smooth and relatively flat surface. | No | Yes | No |
| 10 | What is the main purpose of the control system? | To guide the bot towards the light source. | Yes | No | Yes |
| 11 | What type of motors are used? | DC geared motors. | Yes | No | No |
| 12 | What controls the motors? | A motor driver controlled by Arduino. | Yes | No | No |
| 13 | What should be the approximate bot size? | Around 20 × 15 × 10 cm. | No | Yes | No |
| 14 | What should be the maximum weight? | Preferably less than 1 kg. | No | Yes | No |
| 15 | What should be the approximate bot speed? | Around 0.1–0.2 m/s. | No | Yes | No |
| 16 | What battery voltage can be used? | Approximately 7.4 V. | No | Yes | No |
| 17 | What type of surface should the bot operate on? | Smooth and flat surface. | No | Yes | No |
| 18 | What is the approximate light detection distance? | Around 1–3 m, depending on the light source. | Yes | Yes | No |
| 19 | What should the bot do in low or no light? | Stop or remain idle. | Yes | No | No |
| 20 | What happens when one LDR receives more light? | The bot turns towards the brighter side. | Yes | No | Yes |
| 21 | What is the purpose of using two LDRs? | To compare light intensity from both sides. | Yes | No | No |
| 22 | What happens when both LDRs receive approximately equal light? | The bot moves approximately straight. | Yes | No | Yes |
| 23 | How does the bot decide which direction to turn? | It compares the readings of the two LDRs. | Yes | No | No |
| 24 | What is the working principle of an LDR? | Its resistance changes according to the amount of light falling on it. | Yes | No | No |
| 25 | What type of controller can be used? | Arduino Uno. | Yes | No | No |
| 26 | Why is a motor driver required? | To control the motors and provide the required current. | Yes | Yes | No |
| 27 | How many wheels can the bot have? | Two driven wheels and one support wheel. | No | Yes | No |
| 28 | What is used to support the bot? | A lightweight chassis. | No | Yes | No |
| 29 | What material can be used for the chassis? | Acrylic sheet or lightweight plastic. | No | Yes | No |
| 30 | What is the approximate chassis size? | About 20 × 15 cm. | No | Yes | No |

---

## 10. Expected Outcome and Final Requirement

### Expected Outcome

At the end of the project, the Light Chaser Bot is expected to demonstrate the following:

- Detect a nearby light source using two LDR sensors.
- Detect changes in light intensity from different directions.
- Compare the readings received from the two LDRs.
- Identify the side receiving more light.
- Turn towards the brighter side.
- Move approximately straight when both LDRs receive similar light.
- Stop or remain idle when the detected light level is very low.
- Continuously adjust its movement according to changes in the light source.

The project demonstrates how **sensors, a microcontroller and motors** can be combined to create a simple autonomous robotic system.

### Function–Constraint–Objective Summary

| Category | Main Requirements |
|---|---|
| **Functions** | Detect light, compare LDR readings, identify the brighter direction, turn towards the light, move forward and control the motors. |
| **Constraints** | Size, weight, battery voltage, operating surface, motor requirements, stability, component availability and ease of assembly. |
| **Objective** | To build a compact autonomous robot that detects the direction of a light source and moves towards it. |

### Final Requirement Statement

The Light Chaser Bot should be a **compact, lightweight and autonomous system** capable of sensing light using two LDRs and responding to the difference in light intensity.

The system should use the sensor readings to decide the direction of movement and control the DC geared motors through the motor driver.

The final prototype should be simple to assemble, stable during movement and capable of demonstrating the basic working concept of an autonomous light-following robot.

### Overall Project Requirement

**Sense → Compare → Decide → Move**

The complete system should follow this basic cycle continuously so that the bot can respond to the position of the light source.

## 11. Conclusion

The Light Chaser Bot combines light sensing, Arduino-based decision making and motor control to achieve autonomous movement towards a light source.

| Aspect | Conclusion |
|---|---|
| **Problem Addressed** | Developed a simple robotic system that can detect and move towards a light source. |
| **Sensing** | Two LDRs are used to detect and compare light intensity from different directions. |
| **Processing** | Arduino Uno processes the LDR readings and determines the required movement. |
| **Decision Making** | The bot compares the left and right LDR readings to decide whether to move straight, turn left or turn right. |
| **Motor Control** | A motor driver controls the DC geared motors according to the commands received from Arduino. |
| **Movement** | The bot moves towards the side receiving greater light and moves approximately straight when both readings are similar. |
| **Power** | A battery provides the required electrical power for the system. |
| **Design** | The bot is designed to be compact, lightweight, stable and easy to assemble. |
| **Expected Result** | The prototype should be able to detect a light source and automatically adjust its direction towards it. |
| **Overall Outcome** | The project demonstrates the basic integration of sensors, microcontroller programming, motor control and mechanical movement in an autonomous robot. |

### Final Conclusion

The Light Chaser Bot provides a simple example of how a robot can **sense its environment, process information and take an appropriate action without continuous human control**. The project brings together basic concepts of electronics, programming and mechanical systems in a practical application.

**Sense → Process → Decide → Move**