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

- the deployment of environment(环境部署)

Redis和ProtraceContab服务部署（参见环境部署viki链接：https://github.com/Tibalt/rasp3B-RTU/wiki/%E8%BF%BD%E8%B8%AA%E7%B3%BB%E7%BB%9FRedis%E5%92%8CProtraceContab%E6%9C%8D%E5%8A%A1%E9%83%A8%E7%BD%B2）
https://github.com/Tibalt/rasp3B-RTU/wiki/%E8%BF%BD%E8%B8%AA%E7%B3%BB%E7%BB%9FRedis%E5%92%8CProtraceContab%E6%9C%8D%E5%8A%A1%E9%83%A8%E7%BD%B2

- login 
    
登录追踪系统验证操作者用户信息

    //usr:待验证用户信息
    //pwd:待验证用户登录密码信息（首次企业微信扫码追踪系统设置）
    QString url = QString::fromLocal8Bit("http://trace.csgpower.com.cn/httpclient/validate.do?username=%1&password=%2").arg(usr).arg(pwd);
    QByteArray result =GetLoginInfo(url);
    QJsonObject object = AppInit::Instance()->GetJsonObjectFromString(result);
    QString reason;
    if(object.contains("reason")){
        reason = object.value("reason").toString();
    }
    if(!reason.contains(QString::fromLocal8Bit("成功"))){
        //用户名或密码错误！
    }
    else{
        //用户名密码正确，获取登录成功的操作人员信息，存储以备上传工装测试数据时使用
    }


    //http登录请求发出
    GetLoginInfo(const QString &url)
    {
        QNetworkRequest request;
        QByteArray replyData;
        request.setUrl(QUrl(url));
        QNetworkReply* reply = m_manager->get(request);
        waitForFinish(reply);
        int statusCode = reply->attribute(QNetworkRequest::HttpStatusCodeAttribute).toInt();
        if(reply->error() == QNetworkReply::NoError && statusCode == 200){
            replyData = reply->readAll();
        }
        return replyData;
     }


- get the basic software functions done

完成工装测试功能开发。

工装测试流程执行前，连接redis服务（redis服务端口：6379）

如果redis安装时设置了登录密码，建立redis连接后需要发送密码请求（"AUTH *(pwd)"）;若未设置密码，无需此操作

- prepare to send data to aliyun

联系追踪系统数据库维护人员，商定工装软件测试结果上传至追踪系统后存储表结构字段信息，为测试结束后组织结果上传内容做准备。

- send data to redis in rasp 

测试结束后，根据工装上传的字段信息，组织测试结果内容，发送至redis服务，结果上传至redis成功后，后台ProtraceContab服务会将测试结果传送至追踪系统数据库进行存储。



