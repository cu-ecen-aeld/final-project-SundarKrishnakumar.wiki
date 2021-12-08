# Overview

Device drivers are common interfaces that provide communication between user space or any upper-layer code and the physical hardware. In Linux, commonly, device drivers are in the form of Loadable Kernel Modules (LKM). This project aims to document how the driver code re-usability can be improved and how driver code can be written in a decoupled manner by using some features of Linux. The project uses 'SPI Device driver' as a case study to document the learnings.

***Other goals***
1. To implement sysfs driver in order to support multi-channel IO device.
2. To create a generic python GUI application to provide a graphical view of data for any connected device.

***Motivation***
1. To understand the use of Device Tree (DT) in writing re-usable driver codes.
2. To understand the use of Linux frameworks (e.g. SPI framework) in writing decoupled driver code.



***Hardware Block Diagram*** <br>
![Hardware Block Diagram](https://github.com/cu-ecen-aeld/final-project-rajatchaple/blob/main/images/aesd_fp_HW_blockdiagram.drawio.png)
<br><br> ***Software Block Diagram*** <br>
![Software Block Diagram](https://github.com/cu-ecen-aeld/final-project-rajatchaple/blob/main/images/Software_block_diagram.JPG)



# Target Build System
Buildroot

# Hardware Platform
BeagleBone Black
(Borrowed 1 board from the department)

# Open Source Projects Used

(The project re-uses or references some parts of these open-source resources.)

ADC char driver - https://github.com/torvalds/linux/blob/master/drivers/iio/adc/mcp320x.c 

BBB mcSPI driver - https://github.com/torvalds/linux/blob/master/drivers/spi/spi-omap2-mcspi.c

spidev - https://github.com/torvalds/linux/blob/master/drivers/spi/spidev.c 

Buildroot - https://git.busybox.net/buildroot/ (Branch: 2021.02.x)

# Previously Discussed Content
### Previous assignments
Assignment 4 (Buildroot setup)

Assignment 8 (Device driver Makefile)

PDEBUG() function code from AESD assignments

### Linux Device Drivers, 3rd edition
Ch 3. Char Drivers

Ch 6. Advanced Char Driver Operations

# New Content
1. Generating Patch files to share Linux kernel modifications.
2. Writing Device Tree Source files.
3. Using the Linux SPI framework

# Shared Material
NA

# Source Code Organization

Buildroot or Yocto Repository will be hosted at 
https://github.com/cu-ecen-aeld/final-project-SundarKrishnakumar

Application/Driver code will be hosted in a repository at
https://github.com/cu-ecen-aeld/final-project-rajatchaple

# Group Overview
## Team project members:
Rajat Chaple (Role: Embedded SW engineer) | Rajat.Chaple@colorado.edu <br>
Sundar Krishnakumar (Role: Embedded SW engineer) | Sundar.Krishnakumar@colorado.edu

# Schedule Page
[Link](https://github.com/cu-ecen-aeld/final-project-SundarKrishnakumar/wiki/Project-Schedule)

# Student Video Demos
[Link](https://github.com/cu-ecen-aeld/final-project-SundarKrishnakumar/wiki/Final-Project-Video)