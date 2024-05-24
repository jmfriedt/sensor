Source code for a wireless acoustic sensor short range RADAR reader I used to develop for a company.

Assumes an ARM baremetal compilation toolchain is available under a GNU/Linux system (``arm-none-eabi-gcc``): 
default ``Makefile`` configuration is to compile for the ADuC7026 ARM7TDMI architecture, STM32 (``include 
makefile.cortex_AD9958``) requires the proprietary but free ``libstm32`` library. A PC emulator is functional 
with ``include makefile.pc`` in ``Makefile``.

Once compiled, flash the resulting binary image using ``aducloader`` found in the ``tools`` directory: this software
used to be found at https://cyclerecorder.org but even Wayback Machine Internet archive cannot find a copy (see
the ``flash`` rule in the ``makefile.aduc``). Switching the microcontroller to bootloader mode requires unplugging
the power supply, pushing on the button accessible on the reader next to the power supply, and plugging in the power
supply (or opening the box, push Bootloader, then reset accessible only next to the microcontroller, release
reset and release Bootloader then flash).

If interested enough feel free to reach me, email address easily found on the internet, blueprint for PCBs and 
prototypes still available if interested.
