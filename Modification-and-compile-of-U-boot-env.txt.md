The U-boot environment binary file  (u-boot-env.bin) contained in the project folder holds environment variables for u-boot. 

To adjust these particular parameters, the u-boot-env.txt file can be modified using a standard text editor.

First, download the u-boot source code.  A tool called mkenvimage will be needed to create a new u-boot-env.bin file with the correct size for the new compiled zImage.  

The mkenvimage file is located in the u-boot-at91/tools/ directory.

Use the following commands to get the u-boot source and make the mkenvimage tool
