Development Platform
--------------------

The platform used for testing and integration is the SAMA5D3 Xplained development board using the SAMA5D36 Cortex-A5 embedded microprocessor.  A pre-built headless Yocto project provides a basis for touch driver development, testing, and integration.

The demo project _linux4sam-2020.04/linux4sam-poky-sama5d3_xplained-headless-2020.04.zip_ will be used for driver integration and testing.

This file can be found at the following link:

ftp://www.at91.com/pub/demo/linux4sam-2020.04/linux4sam-poky-sama5d3_xplained-headless-2020.04.zip

The project should be extracted to a local directory on the user’s PC.  The content will be updated and used on the SAMA5D3 Xplained board to develop and test the touch driver.  Take note that the only file being modified will be the sama5d3_xplained.itb file.  No changes will be made to the u-boot, at91bootstrap and the Yocto project files.

The following links contain additional information regarding the demo project for the SAMA5D3 Xplained board and the supporting tools for the evaluation kit.

https://www.linux4sam.org/bin/view/Linux4SAM/Sama5d3XplainedMainPage

https://www.linux4sam.org/bin/view/Linux4SAM/DT-Overlay
