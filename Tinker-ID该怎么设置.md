# 1. Tinker ID的作用

在运行过程中，我们需要验证基准apk包的tinkerId是否等于补丁包的tinkerId。这个是决定补丁包能运行在哪些基准包上面，一般来说我们可以使用git版本号、versionName等等。

# 2. Tinker ID保存在哪里
通过assembleRelease构建出来的base包，打开AndroidManifest.xml
`

        <meta-data
            android:name="TINKER_ID"
            android:value="2.0.3_0329-14-51-20" />`

# 3. Tinker ID必须保证唯一么
是的，如果两个base包的tinkerid是一样的，并且都联网激活了，那么后续补丁上传到后台的时候会出现匹配错误

# 4. 如何保证Tinker ID的唯一性
有两种方法：
<1> 我们建议用户默认开启autoGenerateTinkerId=true，自动生成的tinkerid会保证唯一性meta-data属性，默认规则是版本号_时间戳
<2> 用户自己设定规则，比如参考插件的方式使用时间戳