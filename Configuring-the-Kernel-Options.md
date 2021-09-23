Configuring the Kernel Options for Build
----------------------------------------

Before the kernel can be built, the build options must be set up.  These options are used during build time to enable software features needed for the development platform and are defined in a **.config** file located in the root directory of the kernel.

The .config file is generated using one of the following methods:
* A `make `command applied to a defconfig file
* The `menuconfig `application, provides a menu-driven user interface to enable or disable options

The defconfig file is the Linux kernel definition file for specific architectures.  Different flavors of these files and located in the **_arch/arm/configs/_** directory.  

For the SAMA5D3 platform, the **sama5_defconfig** file is modified. 

The **.config** file is generated using following command:

	make ARCH=arm sama5_defconfig

The **.config** file is automatically generated from the make command.  The resulting **.config** file will contain the following entry that allows touchscreen support to be enabled:
	
	CONFIG_TOUCHSCREEN_MCHP_SPI=y

Alternatively, the `menuconfig` application can be used to generate the **.config** file.  To do this, the **Kconfig** file (located in the **_drivers/input/touchscreen/ directory_**) must contain the `menuconfig` option that will be seen when the user runs the `menuconfig` application.  In this case, the config `TOUCHSCREEN_MCHP_SPI` entry in the **Kconfig** file defines a method that allows the user to chose whether the **mchp_spi_ts.c** driver is included in the compiled image as built-in or as a module.

Following entry is added to the **Kconfig** file:

    config TOUCHSCREEN_MCHP_SPI
	    tristate "MICROCHIP SPI touchscreen"
	    depends on SPI_MASTER
	    help
	      Say Y here if you have a touchscreen using the
	      MICROCHIP maXTouch controller over the SPI interface,
	  
	      If unsure, say N.

	      To compile this driver as a module, choose M here: the
	      module will be called mchp_spi_ts.

    To compile the maXTouch driver, the following entry is placed in the Makefile located in the drivers/input/touchscreen/ directory:

	    obj-$(CONFIG_TOUCHSCREEN_MCHP_SPI) += mchp_spi_ts.o
