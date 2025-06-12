Welcome to the final-project-Soha18 wiki!
# Overview
**Smart Industrial Human-Machine Interface (HMI) System**: 

The system reads real-time temperature, pressure and humidity data from I2C sensor (BME280) and displays it via a touchscreen interface on custom GUI panel developed using Qt. The system also controls a fan through a relay based on threshold logic and manual override. A custom device driver for the touchscreen as DTB overlay and character device driver handles communication between hardware peripherals and the application logic.

<p align="center">
<img src="https://github.com/cu-ecen-aeld/final-project-Soha18/blob/main/project_diagram.jpg" alt="Project Diagram" width="450" />
</p>

# Target Build System
Yocto project
# Hardware Platform
Raspberry Pi 3 B+

https://github.com/cu-ecen-5013/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi

I will use the Raspberry Pi 3 B+ as primary hardware platform. It has robust community support and is compatible with Yocto through [meta-raspberrypi layer](https://github.com/agherzan/meta-raspberrypi).

📌 Sensors: BME280 (I2C)

📌 Actuator: 1-Channel active-low Relay module connected to GPIO (controlling a fan)

📌 Input: Physical buttons for manual control

📌 Output: 3.5” SPI / HDMI touchscreen display

### 🔧 Support Plan:
I will include the meta-raspberrypi layer https://github.com/agherzan/meta-raspberrypi in Yocto build and configure SPI and I2C support via the config.txt and device tree overlays. 

Qt will be included via the meta-qt5 layer.
https://github.com/meta-qt5/meta-qt5.git

# Open Source Projects Used
https://www.yoctoproject.org/

https://github.com/agherzan/meta-raspberrypi

https://github.com/meta-qt5/meta-qt5.git

# Previously Discussed Content
Yocto project and build systems

Character Device Driver: assignment-8 https://github.com/cu-ecen-aeld/assignment-8-Soha18.git

# New Content
Not discussed in the course: 

Integration of Qt GUI application with Yocto

Integration of GUI with backend logic through device files (DTB overlay), Real-time sensor monitoring and GPIO interfacing using libgpiod shared library

# Shared Material
Build basic YOCTO image for RaspberryPi

https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi

#  Source Code Organization
the project application will be hosted at:  
https://github.com/cu-ecen-aeld/final-project-Soha18.git

# Team project members:
Soha18  is handling all parts of the project.

# Blockers
Problem with the kernel compiler (kernel sources MakeFile) that compiles the dts (Device tree source file) and generate .dtbo file which mostly generate incorrect file with placeholder ate cs pin. When compiling the same file with external compiler on the host machine it works fine.

# Schedule Page

https://github.com/cu-ecen-aeld/final-project-Soha18/wiki/Final-Project-Assignment-Schedule-Page