The driver controls touch acquisition by altering parameters in the Power Configuration T7 object.

When the Linux OS starts, the kernel performs a driver probe process to pair hardware components with their supporting drivers.

When the driver is stopped, a zero is written to the active and idle time parameters.  This puts the maXTouch device into a deep sleep mode. 

When the driver is started, an associated write to the active and idle time parameters will resume the maXTouch device from deep sleep mode.

During driver probe, a reset of approximately 1 second is performed, during this time with no SPI messages sent.  

Note that the maXTouch device’s /RESET line is active low, so a gpiod_set_value system call of 1 to the reset_gpio variable will set the /RESET line low.  
The driver code is as follows:

	#define MXT_RESET_INVALID_CHG	1000 	/* msec */

	if(!(IS_ERR(data->reset_gpio))) {
		dev_info(&spi->dev, "Resetting chip\n");
		gpiod_set_value(data->reset_gpio, 1);
		msleep(MXT_RESET_GPIO_TIME);
		gpiod_set_value(data->reset_gpio, 0);
		msleep(MXT_RESET_INVALID_CHG);
	}
