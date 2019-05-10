## 系统要求

min sdk > 21
即 Android 5.0以上的系统版本

## 引入wonderbits库

在app.gradle下
加入
~~~ gradle
implementation "cn.wonderbits:ble:1.0.1"
~~~

## 初始化wonderbits

~~~ java
WBBle.init(this)
.setDebuggable(true) // 会输出日志和错误toast
~~~

## 扫描蓝牙设备

~~~ java
 WBBle.get().startScan(object : IScanCallback {
            override fun onFailed(msg: String) {
            // 申请打开蓝牙
            WBBle.get().requestBluetoothEnable(this@MainActivity)
                Log.e(TAG, msg)
            }

            override fun onSuccess(devices: List<BleScanDevice>) {
                toast("扫描成功")
                // devices为扫描到的蓝牙设备列表
            }

        })
~~~


## 连接蓝牙设备

当扫描成功后，用户主动点击某个蓝牙设备，则需要进行连接

~~~ java
WBBle.get().connectDevice(this, devices[0].device, object : IConnectCallback {
                override fun onConnected() {
                    runOnUiThread {
                        toast("成功连接设备")
                    }
                }

                override fun onDisconnected() {
                }

                override fun onFailed(msg: String) {
                    runOnUiThread { toast(msg) }
                    Log.e(TAG, msg)
                }

            })
~~~

## 连接蓝牙成功

这样就成功开启服务，等待JS SDK连接了。

返回[JS SDK文档](http://js.doc.wonderbits.cn)进行接下来操作即可。