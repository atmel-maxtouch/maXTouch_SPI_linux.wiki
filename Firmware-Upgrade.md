A maXTouch device may support different firmware versions.  Changes between firmware versions may result in removal or addition of individual configuration settings and entire objects, which alters the configuration CRC.  This means that when the firmware is upgraded, a new configuration is normally needed to be load into the chip.  The kernel driver will attempt to reload the configuration automatically.

The standard “enc” firmware files are in ASCII HEX and must be converted into raw format:

	xxd -r -p firmware.enc > /lib/firmware/maxtouch.fw

The file must be placed in the firmware loader path similar to the **maxtouch.cfg** file (see “Downloading the Configuration”).

Next issue the following command to trigger the firmware update through the sysfs attribute:

	echo maxtouch.fw > /sys/bus/spi/drivers/mchp_spi_ts/spi0-3/update_fw
where

0 – Indicates the SPI bus number

3 – Indicates the chip select assigned to the device

The following is an example of the firmware update messages:

    echo maxtouh ch.fw > /sys/bus/spi/drivers/mchp_spi_ts/spi0.3/update_fw

    mchp_spi_ts spi0.3: Opened firmware file: maxtouch.fw
    mchp_spi_ts spi0.3: File format is okay
    mchp_spi_ts spi0.3: Sent bootloader command.
    mchp_spi_ts spi0.3: Bootloader ID:167 Version:1
    mchp_spi_ts spi0.3: Unlocking bootloader
    mchp_spi_ts spi0.3: Sent 50 frames, 8040/144116 bytes
    mchp_spi_ts spi0.3: Sent 100 frames, 15840/144116 bytes
    mchp_spi_ts spi0.3: Sent 150 frames, 23640/144116 bytes
    mchp_spi_ts spi0.3: Sent 200 frames, 31440/144116 bytes
    mchp_spi_ts spi0.3: Sent 250 frames, 39240/144116 bytes
    mchp_spi_ts spi0.3: Sent 300 frames, 47040/144116 bytes
    mchp_spi_ts spi0.3: Sent 350 frames, 54840/144116 bytes
    mchp_spi_ts spi0.3: Sent 400 frames, 62640/144116 bytes
    mchp_spi_ts spi0.3: Sent 450 frames, 70440/144116 bytes
    mchp_spi_ts spi0.3: Sent 500 frames, 78240/144116 bytes
    mchp_spi_ts spi0.3: Sent 550 frames, 86040/144116 bytes
    mchp_spi_ts spi0.3: Sent 600 frames, 93840/144116 bytes
    mchp_spi_ts spi0.3: Sent 650 frames, 101640/144116 bytes
    mchp_spi_ts spi0.3: Sent 700 frames, 109440/144116 bytes
    mchp_spi_ts spi0.3: Sent 750 frames, 117240/144116 bytes
    mchp_spi_ts spi0.3: Sent 800 frames, 125040/144116 bytes
    mchp_spi_ts spi0.3: Sent 850 frames, 132856/144116 bytes
    mchp_spi_ts spi0.3: Sent 900 frames, 140656/144116 bytes
    mchp_spi_ts spi0.3: Sent 921 frames, 144116 bytes
    mchp_spi_ts spi0.3: The firmware update succeeded
    mchp_spi_ts spi0.3: Family: 164 Variant: 74 Firmware V1.0.AA Objects: 32
    mchp_spi_ts spi0.3: T6 Status 0x80 RESET

**Note that some maXTouch devices with dual interfaces will only allow the primary interface to firmware upgrade the device.**