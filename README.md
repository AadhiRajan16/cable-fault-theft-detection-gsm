# cable-fault-theft-detection-gsm
Microcontroller-based communication cable fault and theft alert system with GSM SMS notifications.
# Communication Cable Fault Detector and Theft Control System

Microcontroller-based monitoring system designed to detect cable cuts, tampering, or voltage/current drops and trigger local indicators plus real-time GSM SMS alerts.

## Overview
Manual cable inspection is slow and misses theft as it happens. This project monitors cable continuity/voltage continuously, compares readings against a threshold, and sends an alert when a fault occurs.

## System Architecture
- **Sensing Unit:** Voltage divider / current sensing circuit on the cable line
- **Processing Unit:** IC microcontroller (8051 / AT89C51 / PIC family)
- **Communication Unit:** GSM module (SIM800L / SIM900A) over UART for SMS alerts
- **Local Output:** Status LED / optional display indicator and backup power support

## Software & Tooling
- **Language:** C / Embedded C
- **IDEs & Simulation:** Keil µVision / MPLAB X, Proteus (optional circuit checks)

## Reported / Target Benchmarks (from coursework report)
- **Detection time:** ~0.7 s
- **SMS alert delivery:** < 1 s (network-dependent)
- **Reported accuracy:** ~98–99% under test conditions

## Repository Layout
- `firmware/` — Embedded C source and notes
- `hardware/` — Wiring/interface notes and hardware photos
- `docs/` — Block flow and testing notes
