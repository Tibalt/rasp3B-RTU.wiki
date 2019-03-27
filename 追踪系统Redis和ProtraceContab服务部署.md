
## Redis安装及自启动部署 ##

    1.解压redis.rar 文件到一个指定目录下后会出现一个名为redis的文件夹。
    2.打开redis文件夹，然后同时按下“Shift”键 和“鼠标右键”会出现一下对话框，选择“在此处打开命令窗口”，出现cmd命令窗口，并定位到redis文件夹位置（也可自行打开cmd窗口然后切换至redis文件夹路径）
    3.cmd命令窗中输入“redis-server --service-install redis.windows-service.conf --loglevel notice --service-name redis”
    4.输入以上命令后回车
    5.同时按下windows键和R键，打开运行窗体，输入services.msc回车后，会弹出服务窗界面（也可从控制面板中打开服务弹窗界面）
    6.在本地服务中，找到redis服务，右键选择“启动”，如果状态更新为显示“已启动”则设置成功。
    

## ProtraceContab服务部署 ##

用instsrv.exe /srvany.exe 注册windows 服务方法：

    1. 将脚本拷贝到相应的目录下，打开命令窗口，注册服务： x:/xxx/instsrv 服务名 x:/xxx/srvany.exe (注意得使用"/")  -------- 将srvany.exe 注册成系统服务
    2. regedit打开注册表
    3. 进入HKEY_LOCAL_MACHINE/SYSTEM/CurrentControlSet/Services/服务名
    4. 右键-新建-项 填入 Parameters
    5. 打开Parameters,右键-新建-字符串值 Application
    6. 双击Application 填入 应用程序的绝对路径，如D:\protracecrontab\saveGz.bat
    7. 右键-新建-字符串值AppDirectory
    8. 双击AppDirectory 填入 应用程序的工作目录，如D:\protracecrontab，通过srvany.exe 启动注册表中定义的.exe 应用
    9. 启动服务


