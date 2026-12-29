# N1229-43d28a9 · T4 R02 软件门禁

[产品源码 a4b5fd491810ea2bc4771a3590077ba7e83eb63c](https://github.com/pan277942135/Yujian_App_Aistudio/commit/a4b5fd491810ea2bc4771a3590077ba7e83eb63c) · [主干状态 ae1706532be2ff22412f452f8331bd7502a6e862](https://github.com/pan277942135/Yujian_App_Aistudio/commit/ae1706532be2ff22412f452f8331bd7502a6e862)。本地软件检查与控制面准入通过，main 回读一致。真实设备结论待本轮封存。冻结计划 b7c3b7912f8f5bfaff1cb3189a54aec3a4540259c0becefa2e108b2af0c3cc79。继承前轮和历史累计，禁止借用旧包结果。无发布。

从 cae9c1d 继续，负责人追加两轮集中修复。R02 针对确认框 FeedbackUi.kt 第 138 行未绑定焦点，改由安全按钮自身完成子组合后请求。安全页按普通滚动列真实按钮定位，继续验证取消、确认与登出回调。保留照片绘制回执和光影参数，C0 直接读取本次绘制尺寸，移除重复显示列表录制，阴影用等几何圆角图元。流金绘制顺序与原照身份仍为门禁。

API 36 独立游客与 API 30 原游客升级串行执行。增加游客双击和无长重详情保存。STALL 和 TEST_COPY 累计已有两次，保留原判据。T1、T3 和三次快门保持封存。


Gradle 本地增量一次，6m 45s，431 actionable tasks: 129 executed, 302 up-to-date。单测及 Lint 汇总如下，fresh 仅指本次写入 XML 的测试数。安装回执另列。

~~~
Counter({'tests': 1730, 'fresh': 1558, 'errors': 0, 'skipped': 0, 'failures': 0})
Counter({'Warning': 104})
~~~

本地私有 packages/m5d/

文件 | 字节 | SHA256
---|---:|---
|app-debug.apk|289225140|817ab22c086d17cbda05c565827c275ab9d0aff742106ef6298e293952d4d042|
|app-debug-androidTest.apk|8404062|23e6a94881f00079a2b1ae29660faf33330e8482ea0e3cb1aa0cca9592778316|
|recognition-ui-debug-androidTest.apk|259955372|d6a427aaac98dfd64a70a1fec3d156ef85844f56ff31533e21f65f86ef0e0050|

### 修改范围

- app/src/androidTest/java/com/yujian/ai/AccountR2LocalRuntimeTest.kt
- AquaGlassHeroCard.kt
- HomeGoldTest.kt
- recognition-ui/src/main/java/com/yujian/ai/ui/feedback/FeedbackUi.kt
