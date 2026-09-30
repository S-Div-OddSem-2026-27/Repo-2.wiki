 INTRODUCTION

A light chaser bot is a small autonomous robot that senses where light is coming from and steers
toward it. The classic version uses two or three light-dependent resistors (LDRs) mounted on the left,
right and (optionally) front of a two-wheeled chassis. A microcontroller compares the sensor
readings and drives the motors so that the robot turns toward the brighter side and drives straight
when both sides are balanced
This report explains how the robot works, lists the parts and circuit needed to build one, provides a
reference sketch, and then compares the design against existing solutions found online and in the
literature: beginner Arduino builds ,analogue BEAM photovores, dual-axis solar trackers that use the same sensing ideA, and camera-based light or laser-spot trackers. 
  
INFORMATION SOURCES SEARCHED

Information for this project was gathered primarily from maker/DIY project-sharing platforms (Instructables, Hackster.io, Hackaday.io), electronics tutorial and documentation sites (CircuitDigest, QuartzComponents, ShillehTek, components101), vendor/specification pages for the electronic components involved, and a general reference source (Wikipedia) for the analogue "BEAM robotics" design tradition. These sources were chosen because they document complete builds – including bill of materials, wiring, and working code – rather than only theoretical descriptions, which is important for verifying that a proposed component or mechanism actually works in practice.

EXISTING SOLUTIONS TO THE PROBLEM

Two broad families of existing solutions were identified for building a robot that senses a light source and moves toward it:
•Analogue / BEAM-style photovores – the older approach, using discrete transistors, comparators, and an energy-storage capacitor directly wired to photodiodes or LDRs, with no microcontroller at all. Motion is a direct, reflexive response to the sensor signal (a "stimulus–response" circuit), which keeps the design extremely simple and low-power but makes the behaviour hard to tune or extend.
•Microcontroller-based light-following robots – the approach used by nearly all recent DIY builds reviewed here. A microcontroller reads one or more LDR sensors (bare or as LM393-comparator modules), compares their light levels in software, and drives a motor-driver IC that in turn powers two geared DC motors in a differential-drive arrangement, steering the chassis toward the brighter sensor.
The reviewed builds converge on a common architecture: LDR sensor(s) → microcontroller → motor driver → geared DC motors → wheels/chassis. This recurring pattern across independent projects is a strong signal that it is the practical route for a student-built light chaser bot, and it forms the basis of the component.

DIY PROJECT REFERENCES

At least 15 project pages related to light-following/light-seeking robots and their core components were reviewed. They are listed here and cited in full in the Reference section:
•	Instructables: Arduino Light Following Robot With LDR
•	Instructables: Light Following Robot Using Arduino (3-LDR version)
•	CircuitDigest: Simple Light Following Robot using Arduino UNO
•	Instructables: Basic Arduino Robot, Light Seeker! (Photovore)
•	Make It @ Your Library: Basic Arduino Robot, Light Seeker!
•	Hackster.io: Arduino Light Tracking Robot with LDR
•	Hackaday.io: Arduino Light Tracking Robot with LDR
•	ShillehTek: Arduino Nano + KY-018, Build a Light-Following Robot
•	QuartzComponents: Arduino Based Light Following Robot with LDR Sensor
•	components101: L298N Motor Driver Module (component reference)
•	Handson Technology: L298N Dual H-Bridge Datasheet
•	Wikipedia: BEAM robotics (phototropes / photovores)
•	Hackster.io (Jeremy Cook): Miniature Light Tracking BEAM Robot
•	Instructables (Jack Spiggle): Light-Tracking BEAM Robot Head
•	Digi-Key Maker.io: What are BEAM Bots?
•	jpralves.net: Tiny Solar-Powered Light-Seeking BEAM Bot (mini photopopper)


COMPONENTS AND SUB COMPONENTS NEEDED

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->

<div style='direction:ltr'>


