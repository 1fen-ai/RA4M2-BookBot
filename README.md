# RA4M2-BookBot
Intelligent book grabbing and automatic sorting system based on Renesas RA4M2 microcontroller and OpenMV machine vision.
This embedded competition project uses RA4M2 as main controller, combined with OpenMV vision, servo manipulator and line-tracking chassis to realize automatic book identification, grabbing and sorting.
OpenMV detects book markers and sends category commands via UART
RA4M2 generates PWM signals to control manipulator and mobile chassis
RGB LED indicates idle, target-locked and fault status
Hardware
Main MCU: Renesas RA4M2
Vision Module: OpenMV Camera
Actuators: Multi-axis servo arm, TB6612 tracked chassis, grayscale line sensors
Indicator: RGB LED
Development Environment
Main firmware: e² Studio with FSP Library (C language)
Vision code: OpenMV IDE
Operation Guide
Flash firmware to RA4M2 and vision script to OpenMV separately
Power on: slow green blink for idle standby
After book recognition, solid color light on; robot grabs and delivers books
Fast red blink for system errors
File Structure
plaintext
RA4M2-Vision-Book-Sorter/
├── ra4m2_firmware/      # Source code for RA4M2
├── openmv_script/       # OpenMV vision program
├── docs/                # Wiring diagrams & project report
└── README.md
License
MIT License
