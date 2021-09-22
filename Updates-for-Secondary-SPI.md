For maXTouch devices where SPI is the secondary interface, a device tree overlay file with I2C and SPI are combined.
With devices with dual interfaces, the reset pin 8 is assigned to the I2C primary interface and not used for the SPI secondary interface.  Interrupt pins are separate with pin 7 assigned to I2C and pin 6 assigned to SPI.

    &spi0 {
	   cs-gpios = <&pioD 13 0>, <0>, <0>, <&pioD 16 1>;
	   #address-cells = <1>;
	   #size-cells = <0>;
	   status = "okay";

	   mchp_spi_ts@3 {
		compatible = "microchip,mchp_spi_ts";
		spi-max-frequency = <1000000>;
		reg = <3>;
		spi-cpha = <1>;
		spi-cpol = <1>;
	 	interrupt-parent = <&pioE>;
		interrupts = <6 0x2>;
		pinctrl-names = "default";
		pinctrl-0 = <&pinctrl_mxt_irq_spi>;
		status = "okay";
	   };
    };	

    &i2c1 {
       #address-cells = <1>;
       #size-cells = <0>;
       status = "okay";

	atmel_mxt_ts@4b {
		compatible = "atmel,maxtouch";
		reg = <0x4b>;
		reset-gpios = <&pioE 8 1>;	/* GPIO_ACTIVE_LOW = 1, must define value */
		interrupt-parent = <&pioE>;
		interrupts = <7 0x2>;	/* Falling edge only */
		pinctrl-names = "default";
		pinctrl-0 = <&pinctrl_mxt_irq_i2c &pinctrl_mxt_rst>;
		status = "okay";
	};
    };

