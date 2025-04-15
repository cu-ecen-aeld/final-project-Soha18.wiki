Welcome to the final-project-Soha18 wiki!
# Overview
**Smart Industrial Human-Machine Interface (HMI) System**: 

The system reads real-time temperature and humidity data from I2C sensors and displays it via a touchscreen interface developed using Qt. The system also controls a fan through a relay based on threshold logic and manual override. A custom character device driver handles communication between hardware peripherals and the application logic.

<p align="center">
<img src="https://github.com/user-attachments/assets/db948cbc-c506-4f2f-8b61-b781eaccc971" alt="Alt text" width="450"/>
</p>

# Target Build System
Yocto project
# Hardware Platform
raspberry pi 4b

https://github.com/cu-ecen-5013/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi

I will use the Raspberry Pi 4B as primary hardware platform. It has robust community support and is compatible with Yocto through [meta-raspberrypi layer](https://github.com/agherzan/meta-raspberrypi).

📌 Sensors: BME280 (I2C)

📌 Actuator: Relay module connected to GPIO (controlling a fan)

📌 Input: Physical buttons for manual control

📌 Output: 5” SPI or HDMI touchscreen display

### 🔧 Support Plan:
I will include the meta-raspberrypi layer in Yocto build and configure SPI and I2C support via the config.txt and device tree overlays. 

Qt will be included via the meta-qt5 layer.

# Open Source Projects Used
https://www.yoctoproject.org/

https://github.com/agherzan/meta-raspberrypi

# Previously Discussed Content
Yocto project and build systems

Character Device Driver

# New Content
Integration of Qt GUI application with Yocto

Integration of GUI with backend logic through device files and Real-time sensor monitoring 

# Shared Material
[Raspberry Pi Hardware Support](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Support)

[Raspberry Pi Hardware Hints](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Raspberry-Pi-Hardware-Hints) page with DeviceTree information as well as SPI and I2C hardware support instructions.

#  Source Code Organization
Yocto Repository will be hosted at:  
https://github.com/cu-ecen-aeld/final-project-Soha18

# Team project members:
Soha18

# Schedule Page

https://github.com/cu-ecen-aeld/final-project-Soha18/wiki/Final-Project-Assignment-Schedule-Page