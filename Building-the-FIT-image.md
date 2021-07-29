The FIT image contains the Linux kernel and the overlay file.  To build the FIT image with overlays for the board use the following command:

    make sama5d3_xplained.itb
...

Output of the **make** will look something similar to below:

    FIT description: Microchip SAMA5D3 Xplained FIT Image
    Created:         Mon Jan 25 08:43:48 2021
     Image 0 (kernel@1)
      Description:  Linux4SAM Linux kernel
      Created:      Mon Jan 25 08:43:48 2021
      Type:         Kernel Image
      Compression:  uncompressed
      Data Size:    4513560 Bytes = 4407.77 kB = 4.30 MB
      Architecture: ARM
      OS:           Linux
      Load Address: 0x22000000
      Entry Point:  0x22000000
      Hash algo:    crc32
      Hash value:   fa66c3be
      Hash algo:    sha1
      Hash value:   e0ce349ad4aec80f6f207fee0214fb93ab2ff4a7
     Image 1 (base_fdt)
      Description:  Flattened Device Tree blob
      Created:      Mon Jan 25 08:43:48 2021
      Type:         Flat Device Tree
      Compression:  uncompressed
      Data Size:    50216 Bytes = 49.04 kB = 0.05 MB
      Architecture: ARM
      Hash algo:    crc32
      Hash value:   7cd4c8ac
      Hash algo:    sha1
      Hash value:   51019bb23b4d0ef77ca3db30adf1bbcdc2af9d51
     Image 2 (fdt_pda4)
      Description:  Device Tree blob pda4300 overlay
      Created:      Mon Jan 25 08:43:48 2021
      Type:         Flat Device Tree
      Compression:  uncompressed
      Data Size:    3769 Bytes = 3.68 kB = 0.00 MB
      Architecture: ARM
      Hash algo:    crc32
      Hash value:   61a7f44b
      Hash algo:    sha1
      Hash value:   25da9cc2e5e100c00dc48462f52ff1b25871f331
	    <Lines deleted>
    Default Configuration: 'kernel_dtb'
     Configuration 0 (kernel_dtb)
      Description:  Linux kernel and base FDT blob for SAMA5D3_XPLAINED board
      Kernel:       kernel@1
      FDT:          base_fdt
     Configuration 1 (base_dtb)
      Description:  FDT blob for base SAMA5D3_XPLAINED board
      Kernel:       unavailable
      FDT:          base_fdt
     Configuration 2 (pda4)
      Description:  FDT overlay blob for PDA TM4300 screen
      Kernel:       unavailable
      FDT:          fdt_pda4
 	    <Lines deleted>
