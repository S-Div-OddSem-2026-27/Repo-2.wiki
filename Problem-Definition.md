# PROBLEM DEFINITION

## 1. Objective

The main objective of the project is to design and develop a simple, compact, and low-cost autonomous **Light Chaser Bot** that can detect and follow a light source.

The project aims to demonstrate the practical application of **LDR sensors, Arduino-based control, and DC geared motors** in an autonomous robotic system.

It also aims to achieve:

- Reliable light detection
- Appropriate directional movement
- Low power consumption
- Easy assembly
- Safe operation
- Compact design
- Low-cost implementation

The overall design should remain within the specified **size, weight, performance and budget constraints**.

---

## 2. Constraints

The Light Chaser Bot should satisfy the following constraints:

| Parameter | Requirement |
|---|---|
| **Approximate Size** | 0.6 × 0.5 × 0.3 ft |
| **Maximum Weight** | Less than 1 kg |
| **Operating Speed** | Approximately 0.1–0.2 m/s |
| **Battery** | 7.4 V rechargeable battery |
| **Light Sensors** | LDR sensors |
| **Operating Surface** | Smooth and flat surface |
| **Estimated Budget** | Not more than ₹1,600 |
| **Light Detection Distance** | Approximately 1–3 m |
| **Operating Environment** | Suitable for indoor demonstration |

The dimensions, weight, speed, power supply, operating surface, cost and light detection range should be considered while designing and building the prototype.

---

## 3. Functions

The Light Chaser Bot should perform the following functions:

| No. | Function |
|---:|---|
| 1 | Detect light using two LDR sensors. |
| 2 | Measure the light intensity detected from the left and right sides. |
| 3 | Continuously compare the readings of the left and right LDR sensors. |
| 4 | Identify the side receiving greater light intensity. |
| 5 | Turn towards the brighter side. |
| 6 | Move forward when the light source is approximately ahead. |
| 7 | Stop or remain stationary when sufficient light is not detected. |
| 8 | Process the LDR readings using an Arduino microcontroller. |
| 9 | Control the DC geared motors through a motor driver. |
| 10 | Respond to changes in the direction of the light source. |

### Main Components Used

| Component | Function |
|---|---|
| **Two LDR Sensors** | Detect and compare light intensity |
| **Arduino Microcontroller** | Processes sensor readings and makes movement decisions |
| **Motor Driver** | Controls the DC geared motors |
| **DC Geared Motors** | Provide movement and directional control |
| **7.4 V Rechargeable Battery** | Supplies power to the system |

---

## 4. Problem Definition

Design and develop a compact, low-cost **Light Chaser Bot** that uses two LDR sensors to detect the direction and intensity of a light source and automatically moves towards the brighter light.

An **Arduino microcontroller** processes the sensor readings and controls the **DC geared motors** through a motor driver.

The bot should be lightweight, safe, easy to assemble, and suitable for **indoor demonstration and educational purposes**.

The proposed design should satisfy the specified constraints related to **size, weight, speed, power supply, operating surface, light detection distance and budget**, while providing reliable directional movement towards the light source.

---

## 5. System Overview

The Light Chaser Bot follows a simple sensing and control process:

**Light Source → LDR Sensors → Arduino → Motor Driver → DC Geared Motors → Bot Movement**

The two LDR sensors detect the light intensity from different directions. The Arduino compares their readings and determines the direction in which the bot should move.

| Sensor Condition | Expected Response |
|---|---|
| Left LDR detects more light | Turn towards the left |
| Right LDR detects more light | Turn towards the right |
| Both LDRs detect approximately equal light | Move forward |
| Sufficient light is not detected | Stop or remain stationary |

This system allows the bot to detect, process and respond to the light source without continuous manual control.



 Question–Answer and Requirement Check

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