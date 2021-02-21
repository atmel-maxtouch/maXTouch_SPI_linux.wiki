SPI Background Information
--------------------------

The Serial Peripheral Interface is a simple and efficient interface based on a hardware multiplexed shift register. The interface consists of the clock, data_in, data_out and chip select line.  In the case of maXTouch devices, an interrupt line is also used.  SPI can operate in either full duplex mode or half duplex.  For this SPI Linux driver, operation is in half duplex mode. 

Within the Linux kernel a “Controller Driver” abstracts the controller hardware in the Host microprocessor.  The controller driver controls the transfer of messages through the software queue, manages the behavior of the I/O assigned for use with the maXTouch device, and handles timing for the SPI interface which includes the clock frequency, setup and hold times of the chip select signal, and delays between message transfers.  

There are four modes of operation that are defined depending on the state of two mode bits within the hardware controller for sampling data relative to the SPI clock.  The CPOL bit indicates the initial clock polarity.  CPOL= 0 means the clock starts out low, so the initial sampling edge is raising, and the second sampling edge is falling.  CPHA indicates the clock phase used in sampling the data.  CPHA = 0 indicates the devices uses the leading edge to sample data.  In the case of the maXTouch devices, SPI mode 3 is used.

SPI Messages are built from one or more struct _spi_transfer_ objects, each of which wraps a full duplex SPI transfer. Changes are needed to the SPI controller driver as different chips adopt very different policies for how they use the bits transferred with SPI.  These changes and the associated timing behavior is discussed in later sections of this WIKI.
