T4 首轮本地软件门禁通过，设备结论待采集。T1、T3 的停测保持有效，未重开旧轮次。

## N1229-43d28a9 · 集中修复

从 f56c0dd 开始，[产品提交](https://github.com/pan277942135/Yujian_App_Aistudio/commit/9ebb441e8a5cceb600fb78fa76c321fcd6b4377e) 与[状态提交](https://github.com/pan277942135/Yujian_App_Aistudio/commit/cae9c1d985f09c1298540b98563b194d7415fc01) 已在 main 回读。控制面准入通过，CI 后台跟踪。未发布。

- T2 四组翻卡期间出现 345 次 C0 图层制备，关录同样有严重长帧。AquaGlassHeroCard、AquaGlassHomeScreen、HomeC0Frames 限制复用范围到当前分页器，校验所有者、记录、原照摘要、会话、代际、尺寸、密度、绘制方案和当次绘制回执。上限四页及 8 MiB。AquaGlassOptics、HomeR3Optics、CarouselSnapshotActivity 在移动中仅复用同视口有效折射快照，静止恢复。保留光影和原效果，不推定渲染排队已解决。
- HomeC0FramesTest、CarouselSnapshotTest 新增四项，覆盖身份切换、过期、几何不匹配、容量淘汰和滚动状态解绑。AccountPrivacyRuntimeTest、AccountR2LocalRuntimeTest、FishGuideR2RuntimeTest 对齐当前界面文案、滚动和缺图预期，保持注册、隐私与生产交互规则。
- 2026-12-29 23:02 UTC 起本地增量一次，7 分 13 秒，431 项任务中 300 项最新。单测 XML 1730 项，1558 本次写入，172 复用，无失败、错误或跳过。Lint 104 警告，无错误。Debug、两个测试包和识鱼 Release Kotlin 编译通过。
- 计划 b7c3b7912f8f5bfaff1cb3189a54aec3a4540259c0becefa2e108b2af0c3cc79。继承 405、906、1194 项，另设九项本轮保护。旧包通过项不迁签。API 36 独立首装、API 30 同一隔离游客覆盖安装。预设复验采用原应用帧时序、设备日志、安装回读、实际记录与仪器结果。

### 本地 SHA256

~~~
83882a2d0285a61991a8e42e9d5abd17e74d99e81c07efda5d202a886d658bb7  app-debug-androidTest.apk
24e8c1175515ef068ad6ab88a6a6f96e1e36ee4bd70f24245ea68ca56d02bdfc  app-debug.apk
181be807e5608a0066d9b37d1ab6573f90081866ebfb8ae1a606484f5246f94c  recognition-ui-debug-androidTest.apk
1397ca3a56ba4f025b6a515ca3accd00803ddfe0886c8ab0ed38f9eb05b06a38  full.patch
~~~
