Loading FIT image in u-boot
---------------------------

To load the FIT image along with the preferred configuration, the user is required to modify the boot command by adding specific overlay desired to the end of the current boot command.  The user can follow the sequence below to enable the overlay.

* On first boot, hit any key to stop the autoboot process. The user should be at the u-boot prompt =>.
* Type **print** to display the current bootcmd settings
* Type **editenv bootcmd** at the prompt to edit the argument.  
* Add **#pda4** to the end of the argument.
* Type **saveenv** to save the current changes.

Example Output:

    Hit any key to stop autoboot:  1
    => print

    baudrate=115200
    bootargs=console=ttyS0,115200 mtdparts=atmel_nand:256k(bootstrap)ro,768k(uboot)ro,256k(env_redundant),256k(env),6656k(itb)ro,-(rootfs)  
    rootfstype=ubifs ubi.mtd=5 root=ubi0:rootfs rw
    bootcmd=nand read 0x24000000 0x00180000 0x470748; bootm 0x24000000#kernel_dtb
    bootdelay=1
    fdtcontroladdr=2fb2eb68
    stderr=serial@ffffee00
    stdin=serial@ffffee00
    stdout=serial@ffffee00

    Environment size: 386/131067 bytes
    => editenv bootcmd
    edit: nand read 0x24000000 0x00180000 0x470748; bootm 0x24000000#kernel_dtb#pda4

    => saveenv
    Saving Environment to NAND... Erasing NAND...

    Erasing at 0x140000 -- 100% complete.
    Writing to NAND... OK
    OK
    =>

This demo project uses the device tree overlays to modify the configuration of the device tree dynamically on bootup. 
 
If a static configuration is more suitable for the user’s project, the use of the **at91-sama5d3_xplained_pda4.dts** and **at91-sama5d3_xplained_dm_pda4.dtsi** can be edited as an alternative to the overlays.

Detailed instructions can be found in the Wiki for the maXTouch I2C driver.

https://github.com/atmel-maxtouch/maXTouch_linux/wiki/Device-Tree-Files

