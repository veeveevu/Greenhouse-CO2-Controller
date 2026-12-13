# Greenhouse CO2 Controller

## Overview

The Greenhouse CO2 Controller is an embedded systems project developed using C++ and the Raspberry Pi Pico SDK. The system is designed to monitor and control CO2 levels in a greenhouse environment.

The project uses FreeRTOS to manage concurrent tasks and Modbus for communication between system components.

The project was eventually tested on the test system, which includes the fan and actual sensors, while it was developed in the small-scaled system with simulated sensors. 

Test system

<img width="517" height="589" alt="image" src="https://github.com/user-attachments/assets/0e50ccf6-4e48-4366-a6c7-d4f9ed30daaf" />

Small-scaled simulated system
<img width="848" height="521" alt="image" src="https://github.com/user-attachments/assets/371f5bc0-cd28-4c9c-926d-01c210e39bbc" />


## Technologies

- **Programming language:** C++
- **Microcontroller:** Raspberry Pi Pico
- **Development framework:** Pico SDK
- **Real-time operating system:** FreeRTOS
- **Communication protocol:** Modbus, UART, I2C

## Key Features

- CO2 monitoring and control functionality.
- Differential pressure sensor interfaced via I2C.
- OLED display for system information and sensor readings, using I2C.
- Serial console for adjusting the CO2 setpoint and configuring Wi-Fi credentials via UART.
- Task management and synchronisation using FreeRTOS.
- Communication with external components using Modbus.

## User manual
View the [User Manual](https://github.com/veeveevu/Greenhouse-CO2-Controller/blob/main/UserManual.pdf) for instructions on how to use the system

## Implementation

The software is structured around multiple FreeRTOS tasks, allowing different parts of the system to operate concurrently.

FreeRTOS mechanisms are used to coordinate task execution and handle communication between tasks. Modbus is implemented for communication with external devices.

The project provided practical experience in developing concurrent embedded applications, working with communication protocols and integrating software with hardware.

Project's software implementation are discussed in [Project Documentation](https://github.com/veeveevu/Greenhouse-CO2-Controller/blob/main/ProjectDocumentation.pdf)

## What We Implemented

- Developing embedded applications in C++.
- Working with FreeRTOS and real-time task management.
- Implementing task synchronisation and inter-task communication.
- Using Modbus in an embedded system.
- Integrating software and hardware with the Raspberry Pi Pico SDK.

## Contributors

This project was developed collaboratively by:

- **[Vivian](https://github.com/veeveevu)** – Reading sensor data via Modbus and controlling actuators based on sensor readings.
- **[Anh](https://github.com/anh-tq-huynh)** – Reading data from the differential pressure sensor, developing the system UI and implementing the serial console for system configuration and control.

Both contributors collaborated on the system design, implementation and testing.

## Project Status

Developed as part of our IoT & Embedded Systems studies at Metropolia University of Applied Sciences.
