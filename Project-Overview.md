# Overview
The goal of our project is to implement a client-server based model for transferring image data between Raspberry-Pi boards. Our goal to implement a device driver for a Logitech C270 camera to capture an image taking commands from a command parser and apply a compression algorithm on the image data before transferring over the socket server. The motivation for this project is to learn about interfacing with peripheral drivers using Buildroot.
## Block Diagram
![Block Diagram](https://github.com/cu-ecen-aeld/final-project-vido2373/blob/master/Project%20overview%20image.png)

# Target Build System
We will be using Buildroot.

# Hardware Platform
* Raspberry Pi 4
* Logitech Camera C270
* LCD Screen (TBD)

# Open Source Projects Used
* [Raspberry Pi Camera Driver](https://www.raspberrypi.com/documentation/computers/os.html)
  * [For further reference](https://github.com/ccrisan/motionPie)

# Previously Discussed Content
* Socket Server code from Assignment 6
* Cross compilation of code for Buildroot
* Build scripts for Buildroot

# New Content
* Camera Driver
* LCD Driver
* Command Parser (UART driver)
* Client-Server between Raspberry Pi boards

# Shared Content
* Camera driver code from Mukta Darekar's RTES project

# Source Code Organization
* [Server Repo](https://github.com/cu-ecen-aeld/final-project-MuktaDarekar)
* [Client Repo](https://github.com/cu-ecen-aeld/final-project-vido2373)
* [Shared Code](https://github.com/vido2373/aesd-final-project-support)

# Group Overview
## Team project members:
* Mukta Darekar: Camera driver, compression algorithm
* Vishnu Dodballapur: Socket code, image display, command parser

# Schedule Page
[Link to schedule](https://github.com/cu-ecen-aeld/final-project-vido2373/wiki/Final-Project-Assignment-Schedule-Page)