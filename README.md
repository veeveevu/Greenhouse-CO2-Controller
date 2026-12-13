# Greenhouse CO2 Controller

## Overview

The Greenhouse CO2 Controller is an embedded systems project developed using C++ and the Raspberry Pi Pico SDK. The system is designed to monitor and control CO2 levels in a greenhouse environment.

The project uses FreeRTOS to manage concurrent tasks and Modbus for communication between system components.

## Technologies

- **Programming language:** C++
- **Microcontroller:** Raspberry Pi Pico
- **Development framework:** Pico SDK
- **Real-time operating system:** FreeRTOS
- **Communication protocol:** Modbus, UART, I2C

## Key Features

- CO2 monitoring and control functionality.
- Differential pressure sensor controlled with I2C.
- Visualisation via OLED with I2C.
- Control CO2 setpoint and enter WIFI credentials with serial console enabled by UART.
- Task management and synchronisation using FreeRTOS.
- Communication between tasks using RTOS synchronisation mechanisms.
- Modbus communication with external components.
- Hardware and software integration using the Raspberry Pi Pico SDK.

## User manual
Check [User Manual](https://github.com/veeveevu/Greenhouse-CO2-Controller/blob/main/UserManual.pdf)

## Implementation

The software is structured around multiple FreeRTOS tasks, allowing different parts of the system to operate concurrently.

FreeRTOS mechanisms are used to coordinate task execution and handle communication between tasks. Modbus is implemented for communication with external devices.

The project provided practical experience in developing concurrent embedded applications, working with communication protocols and integrating software with hardware.

Project's software implementation are discussed in [Project Documentation](https://github.com/veeveevu/Greenhouse-CO2-Controller/blob/main/ProjectDocumentation.pdf)

## What We Learned

- Developing embedded applications in C++.
- Working with FreeRTOS and real-time task management.
- Implementing task synchronisation and inter-task communication.
- Using Modbus in an embedded system.
- Integrating software and hardware with the Raspberry Pi Pico SDK.

## Project Status

Developed as part of our IoT & Embedded Systems studies at Metropolia University of Applied Sciences.
