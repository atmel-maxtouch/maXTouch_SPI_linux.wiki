Programming the SAMA5D3 Xplained board requires the use of the SAM-BA application.  You will also need a USB cable to connect the PC to the SAMA5D3 Xplained board. 

To program the board:

1.	Open the “Boot Dis” jumper, JP9 (NAND Flash Chip Select)
2.	Power on the board while holding down the RESET button.
3.	Release the RESET button.
4.	Finally close the “Boot Dis” jumper

Copy the compiled device tree files or compiled sama5d3_xplained.itb file to the project directory.

Issue the following command from the linux4sam-poky-sama5d3_xplained_headless-2020.04 directory:

    samba_3.2.2/samba -x demo_linux_nandflash_usb.qml

The serial terminal will show the status of the NAND Flash while in programming mode.
When the flashing process has completed, power cycle the board.



