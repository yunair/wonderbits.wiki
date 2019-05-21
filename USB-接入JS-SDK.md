## 系统要求

min sdk > 21
即 Android 5.0以上的系统版本

## 引入wonderbits库

在app.gradle下
加入
~~~ gradle
implementation 'cn.wonderbits:usb:1.0.0'
~~~

## 配置 packagingOptions

在项目`build.gradle`文件里的加入packagingOptions设置。

~~~ gradle
android {
    packagingOptions {
        exclude 'META-INF/INDEX.LIST'
        exclude 'META-INF/io.netty.versions.properties'
    }
} 
~~~

## 初始化wonderbits

~~~ java
WBUsb.init(this)
     .setDebuggable(true); // 会输出日志和错误toast
~~~

## 扫描串口设备列表

~~~ java
List<UsbSerialDriver> drivers = WBUsb.get().search();
~~~            

## 连接串口设备

当扫描成功后，用户主动点击某个串口设备，则需要进行连接。

~~~ java
WBUsb.get().connect(drivers.get(0), new IConnectCallback() {
            @Override
            public void onFailed(@NotNull String msg) {

            }

            @Override
            public void onConnected() {
               // 成功连接设备
            }
        });
~~~

## 连接蓝牙成功

这样就成功开启服务，等待JS SDK连接了。

返回[JS SDK文档](http://js.doc.wonderbits.cn)进行接下来操作即可。

## 退出App时关闭服务

~~~ java
WBUsb.get().close();
~~~