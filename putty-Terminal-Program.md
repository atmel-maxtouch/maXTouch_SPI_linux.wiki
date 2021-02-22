To monitor activity during flashing and accessing the SAMA5D3 board, the Linux putty terminal application is used for
serial communication. The putty terminal program is used throughout this documentation to communicate to the
driver and exercise the various features that are supported by the maXTouch devices.

To install putty enter the following commands in the terminal window.
 
`sudo apt-get update`

`sudo apt install putty`

A USB to TTL serial cable is required to connect from the USB port of the PC to the J23 DBGU port of the SAMA5D3
evaluation board.

To find the USB port that is used for the USB to TTL serial cable, identify the USB connection by monitoring the last
lines of the dmesg command when the cable is plugged into the local PC. This will provide the device name assigned
by the Linux operating system. For example, in the dmesg listing below, the device /dev/ttyUSB0 will be used to
configure the terminal emulator (as in text below).

    [167305. 231492] usb 1-5: new full-speed USB device number 16 using xhci_hcd
    [167305. 386051] usb 1-5: New USB device found, idVendor=0403, idProduct=6001
    [167305. 386057] usb 1-5: New USB device strings: Mfr=1, Product=2, SerialNumber=3
    [167305. 386061] usb 1-5: Product: FT232R USB UART
    [167305. 386065] usb 1-5: Manufacturer: FTDI
    [167305. 386069] usb 1-5: SerialNumber: A505MLX6
    [167306. 762669] usbcore: registered new interface driver usbserial_generic
    [167306. 762696] usbserial: USB Serial support registered for generic
    [167306. 768859] usbcore: registered new interface driver ftdi_sio
    [167306. 768867] usbserial: USB Serial support registered for FTDI USB Serial Device
    [167306. 768915] ftdi_sio 1-5:1. 0: FTDI USB Serial Device converter detected
    [167306. 768946] usb 1-5: Detected FT232RL
    [167306. 769108] usb 1-5: FTDI USB Serial Device converter now attached to ttyUSB0

Baud rate settings: 115200, 8bits, parity none, 1 stop bit, no flow control

![](https://github.com/atmel-maxtouch/maXTouch_SPI_linux/blob/spi_update_v1/wiki_images/putty.png)
