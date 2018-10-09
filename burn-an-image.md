- Download the tool in below link.
https://etcher.io/
- flash the raspbian image with etcher downloaded from below link.
http://downloads.raspberrypi.org/raspbian/images/raspbian-2018-06-29/
If the above link does not work, remember the link is of version raspbian-2018-06-29
- You need a rasp 3B or 3B+, HDMI cable, display, mouse and keyboard to go further.
- The first time you boot the image with Desktop, there will be a guide to set the timezone, language, password, network and so on. You can change the language to Chinese and password to "111111", but *NEVER* update the Raspbian as it will make the module in the repository invalid. 
- Open the ssh by sudo raspi-config->5->p2
- set IP in desktop dialogue.
- reboot