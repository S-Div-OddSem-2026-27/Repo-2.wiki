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