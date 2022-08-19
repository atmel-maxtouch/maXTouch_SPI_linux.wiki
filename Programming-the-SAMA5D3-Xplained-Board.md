Programming the SAMA5D3 Xplained board requires the use of the SAM-BA application.  You can find this application on the Microchip website for Linux or Windows.  In the case of this demo project, the version SAM-BA v3.5 is required.

First, copy the compiled device tree files or compiled FIT file **sama5d3_xplained.itb** to the demo project directory.
In this case, the demo project used is **linux4sam-poky-sama5d3_xplained-headless-2020.04**

To program the board:

1.	Open the “Boot Dis” jumper, JP9 (NAND Flash Chip Select)
2.	Power on the board while holding down the RESET button.
3.	Release the RESET button.
4.	Finally close the “Boot Dis” jumper



Issue the following command from the linux4sam-poky-sama5d3_xplained_headless-2020.04 directory:

    sam-ba_3.5/samba -x demo_linux_nandflash_usb.qml

The serial terminal will show the status of the NAND Flash while in programming mode.
When the flashing process has completed, power cycle the board.

Content of demo_linux_nandflash_usb.qml file: 

    import SAMBA 3.5
    import SAMBA.Connection.Serial 3.5
    import SAMBA.Device.SAMA5D3 3.5

    SerialConnection {

    /* Uncomment below 2 lines when using with Windows based sam-ba application */
    //port: "COM5"     /* Modify to COM port being used on user PC */
    //baudRate: 57600

    device: SAMA5D3Xplained {
		config {
			nandflash {
				header: 0xc0902405
			}
		}
	}

	function initNand() {
		/* Placeholder: Nothing to do */
	}

	function getEraseSize(size) {
		/* get smallest erase block size supported by applet */
		var eraseSize
		for (var i = 0; i <= 32; i++) {
			eraseSize = 1 << i
			if ((applet.eraseSupport & eraseSize) !== 0)
				break;
		}
		eraseSize *= applet.pageSize

		/* round up file size to erase block size */
		return (size + eraseSize - 1) & ~(eraseSize - 1)
	}

	function eraseWrite(offset, filename, bootfile) {
		/* get file size */
		var file = File.open(filename, false)
		var size = file.size()
		file.close()

		applet.erase(offset, getEraseSize(size))
		applet.write(offset, filename, bootfile)
	}

	onConnectionOpened: {

		var itbFileName = "sama5d3_xplained.itb"
		var ubootEnvFileName = "u-boot-env.bin"

		// initialize Low-Level applet
		print("-I- === Initilize low level (system clocks) ===")
		initializeApplet("lowlevel")

		// intialize extram applet (needed for sam9)
		print("-I- === Initialize extram ===")
		initializeApplet("extram")

		print("-I- === Initialize nandflash access ===")
		initializeApplet("nandflash")

		// erase then write files
		print("-I- === Load AT91Bootstrap ===")
		eraseWrite(0x00000000, "at91bootstrap-sama5d3_xplained.bin", true)

		print("-I- === Load u-boot environment ===")
		//erase redundant env to be in a clean and known state
		applet.erase(0x00100000, getEraseSize(0x20000))
		eraseWrite(0x00140000, ubootEnvFileName)

		print("-I- === Load u-boot ===")
		eraseWrite(0x00040000, "u-boot-sama5d3-xplained.bin")

		print("-I- === Load ITB image ===")
		eraseWrite(0x00180000, itbFileName)

		print("-I- === Load root file-system image ===")
		applet.erase(0x00800000, applet.memorySize - 0x00800000)
		applet.write(0x00800000, "microchip-headless-image-sama5d3-xplained.ubi")

		print("-I- === Done. ===")
	}
}



