Modification and compile of the U-boot-env.txt file
----------------------------

The U-boot environment binary file  **_(u-boot-env.bin)_** contained in the project folder holds environment variables for u-boot.
If the zImage or .fit file is modified in size, a new **_(u-boot-env.bin)_** will need to be created using the **_(create_env.sh)_** script.

To adjust these particular parameters, the u-boot-env.txt file can be modified using a standard text editor.

First, download the u-boot source code.  A tool called mkenvimage will be needed to create a new u-boot-env.bin file with the correct size for the new compiled zImage or .fit file.  The pda4 overlay is also added to the boot environment for convenience.

The mkenvimage file is located in the **_u-boot-at91/tools/_** directory.

Use the following commands to get the u-boot source and make the mkenvimage tool

     git clone git://github.com/linux4sam/u-boot-at91.git
     make sama5d3_xplained_nandflash_defconfig
     make

Save script content to a file (i.e. create-env.sh)

     #!/bin/bash

     MKENV=/home/<user-directory>/u-boot-at91/tools/mkenvimage

     UBENV=/home/linux4sam-poky-sama5d3_xplained-headless-2020.04/u-boot-env.bin

     UBENVIN=/home/linux4sam-poky-sama5d3_xplained-headless-2020.04/u-boot-env.txt

     ITBNAME=/home/linux4sam-poky-sama5d3_xplained-headless-2020.04/sama5d3_xplained.itb

     kernelAddr=0x24000000

     dtbAddr=0x00180000

     itbSize=$(wc -c $ITBNAME | cut -d ' ' -f 1)

     envSize=0x20000

     rm -f $UBENV

     $MKENV -r -s $envSize -o $UBENV << EOF

     baudrate=115200
     bootargs=console=ttyS0,115200 mtdparts=atmel_nand:256k(bootstrap)ro,768k(uboot)ro,256k(env_redundant),256k(env),6656k(itb)ro,-(rootfs) rootfstype=ubifs ubi.mtd=5 root=ubi0:rootfs rw

     bootcmd=nand read $kernelAddr $dtbAddr $itbSize; bootm $kernelAddr#kernel_dtb#pda4
     stderr=serial
     stdin=serial
     stdout=serial

     EOF

Set the permissions for the script.

     chmod 777 create-env.sh

Run the shell script to create a new u-boot-env.bin.

     ./create-env.sh



