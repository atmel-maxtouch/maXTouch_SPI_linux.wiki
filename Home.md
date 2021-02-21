Using the maXTouch SPI Linux Driver
========================================================

Introduction
------------
This documentation describes the maXTouch SPI Linux driver, the timing requirements for the Host SPI controller, and the details in the use of the available debug features.  An overview of how to configure and build the Linux driver on a test platform will be covered along with explanation of the various changes to the kernel to support the function of the SPI driver.

The driver is designed to use the Linux Serial Peripheral Interface and follows the standard Linux driver model to perform input/output operations.  The driver resides in the _drivers/input/touchscreen_ directory of the kernel and interfaces with the hardware to generate 2D touch events using the Linux Input Subsystem API.

The Linux driver can be compiled as a in-built driver or as a module.  This documentation provides details regarding function of the driver and the debug options that are available through the touch driver along with information regarding the debug options.

All testing has been done using the Ubuntu OS version 16.04.  Any libraries, compilers, and other tools required to compile the Linux driver will be noted.

The details within this document will mainly reference the standard Linux kernel.  Where possible, differences between the Linux “distributions” (for example, Android) in terms of tools, directory locations, or behavior will also be noted.

