* Download the tool in below link.
https://etcher.io/
* flash the raspbian image with etcher downloaded from below link.注：烧写镜像文件或压缩文件均可
http://downloads.raspberrypi.org/raspbian/images/raspbian-2018-06-29/
If the above link does not work, google raspbian-2018-06-29 by yourself.
* You need a rasp 3B or 3B+, HDMI cable, display, mouse and keyboard to go further.
* The first time you boot the image with Desktop, there will be a guide to set the timezone, language, password, network and so on. You can change the language to Chinese and password to "111111", but *NEVER* update the Raspbian as it will make the module in the repository invalid. 
* Open the ssh by sudo raspi-config->5->p2
* windows 远程连接登录树莓派桌面

    树莓派官方的操作系统默认是不支持windows远程登录功能的，需要安装xrdp,具体操作是树莓派开发板上电连接好网络后，ssh登录到树莓派，执行命令

    `sudo apt-get install xrdp
    sudo apt-get purge tightvnc xrdp
    sudo apt-get install tightvncserver xrdp
    sudo /etc/init.d/xrdp restart
    netstat  -tnl` 

    检查3350 3389 5910 这三个端口处于LISTEN，一般就没问题了。注：忘了哪条命令出现无法找到文件要更新之类的，按其提示操作。

* 触摸屏单击打开文件的设置:

    将 /home/pi/.config/libfm.conf file文件中的第5行single_click=0修改为single_click=1,然后sudo reboot即可。
* How do I make serial work on the Raspberry Pi3 , Pi3B+, PiZeroW

      run ***sudo raspi-config*** Select  ***Interfacing Options / Serial*** then specify if you want a    **Serial console (probably no)**  then if you want the Serial Port  **hardware enabled (probably yes).** Then use  ***/dev/serial0*** in any code which accesses the Serial Port。
* set IP in desktop dialogue.
* reboot








