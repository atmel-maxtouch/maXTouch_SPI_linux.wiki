SPI Driver - mchp_spi_ts.c
--------------------------

The **mchp_spi_ts.c** Linux driver provides users with an alternative interface using SPI to communicate to the maXTouch touchscreen controllers.  It is located in the _/driver/input/touchscreen/_ directory of the Linux kernel.

The main purpose of the maXTouch SPI Linux driver is to read touch events from the input device and transfer the data to the Linux Input Subsystem.  
Event handlers distribute the events from the device, typically to userspace applications, that use the information to determine the location of the touch.

Events are generated when a user touches the touchscreen and interrupts are triggered.  These interrupts are received by the touch driver, which then initiates a read from the input device.  Events can come from a finger, stylus, glove or even a hovering object.

For debugging purposes, the input touch driver uses the sysfs filesystem to provide an interface to the kernel by creating sysfs files within userspace.  These files can be used to support firmware upgrades, configuration updates and debug.  Sysfs also provides access to the driver read/write routines to allow the userspace application mxt-app which can provide additional information about the input device through raw data dumps, enabling self-test features and touch message debug dumps.
