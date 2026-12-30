# N1229-43d28a9 · T4 R03 软件门禁

[产品源码 3b187e2fb228130b96de047b9743936710290422](https://github.com/pan277942135/Yujian_App_Aistudio/commit/3b187e2fb228130b96de047b9743936710290422) · [主干状态 7e092915d08a44d9c0854a89df312fe645f24804](https://github.com/pan277942135/Yujian_App_Aistudio/commit/7e092915d08a44d9c0854a89df312fe645f24804)。本地软件检查与控制面准入通过，main 回读一致。真实设备结论待本轮封存。冻结计划 b7c3b7912f8f5bfaff1cb3189a54aec3a4540259c0becefa2e108b2af0c3cc79。继承前轮和历史累计，禁止借用旧包结果。无发布。

从 ae17065 继续。T2 记录手记注入缺字。独立排查发现 300 码点手记中间插入时，旧逻辑只保留新字符串前 300 个码点，会丢弃原文末尾。主编辑器保留选区和组合状态，按新输入的末端截掉超量插入，并保留溢出提示。另一编辑入口同步保护已有尾部。新增 JVM 码点、表情、选区及插入反例，另设 Compose 真实输入回归。系统丢注入事件仍需单独验证。

保留上游及 STALL 停测。独立回归包括双端升级或首装、保存与取消、原照身份、焦点与手记编辑。无登录账号或现场真机时不替代签字。本轮截止后暂停。


Gradle 本地增量一次，6m 53s，431 actionable tasks: 140 executed, 291 up-to-date。单测及 Lint 汇总如下，fresh 仅指本次写入 XML 的测试数。安装回执另列。

~~~
Counter({'tests': 1735, 'fresh': 1563, 'errors': 0, 'skipped': 0, 'failures': 0})
Counter({'Warning': 104})
~~~

本地私有 packages/m5e/

文件 | 字节 | SHA256
---|---:|---
|app-debug.apk|289228405|6ef0f19dbf3c03bfb1d09956aafc3569dfe5ef0c2c2d5400f8a678d14acbfcb7|
|app-debug-androidTest.apk|8409469|fe109632d8e46d80de49cd45bb5c57a54a34961421e06136c0fbb81cb867056d|
|recognition-ui-debug-androidTest.apk|259958637|1f56870257fcfc41488162470382367026bcfa4d2d413c552e7289d794d2b5d5|

### 修改范围

- app/src/androidTest/java/com/yujian/ai/ResultSurfaceR253RuntimeTest.kt
- recognition-result-ui/src/main/java/com/yujian/ai/ui/screens/RecognitionResultScreen.kt
- recognition-ui/src/main/java/com/yujian/ai/ui/recognition/v3/ResultStoryLimit.kt
- recognition-ui/src/main/java/com/yujian/ai/ui/recognition/v3/ResultSurface.kt
- recognition-ui/src/test/java/com/yujian/ai/ui/recognition/v3/ResultStoryLimitTest.kt
