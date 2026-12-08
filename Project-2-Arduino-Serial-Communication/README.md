PROJECT 2: SERIAL COMMUNICATION BETWEEN TWO ARDUINO BOARDS

1. Project Overview

This project demonstrates serial communication between two independent Arduino Uno R3 microcontroller boards.

The system consists of a transmitter and a receiver. The transmitter reads inputs from three push buttons and sends corresponding commands to the receiver through UART serial communication.

The receiver interprets the transmitted commands and activates the corresponding LEDs.

2. Aim

To establish serial communication between two Arduino Uno R3 boards and demonstrate data transmission and reception.

3. Objectives

- Configure two Arduino Uno R3 boards for serial communication.
- Interface push buttons with the transmitting Arduino.
- Transmit commands between the two microcontrollers.
- Receive and interpret transmitted data.
- Control LEDs based on received commands.
- Simulate and test the communication system.

4. Components

- Two Arduino Uno R3 boards.
- Three push buttons.
- Three LEDs.
- Three 220-ohm resistors.
- Two breadboards.
- Jumper wires.

5. System Architecture

Transmitter: Arduino 1 reads button inputs and transmits character commands.

Receiver: Arduino 2 receives the commands and activates the corresponding LEDs.

6. Pin Configuration

Transmitter

Component| Pin
Red button| D2
Green button| D3
Yellow button| D4
Serial TX| D1

Receiver

Component| Pin
Red LED| D4
Green LED| D5
Yellow LED| D6
Serial RX| D0

7. Communication Protocol

UART serial communication was implemented using the Arduino Serial library at a baud rate of 9600 bits per second.

The transmitter sends the following character commands:

- R — Red LED
- G — Green LED
- Y — Yellow LED

The receiver reads each incoming character and activates the corresponding LED.

8. Communication Connections

- Transmitter D1 (TX) to Receiver D0 (RX).
- Common ground between both Arduino boards.

9. Simulation Platform

Tinkercad Circuits.

10. Project Files

- "transmitter.ino" — Transmitter source code.
- "receiver.ino" — Receiver source code.
- "Project-2-Report.pdf" — Technical project report.
- "Circuit.png" — Circuit connection screenshot.
- "Simulation-Results.png" — Simulation and testing evidence.

11. Conclusion

The project demonstrates inter-microcontroller communication using UART serial communication. It illustrates how one Arduino can transmit commands and another can receive and execute corresponding output operations.

12. Limitation

The implementation uses wired UART serial communication. It demonstrates transmitter–receiver communication but does not implement wireless transmission.
