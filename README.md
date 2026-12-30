# STM32-Based Common Cathode Seven-Segment Display Using 74HC595

## Project Overview

This project demonstrates the interfacing of a Common Cathode Seven-Segment Display with an STM32 microcontroller using the 74HC595 Serial-In Parallel-Out (SIPO) shift register.

The STM32 microcontroller transmits serial data to the 74HC595 shift register, which converts it into parallel outputs to control the individual segments of the seven-segment display.

This implementation explores shift register communication, GPIO control, bit manipulation, and numerical display interfacing using Embedded C.

## Project Objectives

- Interface a seven-segment display with STM32 using the 74HC595 shift register.
- Understand serial-to-parallel data conversion.
- Reduce the number of GPIO pins required for display control.
- Implement common cathode segment encoding.
- Display numerical digits through Embedded C programming.

## Hardware Components

- STM32 Microcontroller
- 74HC595 Shift Register
- Common Cathode Seven-Segment Display
- Current-Limiting Resistors
- Connecting Wires
- Power Supply

## Software and Development Tools

- STM32CubeIDE
- STM32CubeMX
- Embedded C
- Proteus Design Suite

## Working Principle

The STM32 microcontroller sends serial data to the 74HC595 shift register using three control signals:

1. **SER (DS):** Serial data input.
2. **SRCLK (SHCP):** Shift register clock.
3. **RCLK (STCP):** Storage register clock (latch).

The 74HC595 receives the serial data and converts it into eight parallel output signals. These outputs control the seven individual segments and the decimal point of the display.

In a Common Cathode configuration, the common cathode terminal is connected to GND. A HIGH logic level at an individual segment activates that segment.

## Implementation

- Configured STM32 GPIO pins for shift register interfacing.
- Implemented serial data transmission using Embedded C.
- Generated hexadecimal segment patterns for numerical digits.
- Transmitted segment data through the 74HC595.
- Controlled the seven-segment display using parallel outputs.
- Verified the circuit operation through Proteus simulation.

## Key Learning Outcomes

- STM32 GPIO configuration and control.
- 74HC595 shift register interfacing.
- Serial-to-parallel data conversion.
- Bitwise operations and hexadecimal encoding.
- Common cathode display interfacing.
- Embedded C programming and debugging.

## Project Result

Successfully implemented and simulated a Common Cathode Seven-Segment Display controlled by an STM32 microcontroller through a 74HC595 shift register.

## Conclusion

This project provided practical experience in interfacing external digital hardware with an STM32 microcontroller. It strengthened my understanding of shift register operation, serial data transmission, and digital display control using Embedded C.

## Project Demo

https://drive.google.com/drive/folders/1-WLfAUeBnIP9B8iIxiwwvsPzvig6JX3E?usp=sharing

