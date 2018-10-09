- first you need to get the headers for raspbian

`
 sudo apt-get install raspberrypi-kernel-headers
`

it may take several minutes.
- Second compile the module by:

`
sudo make -C /lib/modules/``` ` ``` uname -r``` ` ```/build M=/home/pi/rasp-platform/drivers modules
`