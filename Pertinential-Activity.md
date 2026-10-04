PERTINENT INFORMATION

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ASUS/AppData/Local/Packages/oice_16_974fa576_32c1d314_36fc/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ASUS/AppData/Local/Packages/oice_16_974fa576_32c1d314_36fc/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:windowtext;
	font-size:10.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	vertical-align:middle;
	border:.5pt solid #CBD2D9;
	background:#E4F1F7;
	mso-pattern:black none;}
.xl66
	{color:windowtext;
	font-size:10.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
.xl67
	{color:windowtext;
	font-size:10.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
-->
</style>
</head>

<body link=blue vlink=purple>


Part | Qty | Mechanisms

-- | -- | --

Arduino Uno / Nano | 1 | Reads   sensors, runs the control logic

LDR (photoresistor) or LM393 LDR module | 2 | Light   sensing; modules add a comparator and digital output [17]

10 k ohm resistors | 2 | Fixed   leg of each LDR voltage divider (not needed for modules)

L298N dual H-bridge motor driver | 1 | Drives   two DC motors; see [10], [11]

DC gear motors with wheels | 2 | Differential   drive

Caster / ball wheel and chassis | 1   set | Mechanical   base

Battery pack (6-9 V) | 1 | Motor   and board power

Jumper wires, breadboard | - | Connections



</body>

</html>

REFERENCE LINKS

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ASUS/AppData/Local/Packages/oice_16_974fa576_32c1d314_36fc/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ASUS/AppData/Local/Packages/oice_16_974fa576_32c1d314_36fc/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:windowtext;
	font-size:10.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
.xl66
	{color:windowtext;
	font-size:10.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
.xl67
	{color:windowtext;
	font-size:10.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	border:.5pt solid #CBD2D9;
	background:#E4F1F7;
	mso-pattern:black none;}
.xl68
	{color:#0563C1;
	font-size:10.0pt;
	text-decoration:underline;
	text-underline-style:single;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
-->
</style>
</head>

<body link=blue vlink=purple>


Title /   Source | No. | Link

-- | -- | --

Arduino Light Following Robot With LDR. Instructables. | [1] | https://www.instructables.com/Arduino-Light-Following-Robot-With-LDR/

Light Following Robot Using Arduino. Instructables. | [2] | https://www.instructables.com/Light-Following-Robot-Using-Arduino/

Simple Light Following Robot using Arduino UNO. CircuitDigest. | [3] | https://circuitdigest.com/microcontroller-projects/light-following-robot

Basic Arduino Robot, Light Seeker!. Instructables. | [4] | https://www.instructables.com/First-Arduino-Robot-Light-Seeker/

Basic Arduino Robot, Light Seeker!. Make It @ Your Library. | [5] | https://makeitatyourlibrary.org/technology/basic-arduino-robot-light-seeker

Arduino Light Tracking Robot with LDR. Hackster.io. | [6] | https://www.hackster.io/marketingmanagerofdattabanur/arduino-light-tracking-robot-with-ldr-d19ed7

Arduino Light Tracking Robot with LDR. Hackaday.io. | [7] | https://hackaday.io/project/179335-arduino-light-tracking-robot-with-ldr

Arduino Nano KY-018: Build a Light-Following Robot. ShillehTek. | [8] | https://shillehtek.com/blogs/news/arduino-nano-ky-018-light-following-robot

Arduino Based Light Following Robot with LDR Sensor.   QuartzComponents. | [9] | https://quartzcomponents.com/blogs/electronics-projects/light-chasing-robot

L298N Motor Driver Module (component reference). components101. | [10] | https://components101.com/modules/l293n-motor-driver-module

L298N Dual H-Bridge Motor Driver - Datasheet/User Guide. Handson   Technology. | [11] | https://ece4873y202008.ece.gatech.edu/sd20f27/L298N-Datasheet.pdf

BEAM robotics. Wikipedia. | [12] | https://en.wikipedia.org/wiki/BEAM_robotics

Miniature Light Tracking BEAM Robot. Hackster.io (news). | [13] | https://www.hackster.io/news/miniature-light-tracking-beam-robot-6020b229a453

Light-Tracking BEAM Robot Head. Instructables. | [14] | https://www.instructables.com/Light-Tracking-BEAM-Robot-Head/

What are BEAM Bots?. Digi-Key Maker.io. | [15] | https://www.digikey.com/en/maker/blogs/2019/what-are-beam-bots

Tiny Solar-Powered Light-Seeking BEAM Bot (mini photopopper).   jpralves.net. | [16] | https://jpralves.net/post/2021/09/30/tiny-solar-powered-light-seeking-beam-bot-mini-photopopper.html

LDR Light Sensor Module (LM393) - vendor/specification listings.   Probots / Robu / Zbotic. | [17] | https://probots.co.in/ldr-sensor-module.html
  |   |  



</body>

</html>
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/ASUS/AppData/Local/Packages/oice_16_974fa576_32c1d314_36fc/AC/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/ASUS/AppData/Local/Packages/oice_16_974fa576_32c1d314_36fc/AC/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:1.0in .75in 1.0in .75in;
	mso-header-margin:.5in;
	mso-footer-margin:.5in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:windowtext;
	font-size:10.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
.xl66
	{color:windowtext;
	font-size:10.0pt;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:center;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
.xl67
	{color:windowtext;
	font-size:10.0pt;
	font-weight:700;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	border:.5pt solid #CBD2D9;
	background:#E4F1F7;
	mso-pattern:black none;}
.xl68
	{color:#0563C1;
	font-size:10.0pt;
	text-decoration:underline;
	text-underline-style:single;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid #CBD2D9;
	white-space:normal;}
-->
</style>
</head>

<body link=blue vlink=purple>


Title /   Source | No. | Link
-- | -- | --
Arduino Light Following Robot With LDR. Instructables. | [1] | https://www.instructables.com/Arduino-Light-Following-Robot-With-LDR/
Light Following Robot Using Arduino. Instructables. | [2] | https://www.instructables.com/Light-Following-Robot-Using-Arduino/
Simple Light Following Robot using Arduino UNO. CircuitDigest. | [3] | https://circuitdigest.com/microcontroller-projects/light-following-robot
Basic Arduino Robot, Light Seeker!. Instructables. | [4] | https://www.instructables.com/First-Arduino-Robot-Light-Seeker/
Basic Arduino Robot, Light Seeker!. Make It @ Your Library. | [5] | https://makeitatyourlibrary.org/technology/basic-arduino-robot-light-seeker
Arduino Light Tracking Robot with LDR. Hackster.io. | [6] | https://www.hackster.io/marketingmanagerofdattabanur/arduino-light-tracking-robot-with-ldr-d19ed7
Arduino Light Tracking Robot with LDR. Hackaday.io. | [7] | https://hackaday.io/project/179335-arduino-light-tracking-robot-with-ldr
Arduino Nano KY-018: Build a Light-Following Robot. ShillehTek. | [8] | https://shillehtek.com/blogs/news/arduino-nano-ky-018-light-following-robot
Arduino Based Light Following Robot with LDR Sensor.   QuartzComponents. | [9] | https://quartzcomponents.com/blogs/electronics-projects/light-chasing-robot
L298N Motor Driver Module (component reference). components101. | [10] | https://components101.com/modules/l293n-motor-driver-module
L298N Dual H-Bridge Motor Driver - Datasheet/User Guide. Handson   Technology. | [11] | https://ece4873y202008.ece.gatech.edu/sd20f27/L298N-Datasheet.pdf
BEAM robotics. Wikipedia. | [12] | https://en.wikipedia.org/wiki/BEAM_robotics
Miniature Light Tracking BEAM Robot. Hackster.io (news). | [13] | https://www.hackster.io/news/miniature-light-tracking-beam-robot-6020b229a453
Light-Tracking BEAM Robot Head. Instructables. | [14] | https://www.instructables.com/Light-Tracking-BEAM-Robot-Head/
What are BEAM Bots?. Digi-Key Maker.io. | [15] | https://www.digikey.com/en/maker/blogs/2019/what-are-beam-bots
Tiny Solar-Powered Light-Seeking BEAM Bot (mini photopopper).   jpralves.net. | [16] | https://jpralves.net/post/2021/09/30/tiny-solar-powered-light-seeking-beam-bot-mini-photopopper.html
LDR Light Sensor Module (LM393) - vendor/specification listings.   Probots / Robu / Zbotic. | [17] | https://probots.co.in/ldr-sensor-module.html
  |   |  



</body>

</html>

