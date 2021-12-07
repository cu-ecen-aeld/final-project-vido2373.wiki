# Overview
This page provides an overview of Vishnu Dodballapur's contribution to the AESD Final Project

# Video Outline
[Video Link](https://drive.google.com/file/d/1xR0dYYvIRa2qBBEteCb6CAq_Q0G4EOcl/view?usp=sharing)

The video:
* Explains the overview of the project and my contribution (the client Raspberry Pi and the LCD)
* Explains the configuration of the Raspberry Pi 3
* Explains the LCD screen and how it is controlled by the Raspberry Pi
* Goes through the program flow of the `display_image` program
* Establishes socket connection with the server
* Sends all three capture commands (default greyscale, rgb, and edge) to the server and displays captured image on LCD
* Demonstrates clean shutdown of `display_image`, releasing all devices held for later use

## Challenges
* Getting SPI to work on Raspberry Pi through buildroot
* Configuring GPIO to work with SPI to interface with LCD screen
* Initializing the LCD screen so it would behave in a controllable manner
* Establishing a program flow with the server to get the proper information before trying to store and display the image

## Lessons Learned
* I learned how to configure SPI settings (Master mode, MSB first, read/write mode, bits per word, baud rate) using `ioctl()` on `/dev/spi0.0` so I could use '/dev/spi0.0` and write to the LCD over a file just like I was writing to a file
* I learned that while Arduino code is by no means well-written code, it can prove a valuable resource along with the datasheet for figuring out how to interface with a specific device. Arduino code (referenced in [lcd.c](https://github.com/cu-ecen-aeld/final-project-support-vishnu-mukta/blob/master/display_image/lcd.c#L1)) was hugely helpful in getting the LCD initialized and functional.
* Liberal use of syslog can greatly aid and speed up debugging. It was very helpful when debugging the socket communication.
* Since spi0.0 is a device, it needs to be closed every time it is opened, or if you try to open the device again after exiting the program, the device will show up as busy. I learned that when using devices such as these, clean shutdown is necessary.