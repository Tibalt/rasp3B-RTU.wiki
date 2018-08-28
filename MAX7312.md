One MAX 7312 chip is debugged today on raspberry pi 3B with OS version 
"Linux raspberrypi 4.14.34-v7+ #1110 SMP Mon Apr 16 15:18:51 BST 2018 armv7l GNU/Linux"

*  First step is to make a dtbo describe the chip in the system.


*  Second step is to compile the module and make it automatically loaded when the system start. (If I understood the dts system correctly, this step should not be cared. But the truth is against my understanding at least in this case)

TODO list:
*  At least test with 2 chips to make sure the setting works for multiple chips.
*  The interruption pins should be tested to make sure the DI works correctly.
