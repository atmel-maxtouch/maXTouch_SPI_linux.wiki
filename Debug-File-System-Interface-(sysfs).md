## sysfs

The _sysfs_ interface is a virtual file system for exporting kernel objects and is a ram-based file system based on _ramfs_.  It provides a means to export kernel data structures, their attributes, and the linkages between them to userspace.

Attributes are created within the driver for direct access to a firmware flash or the configuration (for example,
_update_fw_, _update_cfg_). 

Other attributes are created to access information obtained by the driver (for example,
_fw_version_, _hw_version_, _config_crc_). 

Store and show functions are created to allow write and read access to
the attributes.

When the _sysfs_ attributes are created, they appear as files in the _/sys_ directory. The path is as follows:

    cd /sys/bus/spi/drivers/ddddd/spib-x/

where:

    ddddd = Name of the driver. For instance, "mchp_spi_ts"

    b = b indicates the bus number

    x =  indicates the chip select number

For example:

    cd /sys/bus/spi/drivers/mchp_spi_ts/spi0.3

The attributes created by the driver are as follows:

* _fw_version_ – Gets current firmware version of the device.

* _hw_version_ – Gets the maXTouch device’s family ID and the variant ID.

* _update_cfg_ – Used to update the configuration.

* _config_crc_ – Used to get current configuration CRC from the device.

* _debug_enable_, _debug_v2_enable_, _debug_notify_ – Attributes used to enable debug messages to be polled
from the dmesg (driver message) buffer or the maXTouch device Message Processor T5 object.

* _mem_access_ – Gives access to the I2C address space for mxt-app operation and config loading.

* _mxt_debug_msg_ – Enables access to the Message Processor T5 messages from the device.

* _object_ - Retrieves a text dump of current configuration settings in hex format.
Only retrieves those objects specified as readable in the driver.

* _debug_irq_ - Retrieves the current setting for the IRQ processing flag in the driver. 
Can be used to ignore interrupts.

* _inbootloader_ - Can we used to determine if maXTouch controller is in bootloader mode.

### mem_access

The **_mem_access_** binary attribute provides read and write access to the touch device. 
It is used for loading the firmware and configuration, as well as, provides access to the device when using the mxt-app application. 

The permissions to this attribute need to be set to 777 to allow data to be buffered between the device and the mxt-app application.

### debug_enable

The **_debug_enable_** attribute allows the user to turn on messages that would directly come from the Message
Processor T5 object. These messages can be enabled by echoing a “1” to the debug_enable attribute.

    echo “1” > /sys/bus/spi/drivers/mchp_spi_ts/spi0-3/debug_enable
    mchp_spi_ts spi0-3: debug enabled
    mchp_spi_ts spi0-3: message: 31 94 90 02 b2 01 00 00 00 00
    mchp_spi_ts spi0-3: message: 31 91 91 02 b2 01 00 00 00 00
    mchp_spi_ts spi0-3: message: 31 91 92 02 b2 01 00 00 00 00
    mchp_spi_ts spi0-3: message: 31 91 93 02 b2 01 00 00 00 00

### Improved Debug Interface

An enhanced debug interface is supported in the driver for message debug output. This consists of the following _sysfs_
attributes:

    debug_v2_enable
    debug_notify
    mxt_debug_msg (binary attribute)

The interface is enabled using debug_v2_enable.

The interface does not use dmesg. Instead, messages can be read from the _mxt_debug_msg_ binary attribute. The
_debug_notify_ attribute can be polled synchronously to determine if there are more messages.
