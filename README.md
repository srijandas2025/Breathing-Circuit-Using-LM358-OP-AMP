
https://github.com/user-attachments/assets/e682b123-9b22-4082-9deb-fddddba55cd7

# LM358 Based LED Breathing Circuit

## Overview

This project is a simple analog LED breathing circuit built around the LM358 dual operational amplifier.

The idea behind this circuit is to create a smooth, gradual fading effect using basic analog components rather than a microcontroller or programmed LED controller.

The LEDs slowly increase and decrease in brightness, producing a breathing-like lighting effect. The circuit is designed to work with commonly available components and can be assembled on a breadboard or a general-purpose PCB.

## How It Works

The LM358 is used as the main control element of the circuit. The resistor-capacitor network helps generate the changing voltage required for the breathing effect.

A BC547 NPN transistor is used to drive the LEDs. The 47µF capacitor and resistor network contribute to the timing and gradual brightness variation.

The 100k potentiometer provides an adjustment point for the circuit.

## Components Required

| Component | Quantity |
|---|---:|
| LM358 Dual Op-Amp | 1 |
| 56kΩ Resistor (1/4W) | 3 |
| 33kΩ Resistor (1/4W) | 1 |
| 100kΩ Resistor | 1 |
| 100kΩ Preset/Potentiometer | 1 |
| 47µF Capacitor (25V) | 1 |
| BC547 NPN Transistor | 1 |
| Red LEDs | 2 Pairs |
| 6–9V DC Power Supply | 1 |

## Circuit Diagram

The circuit diagram is included in this repository for reference during assembly and testing.

## Features

- Analog LED breathing effect
- No microcontroller or programming required
- Built using commonly available electronic components
- Adjustable circuit control using a potentiometer
- Suitable for basic analog electronics experimentation

## Power Supply

The circuit is designed for a 6–9V DC supply.

Check the component polarity and connections before powering the circuit.

## Applications

- Decorative LED lighting
- Ambient lighting projects
- Analog electronics learning
- Basic op-amp experimentation

## Learning Outcomes

This project provides practical experience with:

- LM358 dual operational amplifier
- RC timing networks
- Transistor-based LED driving
- Analog voltage control
- Basic electronic circuit design

## Author

**Srijan Das**

Electronics and Communication Engineering  
Academy of Technology

---

*This project is part of my hands-on exploration of analog electronics and practical circuit design.*
