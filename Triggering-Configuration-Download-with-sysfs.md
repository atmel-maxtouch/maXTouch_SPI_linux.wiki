The following command programs the configuration to the device and backs it up to the NVM.  

Note that the configuration file is named _maxtouch.cfg_.

	echo maxtouch.cfg > /sys/bus/spi/drivers/mchp_spi_ts/spi0-3/update_cfg

where 

0 – Indicates the SPI bus number

3 – Indicates the chip select assigned to the device

On Linux systems, the file should be placed in the _/lib/firmware_ directory
On Android systems, the file should be placed in the _/system/vendor/firmware_ directory

The following is an example of the configuration download messages:

    echo maxtouch.cfg > /sys/bus/spi/drivers/mchp_spi_ts/spi0.3/update_cfg

    mchp_spi_ts spi0.3: Config successfully cleared
    mchp_spi_ts spi0.3: Done with clear configuration
    mchp_spi_ts spi0.3: Found configuration file: maxtouch.cfg
    mchp_spi_ts spi0.3: Set T7 ACTV:20 IDLE:50
    mchp_spi_ts spi0.3: Initialized power cfg: ACTV 20, IDLE 50
    mchp_spi_ts spi0.3: T6 Command Succeeded
    mchp_spi_ts spi0.3: CRC zero, attempting to apply config
    mchp_spi_ts spi0.3: Resetting device
    mchp_spi_ts spi0.3: Config successfully updated
    mchp_spi_ts spi0.3: Initialized power cfg: ACTV 20, IDLE 50
    mchp_spi_ts spi0.3: T6 Status 0x80 RESET
