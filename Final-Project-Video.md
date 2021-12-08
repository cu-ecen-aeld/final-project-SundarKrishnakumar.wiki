# Overview

This page provides an overview of Rajat And Sundar's contribution to the AESD Final Project 'Linux Device Drivers - Using SPI device drivers as a case study to learn driver design models for non-discoverable devices'.


# Rajat's Video Outline
Video link: https://drive.google.com/drive/folders/1C_2OQnL9zd84KoBEjS53dLqTslY20GXy?usp=sharing

The video demonstrates:
* Reason behind adding device tree and SPI framework functionality
* Development of a GUI using python on host PC
* Showing configuration in GUI to make it compatible for different sysfs attributes
* Extra credit

## Challenges
My most difficult challenge when implementing this project were:
* Device Tree compatibility strings
     In device tree, compatibility string acts differently for low level driver and a char driver. comma character "," in low level driver behaves normally. However for char driver, it acts as a string separater. Also, guidelines say to use 'manufacturer, chip' format for the compatibility string.  
This caused that probe function wasnt getting invoked for the adc char driver.

* Challenge 2
* tkinter performance
     While implementing serial interface in tkinter, I noticed that response of text box (which was used to show serial logs and interaction) was not good. I had to switch back to pyqt framework to resolve this performance challenge. For tkinter there was noticeable lag because of this.

## Lessons Learned
The most important topics I learned from this project were:
* Linux source code helped in understanding the device tree structure which I used uin developing device tree.
* I got in general understanding of how generic drivers are written to have compatibility across different platforms.
* I also learn about developing a GUI and especially serial terminal within a GUI to have communication with the target hardware.
* Learnt about getting raw data and showing it in intuitive form using pyqtgraph

# Sundar's Video Outline
Video link: https://drive.google.com/drive/folders/1E5ski1nPDF7nWf5SHZJ2Wu-AdRNe5JVw?usp=sharing

The video demonstrates:
* Setup of buildroot environment for BeagleBoneBlack
* SPI low-level driver - Simple driver
* SPI low-level driver - Advanced driver
* Micro SD card script - A script that can prepare the SD card.
* Extra credit work

## Challenges
My most difficult challenge when implementing this project were:
* Reading and understanding Linux source code was a challenge. It was my plan to study code written by other experienced developers to learn to write better code. Understanding others' code quickly and fully is essential; it will really help while doing peer reviews.
* Making the SD card script - I have handled multiple important failure cases that can happen while using an SD card memory device.
* Understanding how the display/video/graphics applications work in BeagleBoneBlack+Linux was a challenge. Learned about Linux DRM subsystem, FBDEV. Also learned about the HDMI framer chip (TDA19988) in BBB. I came across these while working on setting up X11 for BBB.
Framer chip: https://krtkl.com/uploads/piSmasher-supplement.pdf, https://www.raspberry-pi-geek.com/Archive/2013/02/HDMI-and-the-BeagleBone-Black-Multimedia-Environment
Framebuffers - DRM, FBDEV - https://www.youtube.com/watch?v=LbDOCJcDRoo

## Lessons Learned
The most important topics I learned from this project were:
* Reading the Linux source code gave so much new information that I was able to leverage in my code.
* Oscilloscopes are very valuable, it came in handy while debugging problems related to SPI communication with the ADC chip.
* Learnt the platform driver model - platform bus, device tree binding (compatible string), probing mechanism, SPI framework, etc.
* Learnt the Linux device driver model - kobject, ksets, sysfs attributes.
* Agile Scrum methodology for project management.


