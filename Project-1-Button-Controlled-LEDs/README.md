PROJECT 1: BUTTON-CONTROLLED LED SYSTEM

1. Project Overview

This project demonstrates the use of an Arduino Uno R3 to control LEDs through physical push-button inputs.

The system uses three push buttons to control three LEDs independently. Each button is programmed to activate its corresponding LED when pressed.

2. Aim

To design and simulate a button-controlled LED system using Arduino programming.

3. Objectives

- Interface push buttons with an Arduino Uno R3.
- Configure digital input and output pins.
- Write an Arduino C++ program to detect button presses.
- Control LEDs based on button input signals.
- Simulate and test the circuit.

4. Components

- Arduino Uno R3
- Three push buttons
- Three LEDs
- Three 220-ohm resistors
- Jumper wires

5. Pin Configuration

Component| Arduino Pin
Button 1| D2
Button 2| D3
Button 3| D4
Red LED| D8
Green LED| D9
Yellow LED| D10

6. Working Principle

The Arduino continuously monitors the states of the three push buttons. When a button is pressed, the corresponding digital input changes state, causing the Arduino to activate the associated LED.

The LED remains illuminated while the button is pressed and switches off when the button is released.

7. Simulation Platform

Wokwi Arduino Simulator.

8. Project Files

- "sketch.ino" — Arduino source code.
- "Project-1-Report.pdf" — Technical project report.
- "Circuit.png" — Circuit connection screenshot.
- "Simulation-Results.png" — Simulation and testing evidence.

9. Conclusion

The project demonstrates practical applications of digital input/output interfacing and Arduino programming in controlling electronic components.
