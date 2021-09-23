The driver controls touch acquisition by altering parameters in the Power Configuration T7 object.
When the Linux OS starts, the driver probe process pairs hardware components with their supporting drivers.
If resume is supported, the driver will run the **_mxt-start_** function which brings the device out of deep sleep mode.

When the system is suspended, the **_mxt-stop_** function is executed, and a zero value is written to the active and idle acquistion parameters.  This puts the maXTouch device back into deep sleep mode.  

Note when using devices with a dual interface, the Power Configuration T7 object will not be modified during resume and suspend.  This is done to prevent any confusion between the dual interfaces in the Linux kernel.

During driver probe, a reset of approximately 1 second is performed during which this time no SPI messages will be sent.  Note that the maXTouch device’s /RESET line is active low, so a gpiod_set_value system call of 1 to the reset_gpio variable will set the /RESET line low.  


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
