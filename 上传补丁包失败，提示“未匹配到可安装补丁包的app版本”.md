**说明base包没有联网激活，后台没办法校验上传的patch是有效的。**

**解决办法：**

1. 安装base包到手机上，打开app，保证联网状态下。

2. 查看Logcat日志，过滤TAG为"crashreport",确保有如下信息：

CrashReport: app version is: [2.2.1.10323.33], [deviceId:null|null|db1b5e9e1af8c837], channel: [], base tinkerId:[xxxxx], patch tinkerId:[], patch version:[]

如果base tinkerId的数据为空说明此base包无效,请参考官网demo并检查自己的工程配确认置是否正确集成了tinker组件。

3. 如果步骤2成功了，看到了base tinkerId的数据，那么还需要确保base包启动后上报tinkerId成功。对应的logcat日志为

CrashReport: [Upload] Success: 804

进入运营统计或者异常上报页面查看是否有base包对应的版本号码存在，如果没有说明base包还未联网激活。