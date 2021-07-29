To build the overlays for the board, first setup the environment variables KERNEL_DIR and KERNEL_BUILD_DIR.  The overlay source files will require header files and the location of the Device Tree Compiler (dtc) from the Linux kernel source directory. 

Commands:

	export KERNEL_DIR=~/<project_directory>/maXTouch_SPI_linux
	export KERNEL_BUILD_DIR=~/<project_directory>/maXTouch_SPI_linux

To build the overlays, an ARM cross compiler is needed.  If a compiler has not been installed, the following command will install the gcc compiler:
	
	apt-get install gcc-arm-linux-gnueabi

To add a temporary system environment variable for the gcc compiler and the ARM architecture, use the following commands:

	export CROSS_COMPILE=arm-linux-gnueabi-
	export ARCH=arm

Build the binary device tree blob overlays for the sama5d3_xplained board using the command below.

	make sama5d3_xplained_dtbos
