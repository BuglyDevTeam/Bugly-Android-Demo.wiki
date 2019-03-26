1.因为bugly安卓版本sdk热更新是基于tinker的，所以先阅读tinker官方上已经讨论的相关问题

https://github.com/Tencent/tinker/issues?utf8=%E2%9C%93&q=%E5%8A%A0%E5%9B%BA，
这有利于提升大家查找定位问题的效率。

2.关于加固有一个容易混淆的点，base包是加固前的apk还是加固后的，答案是：加固前的apk作为基准包用来生成patch

3.注意tinker-support.gradle文件中配置isProtectedApp = true