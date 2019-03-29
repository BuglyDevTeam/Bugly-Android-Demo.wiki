**在app端初始化的时候创建监听器**：

**1. 全量升级状态回调**：Beta.upgradeStateListener = new UpgradeStateListener() 

**2. 补丁回调接口**：Beta.betaPatchListener = new BetaPatchListener()
可以监听补丁接收、下载、合成的回调等

**注意几个有用的初始化参数**：

设置是否开启热更新能力，默认为true Beta.enableHotfix = true;

设置是否自动下载补丁 Beta.canAutoDownloadPatch = true; 

设置是否提示用户重启 Beta.canNotifyUserRestart = true; 

设置是否自动合成补丁 Beta.canAutoPatch = true;