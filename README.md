# Smart Parking Garage Gate System

FreeRTOS-based embedded gate control system built around the `TM4C123GH6PM Tiva-C` microcontroller to simulate a smart parking garage entrance with driver inputs, security override, limit sensing, obstacle detection, and LED-based gate status indication.

## Overview

This project implements a real-time embedded garage gate controller using `FreeRTOS`. The system models an automated parking gate that can be operated from both a driver panel and a security panel while maintaining safe behavior under conflicting commands and obstacle events.

The design is simulator-based, with gate motion represented using onboard LEDs and user inputs mapped through the development environment peripherals.

## Main Features

- Driver open and close control
- Security open and close control
- Manual press-and-hold operation
- One-touch automatic operation
- Open and closed limit handling
- Obstacle detection and safety response
- Conflict handling between competing input sources
- Shared state protection with a mutex
- Task coordination through queues and semaphores

## Platform And Tools

- `TM4C123GH6PM Tiva-C` microcontroller
- `FreeRTOS`
- `Keil uVision` simulator environment

## Software Architecture

The project is organized as a real-time multitasking system with dedicated tasks for core responsibilities:

- `Input Task`
  Reads and debounces GPIO inputs from driver controls, security controls, limits, and obstacle signals.

- `Gate Control Task`
  Implements the finite state machine and applies movement logic, priority rules, and transitions.

- `LED Control Task`
  Updates LED outputs to reflect the current gate condition.

- `Safety Task`
  Handles obstacle events and can preempt normal gate control flow when protection logic is required.

- `Status / Shared State Handling`
  Uses a mutex-protected shared state structure to avoid race conditions during concurrent access.

## Inter-Task Communication

The report describes the use of:

- `Command Queue`
  Used to transfer validated input events to the control logic.

- `Binary Semaphores`
  Used for open-limit and closed-limit event signaling.

- `Mutex`
  Used to protect shared gate state and synchronize writes and reads across tasks.

## Gate Behavior

The system behavior is modeled using a finite state machine with states such as:

- `IDLE_CLOSED`
- `IDLE_OPEN`
- `OPENING`
- `CLOSING`
- `STOPPED_MIDWAY`
- `REVERSING`

Security commands are prioritized over driver commands, and conflicting inputs are handled safely.

## Included Files

- `documentation/advanced-embedded-document.pdf`
  Full report covering architecture, RTOS design, synchronization, and control logic.

- `assets/images/system-architecture.png`
  Uploaded system architecture and task/data-flow diagram.

## Architecture Diagram

![System architecture](assets/images/system-architecture.png)

## Documentation

- [Advanced Embedded Project Report](documentation/advanced-embedded-document.pdf)

## Notes

This repository currently contains the project report and project architecture image provided for the smart parking garage gate system.
