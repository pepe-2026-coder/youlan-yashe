# 幽兰雅舍

窗下有一张古琴，琴旁摆着一壶茶。抬起双手，右手轻拨琴弦，左手在徽位轻点或按弦走音，听散音、泛音与按音的变化。

## Android 构建

此仓库用于 PICO Vibe Lab 构建《幽兰雅舍》2.0.7（版本号 12）。工程由团结引擎 2022.3.62t20 导出，包含 Android 启动模块、预编译的 ARM64 运行库和场景数据。编辑器工程和签名密钥不包含在内。

使用 JDK 17、Gradle 8.7 和 Android SDK 35。将 ANDROID_HOME 指向本机 SDK 目录，在仓库根目录执行以下命令。

~~~sh
gradle :launcher:assembleRelease -x lintVitalRelease
~~~

生成的安装包位于 `launcher/build/outputs/apk/release/launcher-release.apk`。本地构建使用 Android 默认调试签名。应用包名为 `cn.youlan.study.xr`。

## 体验

请在支持手势追踪的 PICO 设备上启用手势追踪，坐在有足够活动空间的位置，让双手保持在头显摄像头可见的范围内。
