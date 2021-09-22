For maXTouch devices where SPI is the secondary interface, a device tree overlay file with I2C and SPI are combined.
With devices with dual interfaces, the reset pin 8 is assigned to the I2C primary interface and not used for the SPI secondary interface.  Interrupt pins are separate with pin 7 assigned to I2C and pin 6 assigned to SPI.
