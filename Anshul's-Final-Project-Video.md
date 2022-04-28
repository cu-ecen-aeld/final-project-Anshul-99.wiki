# Overview
This page provides an overview of Anshul's contribution to the AESD Final Project.

# Video Outline
[Demo Video link](https://drive.google.com/file/d/12J5r7mIOoYmBZShAVoDTMsjpzLPERQxW/view?usp=sharing).

The video demonstrates:
* The project hardware setup.
* Overall project working.
* Functions provided by the GUI interface and the data collected by the sensors.
* Challenges faced.
* Lessons learned.
* Anshul's contributions in the project.

## Challenges
The challenges I faced during the development of this project were:
* Debugging the distance sensor policy implementation in userspace. In the end, it turned out that it had a manufacturing defect.
* Using `i2c-tools` package to develop policy to interface sensors via I2C.
* The earlier patch didn't work due to updates in [am335x-bone-common.dtsi](https://github.com/beagleboard/linux/blob/4.19.79-ti-r30/arch/arm/boot/dts/am335x-bone-common.dtsi). I ended up generating a patch for both I2C-1 and I2C-2 bus. It turns out in the current version of am335x-bone-common.dtsi, the I2C-2 bus isn't mapped to the P9 expansion port and needs a patch for the same. 
* The Beaglebone black doesn't directly connect with putty via the USB cable provided. I figured out the issue but I was unable to modify the kernel image to rectify it. I ended up using a USB to serial converter instead.

## Learnings
* Understanding of custom embedded linux distribution generation using Buildroot on a target hardware.
* Developing patch for device tree overlay
* Server socket application development for parsing packets.
* Developing policy to interface sensors via I2C
