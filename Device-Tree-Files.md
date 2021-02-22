Device tree files are used to describe the hardware platform resources used.  Rather than using a device tree source (.dts) and device tree include file (.dtsi) and converting them into a binary device tree blob file, the SAMA5D3 Xplained board demo uses a device tree overlay (.dtso) file.
The demo project files use device tree overlays (.dtso) built into a FIT image (.itb).  Device tree overlays can be used at runtime to dynamically modify the device tree.  These overlays are built into the FIT image along with the Linux kernel binary.

The device tree overlay file used for this demo is located in a Linux4sam repository listed below:

https://github.com/atmel-maxtouch/dt-overlay-at91

The file sama5d3_xplained_pda4.dtso has the following modifications:

    &spi0 {
        cs-gpios = <&pioD 13 0>, <0>, <0>, <&pioD 16 1>;
        #address-cells = <1>;
	#size-cells = <0>;
	status = "okay";

	mchp_spi_ts@3 {
		compatible = "microchip, mchp_spi_ts";
		spi-max-frequency = <1000000>;
		reg = <3>;
		spi-cpha;
		spi-cpol;
	 	interrupt-parent = <&pioE>;
		interrupts = <7 0x2>;
		reset-gpios = <&pioE 8 1>;	/* Active low = 1 */
                pinctrl-names = "default";
		pinctrl-0 = <&pinctrl_mxt_irq &pinctrl_mxt_rst>;
		status = "okay";
	    };
    };

    &pinctrl {
        board {
            pinctrl_mxt_irq: mxt_ts_irq {
                atmel,pins = <AT91_PIOE 7 AT91_PERIPH_GPIO AT91_PINCTRL_PULL_UP_DEGLITCH>;
	    };
	    pinctrl_mxt_rst: mxt_ts_rst {
	        atmel,pins = <AT91_PIOE 8 AT91_PERIPH_GPIO AT91_PINCTRL_DEGLITCH>;
            };
        };
    };

Legend:
* spi-max_frequency – represents the clock frequency of the SCK line
* cs-gpios – represents the list of GPIOs used for chip select lines defined along with the gpio# and polarity used. Polarity of 1 indicates the chip select is GPIO_ACTIVE_LOW.
	* spi-cpha – represents the clock phase bit CPHA is HIGH
	* spi-cpol – represents the clock polarity bit CPOL is HIGH 
	interrupts – represents the use of GPIO 7 with a value of 0x2 indicating falling edge triggered
	* reset-gpoios – represents the use of GPIO 8 as an active low reset line.

The maXTouch operates in SPI mode 3, which is defined by both CPHA and CPOL set to HIGH.
