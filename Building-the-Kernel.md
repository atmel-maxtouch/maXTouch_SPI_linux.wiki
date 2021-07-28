Building the Kernel
-------------------

Once the build options have been added to the **.config** file, the kernel can be built.

To build the kernel from source, an ARM cross compiler is needed. If a compiler has not been installed, the following
command will install the **gcc** compiler:

    sudo apt-get install gcc-arm-linux-gnueabi

To add a system environment variable for the gcc compiler to the PC, use the following command:

    export CROSS_COMPILE=arm-linux-gnueabi-

To build the kernel, use the following command:

    make ARCH=arm

This will build the kernel and place the resulting compiled kernel image (**zImage**) in the _arch/arm/boot_ directory.

Next compile and build the overlay files to configure the hardware resources.

