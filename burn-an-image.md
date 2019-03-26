**0. TF卡复制系统**

如果你有现成的种子卡，可以直接“卡复制”得到新的tf卡。所以请注意保管好种子卡哦！
*  需要鼠标、键盘、HUMI显示器、USB SD卡读写器、树莓派3B+
*  将USB SD卡读写器接入至树莓派3B+上，插入空TF卡。
*  开机后，在桌面上打开附件中的SD card copier工具，选择*copy form device*和*copy to device*,*copy to device*，当使用如下读卡器时，

![](https://github.com/Tibalt/rasp3B-RTU/blob/master/images/kinston_reader.png)

下拉菜单里一般有四个SD分区，经测试选择使用分区-3，选择其他分区操作时，会提示不能向目标盘写。

*  注：测试远程桌面无法使用SD card copier工具
   ![](https://github.com/Tibalt/rasp3B-RTU/blob/master/images/SDCopier.png)

**一：烧写Image文件及基本参数配置**

* Download the tool in below link.
https://etcher.io/
* flash the raspbian image with etcher downloaded from below link.注：烧写镜像文件或压缩文件均可
http://downloads.raspberrypi.org/raspbian/images/raspbian-2018-06-29/
If the above link does not work, google raspbian-2018-06-29 by yourself.
* You need a rasp 3B or 3B+, HDMI cable, display, mouse and keyboard to go further.
* The first time you boot the image with Desktop, there will be a guide to set the timezone, language, password, network and so on. You can change the language to Chinese and password to "111111", but *NEVER* update the Raspbian as it will make the module in the repository invalid. 
* Open the ssh by sudo raspi-config->5->p2;
* run ***sudo raspi-config*** Select  ***Interfacing Options / Serial*** then specify if you want a    **Serial console (probably no)**  then if you want the Serial Port  **hardware enabled (probably yes).** Then use  ***/dev/serial0*** in any code which accesses the Serial Port;
* set IP in desktop dialogue. //DNS设置为8.8.8.8

**二：底板芯片驱动加载**
1.  MAX7312驱动加载:见MAX7312维基；
2.  SC16IS752驱动加载:见SC16IS752维基.

**三：辅助功能设置（显示及文件操作设置）**
1.  显示设置

  1.1.  强制打开HDMI接口

     connect to your Raspberry Pi via SSH and modify with your favorite text editor (here we will use nano) the file */boot/config.txt*.
*  Open the Raspberry Pi configuration file for editing with this command:
`sudo nano /boot/config.txt`
*  Use arrows to get to the end of the file and add these 3 lines:

`#Always force HDMI output and enable HDMI sound`

`hdmi_force_hotplug=1`

`hdmi_drive=2`

*  uncommenting the line hdmi_safe=1
*  Save the changes by pressing CTRL + O
*  Exit the editor by pressing CTRL + X
*  reboot your Rapberry Pi
*  注：树莓派3B+的HDMI接口默认是智能控制的，上电时会扫描HDMI接口上是否接有显示器，因HDMI接口显示器的开机延时导致开机时树莓派检测不到显示器，导致自动关闭HDMI接口。

1.2. 远程桌面登录设置 

    *  树莓派官方的操作系统默认是不支持windows远程登录功能的，需要安装xrdp,具体操作：ssh登录到树莓派，执行以下命令

    `sudo apt-get install xrdp
    sudo apt-get purge tightvnc xrdp
    sudo apt-get install tightvncserver xrdp
    sudo /etc/init.d/xrdp restart
    netstat  -tnl` 

    检查3350 3389 5910 这三个端口处于LISTEN，一般就没问题了。注：忘了哪条命令出现无法找到文件要更新之类的，按其提示操作。

 
 2.文件操作设置

 因树莓派的操作系统与我们使用的触摸屏兼容性不是太好，导致使用触摸屏双击打开文件不是很灵敏，估计双击打开文件设置成单击打开。 
    将 /home/pi/.config/libfm.conf file文件中的第5行single_click=0修改为single_click=1,然后sudo reboot即可。
至此，树莓工装的整个系统烧写及设置全部完成。整个过程相当繁琐。我们可以使用TF拷贝功能，将整个流程简化成一个简单的TF卡拷贝。具体步骤见***TF卡复制系统***


