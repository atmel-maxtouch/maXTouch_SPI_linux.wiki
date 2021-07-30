The driver controls touch acquisition by altering parameters in the Power Configuration object.

When the Linux OS starts, the kernel performs a driver probe to pair hardware components with the supporting driver.

When the driver is removed/suspended, zeros are written to the active and idle acquisition registers in the Power Configuration object.
  
This puts the maXTouch device into a deep sleep mode. 

When the driver is started/resumed, a write to the active and idle acquisition registers will enable the touch controller.

During driver probe, a reset of approximately 1 second is performed, during this time no SPI messages are sent.  

Note that the maXTouch device’s /RESET line is active low, so a gpiod_set_value() system call of "1" to the reset_gpio variable will set the /RESET line physically low.

The driver code is as follows:
        
	#define MXT_RESET_INVALID_CHG	1000 	/* msec */

	if(!(IS_ERR(data->reset_gpio))) {
		dev_info(&spi->dev, "Resetting chip\n");
		gpiod_set_value(data->reset_gpio, 1);
		msleep(MXT_RESET_GPIO_TIME);
		gpiod_set_value(data->reset_gpio, 0);
		msleep(MXT_RESET_INVALID_CHG);
	}

To support maxTouch devices with a secondary SPI port, the /RESET line is not required.
The driver will return a warning if the reset line is not defined in device tree but will continue with the driver probe.

     data->reset_gpio = devm_gpiod_get_optional(&spi->dev, "reset", GPIOD_OUT_HIGH);

     if (IS_ERR_OR_NULL(data->reset_gpio)) {
          if (data->reset_gpio == NULL)
               dev_warn(&spi->dev, "Warning: reset-gpios not found or undefined\n");
          else {
               error = PTR_ERR(data->reset_gpio);
               dev_err(&spi->dev, "Failed to get reset-gpios: %d\n", error);
               return error;
          }
     } else {
          dev_info(&spi->dev, "Got Reset GPIO\n");
     ---
