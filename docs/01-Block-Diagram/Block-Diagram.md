---
title: Individal Block Diagram
tags:
- tag1
- tag2
---

## Overview
This Block Diagram shows the lighting sensor of Team MonCo's plant monitor system. It uses a lighting sensor to determine whether or not the plant is recieving enough light, and then communicates with a teammate's board to move a shade to increase or decrease the light level.

The Block Diagram shows the critical wiring of components to the microcontroller, as well as the microcontroller peripherals, to document the necessary details of the system for communication and replication purposes.

>This block diagram fulfills the course and product requirements by exhibiting both an analog sensing and bidirectional motor subsystem to sense light hitting the plant and then moving a lamp shade up and down. 

>The first subsystem has the light sensor, which must be fed through an op-amp to clean unwanted noise in the buffer and amplify the signal to become rail-to-rail for easier reading of different levels by the PIC. This then enters an ADC to convert the analog sensed signal to digital bits representing the voltage, or in other words the light delivered to the plant. These bits are then communicated through GPIO pins to the next board.

>The second subsystem uses an H-bridge to drive a motor back and forth based on which GPIO pin is recieving a signal from the first board. This helps keep the plant in the appropriate amount of light by ensuring the light sensor continues to read the optimal amount of light hitting the plant. 

## Block Diagram

![Indivial Block diagram ](EGR304_Block_Diagram.png)
**Figure 1:** Team MonCo Light Sensor Block Diagram

**draw.io source files:**
[draw.io Diagram](https://drive.google.com/file/d/1BznkUa1by3xQgYbDyQd3GJP6zFWMoI7X/view?usp=sharing)