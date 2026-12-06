# dyb-PCB : 4-Bit Binary Adder and Decimal Converter

## Project Overview

This project consists of the design and implementation of a PCB built exclusively using logic gates.

The circuit takes two 4-bit binary numbers as inputs, adds them together, and converts the resulting 5-bit binary number into two decimal digits: units and tens.

The entire process is implemented using combinational logic, without any microcontroller or programmable device.

<img width="900" height="713" alt="dyb-img01" src="https://github.com/user-attachments/assets/fe4826bb-ed0b-4a93-99a9-d9d9e0bf73cd" />

## How It Works

The circuit is divided into two main stages:

### 1. Binary Addition

Two 4-bit binary numbers are provided as inputs:

- **Input 1:** B, C, D, E
- **Input 2:** B, C, D, E

In each input, **E is the least significant bit (LSB)**.

The two numbers are added together, producing a 5-bit binary result:

**A, B, C, D, E**

A is the MSB and E is the LSB.

### 2. Binary-to-Decimal Conversion

The 5-bit binary result is then processed by a combinational logic circuit to obtain its decimal representation.

The output is divided into two decimal digits:

- **Units:** U4, U3, U2, U1
- **Tens:** D2, D1

The outputs are encoded in binary, with the following bit significance:

- **Units:** U4 is the most significant bit, while U1 is the least significant bit.
- **Tens:** D2 is the most significant bit, while D1 is the least significant bit.

This allows the circuit to represent the decimal result using two separate binary-coded digits.

## Inputs and Outputs

| Signal | Description | Width |
|---|---|---|
| B1–E1 | First binary input | 4 bits |
| B2–E2 | Second binary input | 4 bits |
| A–E | Intermediate addition result | 5 bits |
| U4–U1 | Units digit | 4 bits |
| D2–D1 | Tens digit | 2 bits |

## Hardware Architecture

The PCB is entirely based on logic gates, implementing the following functions:

- Binary addition of two 4-bit numbers.
- Carry propagation between bits.
- Conversion of the 5-bit binary result into decimal digits.
- Generation of the units and tens outputs.

No software-based processing is involved: all calculations are performed directly by the hardware.
