## 系统要求

min sdk > 21
即 Android 5.0以上的系统版本

## 引入wonderbits库

在app.gradle下
加入
~~~ gradle
implementation 'cn.wonderbits:usb:1.0.2'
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

## 配置compileOptions

~~~ gradle
android{
 compileOptions {
    sourceCompatibility 1.8
    targetCompatibility 1.8
 }
}
~~~

## 配置Jitpack依赖

最外层build.gradle文件里


~~~ gradle
allprojects {
    repositories {
        // 原有的不变，新加入
        maven { url "https://jitpack.io" }
    }
}
~~~

## 添加配置到你的项目中

- 复制[device_filter.xml](https://raw.githubusercontent.com/yunair/wonderbits/master/app/src/main/res/xml/device_filter.xml) 到你项目的`res/xml/`目录下.
- 配置你的`AndroidManifest.xml`文件，当usb设备插入时，获取通知。

~~~ xml
<activity
    android:name="..."
    ...>
  <intent-filter>
    <action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED" />
  </intent-filter>
  <meta-data
      android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"
      android:resource="@xml/device_filter" />
</activity>
~~~

## 初始化wonderbits

~~~ java
WBUsb.init(this)
     .setDebuggable(true); // 会输出日志和错误toast
~~~

## 扫描串口设备列表

~~~ java
List<UsbDevice> drivers = WBUsb.get().search();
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