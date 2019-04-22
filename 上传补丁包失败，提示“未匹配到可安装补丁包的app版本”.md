**说明base包没有联网激活，后台没办法校验上传的patch是有效的。**

**解决办法：**

1.安装base包到手机上，打开app，保证联网状态下。

2.查看Logcat日志，过滤TAG为"crashreport",确保有如下信息：

CrashReport: app version is: [2.2.1.10323.33], [deviceId:null|null|db1b5e9e1af8c837], channel: [], base tinkerId:[xxxxx], patch tinkerId:[], patch version:[]

<1> 如果base tinkerId的数据为空说明此base包无效,请参考官网demo并检查自己的工程配确认置是否正确集成了tinker组件。

<2> 如果看不到这条日志，说明app没有默认开启autoCheckUpgrade = true，此参数默认是true,可以查看本地是否有修改这个值。如果确认没有修改，可能是因为热更新模块没有初始化成功引起的。可以查看一下app启动过程Logcat日志看看是否存在错误信息。下面列出可能引起初始化错误的可能：

接入热更新模块后，在初始化之前需要将此前crash模块初始化代码注释掉，请确保本地没有下面这行代码，如果有请先删除。

`CrashReport.initCrashReport(getApplicationContext(), "注册时申请的APPID", false); `


app升级和热更新和crash模块统一初始化方法如下：

`Bugly.init(getApplicationContext(), "注册时申请的APPID", false);`


3.如果步骤2成功了，看到了base tinkerId的数据，那么还需要确保base包启动后上报tinkerId成功。对应的logcat日志为

CrashReport: [Upload] Success: 804

进入运营统计或者异常上报页面查看是否有base包对应的版本号码存在，如果没有说明base包还未联网激活。