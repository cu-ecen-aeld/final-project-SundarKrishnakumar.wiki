# Overview

This page provides an overview of Rajat And Sundar's contribution to the AESD Final Project 'Linux Device Drivers - Using SPI device drivers as a case study to learn driver design models for non-discoverable devices'.


# Rajat's Video Outline
See <TODO: insert a link to video>

The video demonstrates:
* Setup of widget X
* Connect to widget X using widget Y
* Show feature Z of Widget X

## Challenges
My most difficult challenge when implementing this project were:
* Challenge 1
* Challenge 2
* ...

## Lessons Learned
The most important topics I learned from this project were:
* Lesson 1
* Lesson 2
* ...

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


