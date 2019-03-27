First of all, you need to get a tf card following instructions in the below link.
[burn an image](https://github.com/Tibalt/rasp3B-RTU/wiki/burn-an-image)

Before move to SW API, see below for Rasp 3B+ pinout:
![gpio](https://github.com/Tibalt/rasp3B-RTU/blob/master/images/gpio.png) 


## Software API

Be aware that the numbers follows BCM number, run *#gpio readall* to see pinouts on raspbian):
- 3 RS232s and 5 RS485s

Super easy, just make use of the standard linux API for serial port operations.The 8 serial port files are
/dev/ttySC0 ~ /dev/ttySC7. 

232-1=> ttySC3

232-2=> ttySC0

232-3=> ttySC1

485-1 => ttySC6

485-2 => ttySC7

485-3 => ttySC4

485-4 => ttySC5

485-5 => ttySC2

- DI&relay
 
We have one nodejs program([cat_gpio.js](https://github.com/Tibalt/rasp3B-RTU/blob/master/nodejs/cat_gpio.js)) to export all the GPIO in both mother board and extension board. Then you can manipulate the DI&DO with GPIO Linux "standard" operations. If all the extension board are connected correctly, the output of cat_gpio.js is  

![](https://github.com/Tibalt/rasp3B-RTU/blob/master/images/showgpio.png)

When software cares a lot of GPIOs, the polling obviously is not a good way to go. The GPIO 7(/sys/class/gpio/gpio7) is used as interrupt pin for all the max7312 so that software could monitor GPIO 7 to know if one of the DI is changed. Then software has to do polling. 

See [js code](https://github.com/Tibalt/rasp3B-RTU/blob/master/nodejs/epoll.js) for interrupt example.



- 4 optocoupler output
 
Switch the GPIO output with frequency up to 200KHz! But you cannot achieve it with normal GPIO operations. Pigpio is the library you have to use. Visit [http://abyz.me.uk/rpi/pigpio/](link) for details.
*BE AWARE* that relay GPIO switch speed is limited by the mechanical part of relay.   

- 1 RTC alarm output

NOT SUPPORTED YET.

- IR 

The IR receiver/sender can be connected to GPIO 26 and GPIO 21. And use Pigpio to control them to send/receive data on 38KHz.

## steps to write a software with tracking system（追踪系统）data upload support

- the deployment of environment
- login 
- get the basic software functions done
- send data to redis in rasp
- send data to aliyun

- the deployment of environment(环境部署)

Redis安装和ProtraceContab服务部署（参见环境部署viki链接：https://github.com/Tibalt/rasp3B-RTU/wiki/Home/_edit）



