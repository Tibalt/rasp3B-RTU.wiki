First of all, you need to get a tf card following below instructions.
[burn an image](https://github.com/Tibalt/rasp3B-RTU/wiki/burn-an-image)
[burn an image](burn an image)

The setup of below chips:

- [MAX7312](Max7312)
- [8025](8025)
- [sc16is752](sc16is752)

Before move to SW API, see below for Rasp 3B+ pinout:
![gpio](https://github.com/Tibalt/rasp3B-RTU/blob/master/gpio.png) 


Software API(Be aware that the numbers follows BCM number, run *#gpio readall* to see pinouts on raspbian):
- 3 RS232s and 5 RS485s

Super easy, just make use of the standard linux API for serial port operations.
- DI&relay
 
We have one nodejs program(cat_gpio.js) to export all the GPIO from both mother board and extension board. Then you can manipulate the DI&DO with GPIO Linux "standard" operations.

- 4 optocoupler output
 
Switch the output with frequency up to 200KHz! But you cannot achieve it with normal GPIO operations. Pigpio is the library you have to use. Visit [http://abyz.me.uk/rpi/pigpio/](link) for details.
*BE AWARE* that Pigpio cannot be used for relay gpio. 

- 1 RTC alarm output

NOT SUPPORTED YET.

- IR 
The IR receiver/sender can be connected to GPIO 26 and GPIO 21. And use Pigpio to control them to send/receive data on 38KHz.