SL NO | Electronics | Mechanical | Working Mechanism Identified | Links
-- | -- | -- | -- | --
1 | Arduino UNO | — | Reads sensor values, processes the light-direction   decision and sends motor-control signals. | Arduino UNO Documentation
2 | LDR Sensors ×2 | — | Detects light intensity on the left and right sides   for comparison. | IIT Madras — LDR Lecture
3 | L298N Motor Driver | — | Dual-bridge motor driver controls DC motor   direction; speed can be controlled through driver inputs/PWM. | L298N Component Reference
4 | Battery ~7.4 V | — | Provides power for the robot system. | Project specification
5 | Wires, switch & connectors | — | Provides electrical interconnection and power   switching. | Project specification
6 | — | DC geared motors ×2 | Converts electrical energy into rotary motion to   drive the robot. | CircuitDigest — Light Following   Robot
7 | — | Chassis & wheels | Provides the physical structure and ground contact   for movement on a smooth, flat surface. | Project specification
8 | Resistors / LDR interface | — | An LDR can be used in a sensor   circuit/voltage-divider arrangement so the controller can obtain a   light-dependent electrical signal. | NPTEL — Light Sensors



</div>

<!--EndFragment-->
</body>

</html>
SL NO	Electronics	Mechanical	Working Mechanism Identified 	Links
1Arduino UNO	—	Reads sensor values, processes the light-direction decision and sends motor-control signals.	[Arduino UNO Documentation](https://docs.arduino.cc/hardware/uno-rev3/)
2LDR Sensors ×2	—	Detects light intensity on the left and right sides for comparison.	[IIT Madras — LDR Lecture](https://www.youtube.com/watch?v=Qq4NgF8if4I)
3L298N Motor Driver	—	Dual-bridge motor driver controls DC motor direction; speed can be controlled through driver inputs/PWM.	[L298N Component Reference](https://www.electronicscomp.com/l298n-ic)
4Battery ~7.4 V	—	Provides power for the robot system.	Project specification
5Wires, switch & connectors	—	Provides electrical interconnection and power switching.	Project specification
6	—	DC geared motors ×2	Converts electrical energy into rotary motion to drive the robot.	[CircuitDigest — Light Following Robot](https://circuitdigest.com/microcontroller-projects/light-following-robot)
7	—	Chassis & wheels	Provides the physical structure and ground contact for movement on a smooth, flat surface.	Project specification
8	Resistors / LDR interface	—	An LDR can be used in a sensor circuit/voltage-divider arrangement so the controller can obtain a light-dependent electrical signal.	[NPTEL — Light Sensors](https://nptel.ac.in/courses/108/105/108105184/)

DIRECT SOLUTIONS AVAILABLE

Three representative complete builds illustrate the range of direct solutions available:
•Simple Light Following Robot (CircuitDigest) – uses two LDR sensor modules, an Arduino UNO, and an MX1508 motor driver to steer a two-wheeled chassis toward a hand-held flashlight, giving a minimal, low-cost reference build.
•Arduino Light Tracking Robot with LDR (Hackster.io / Hackaday.io) – a DIY-chassis build using an L293D/L298N-class driver and calibratable LDR modules with onboard potentiometers, illustrating a slightly more robust sensor-calibration approach.
•Miniature Light Tracking BEAM Robot (Hackster.io / Instructables, Jack Spiggle) – a solar-powered, microcontroller-free build using discrete transistors, photodiodes, and an energy-storage capacitor, illustrating the alternative analogue "photovore" family.
These differ mainly in whether steering is computed in software (microcontroller-based) or emerges directly from an analogue circuit (BEAM-style), and in the number/placement of light sensors used; the two microcontroller-based builds share the same electronics core (LDR sensor(s) + Arduino + motor driver + geared DC motors).

COST ESTIMATION FOR THE EXISTING SOLUTIONS

Approximate per-unit prices for the core electronic components, drawn from vendor listings found during this search, are summarised below. These are indicative only – actual prices vary by region, supplier, and currency, and should be re-verified against local/online market observations (Section 7) before being used in a final budget.


