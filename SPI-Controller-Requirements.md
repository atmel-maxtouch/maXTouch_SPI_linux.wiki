The timing for the Host SPI interface is discussed in the following sections.  SPI uses the SPI kernel framework to talk to the SPI device.  Developers will need to understand various timing requirements required for the maXTouch device to ensure successful SPI transfers.

One or more SPI messages are sent to a queue to be processed.  Most timing requirements are referenced to the change of the chip select line or the /SS line. The kernel contains some existing data structures APIs to provide delays in critical locations of the SPI transfer.  Not all of these data structures are being used by SPI Host Controller in this demo project, and will be noted in the document.

The following list of parameters are being used.

* **spi_transfers_cs_change_delay**-- configurable delay to be inserted between consecutive SPI messages.  Standard 10us kernel delay is insufficient.

The following list of parameters are considered for use and recommended in future releases of the Host controller driver.

* **set_cs_timing**-- Optional hook for SPI devices to request SPI master controller for configuring specific **CS setup time**, **hold time** and **inactive delay** in terms of clock counts


