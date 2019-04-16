错误如下：

> Cleartext HTTP traffic to android.bugly.qq.com not permitted

解决方法：
1.在res下新建xml目录，新建文件network_security_config.xml
```xml

<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">android.bugly.qq.com</domain>
    </domain-config>
</network-security-config>

```

2. application下加入android:networkSecurityConfig="@xml/network_security_config"