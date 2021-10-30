# Overview

Device drivers are common interfaces that provide communication between user space or any upper-layer code and the physical hardware. In Linux, commonly, device drivers are in the form of Loadable Kernel Modules (LKM). This project aims to document how the driver code re-usability can be improved and how driver code can be written in a decoupled manner by using some features of Linux. The project uses 'SPI Device driver' as a case study to document the learnings.

***Motivation***
1. To understand the use of Device Tree (DT) in writing re-usable driver codes.
2. To understand the use of Linux frameworks (e.g. SPI framework) in writing decoupled driver code.



***Hardware Block Diagram*** <br>
![Hardware Block Diagram](https://github.com/cu-ecen-aeld/final-project-SundarKrishnakumar/blob/master/images/aesd_fp_HW_blockdiagram.drawio.png)



# Target Build System
TBD: Mention whether you plan to use buildroot or Yocto.

# Hardware Platform
TBD: Mention hardware platform you plan to use.  Include additional detail about how you plan to support with your build platform, including links to relevant documentation, if not in the list of currently [Supported Hardware](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Supported-Hardware).

TBD: Mention the number and type of boards you would like to borrow from the department for your project or if you plan to source the hardware yourself.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in in a repository at [TBD]

We request X additional repositories for application Y and Z.

# Group Overview
TBD: Fill in this section for group projects, delete it for individual projects

## Team project members:
Rajat Chaple (Role: Embedded SW engineer) | Rajat.Chaple@colorado.edu <br>
Sundar Krishnakumar (Role: Embedded SW engineer) | Sundar.Krishnakumar@colorado.edu

# Schedule Page
[Link](https://github.com/cu-ecen-aeld/final-project-SundarKrishnakumar/wiki/Project-Schedule)