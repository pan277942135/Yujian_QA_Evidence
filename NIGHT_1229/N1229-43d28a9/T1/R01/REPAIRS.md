T1 首轮批修已推送，当前仅软件门禁通过。上轮验收仍对应 eba7161，修复效果以 R02 实测为准。未发布。

- 主干[代码](https://github.com/pan277942135/Yujian_App_Aistudio/commit/0356e363ce36207c56e1111d63ff132132995c2a) 0356e363ce36207c56e1111d63ff132132995c2a 与[状态](https://github.com/pan277942135/Yujian_App_Aistudio/commit/f56c0ddc6e9e775ca4a3fb603e3b6c39642fada4) f56c0ddc6e9e775ca4a3fb603e3b6c39642fada4 已回读，准入通过。[control-plane-admission](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52583254596) success · [Android CI](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52583254538) in_progress。
- ROUTE 由 MotionHeading 和 VisibleSupport 复核连续截面、眼部和尾部方向。线索矛盾时仍保留无向路径。FOREIGN_LINE 与 FOREIGN_HAND 由 WaveIsolation 投影禁动区，ScanWave 与距离场使用一致隔离。MotionIsolation 处理边缘手腕，保留内部鳍。RealmMaster 增加调试送绘与采用回执。FishScanRevealScene 将增强调度放到距离场计算前。
- SHUTTER_TIMEOUT 由 IdentifyScreen 与 CaptureRequest 按请求隔离终态，选择 15 秒作为 CameraX 静态图回调恢复上限。进入识别后不计此超时。迟到回调只处理已退役的临时文件。分类低置信与方向夹具保持原判据。
- GCP 本机 JDK 21 Gradle 单图构建，6 分 59 秒，431 个任务执行 132 个、复用 299 个。单测 1726 项，1554 项本次产生结果，失败、异常、跳过均为零。另 2 项宿主隔离验证通过。lint 无错误，104 警告。API 36 三包设备回读一致，正式业务轮另记。

~~~
3d0e5c56989c1ecca5d97097bb3e27d3ffaa70269114d27c8ce7ae8344294d6b  app-debug-androidTest.apk
3cd4b3466efa0068332b4b36fb55edb5fd3b70771c8a7969c0fbc9f1d74523f6  app-debug.apk
0f81d6c3f79d49b93dee1aa7ee2b3fc9f6e3e256196b2e2bcf5707a290355d08  recognition-ui-debug-androidTest.apk
fcd04032f75d45a3404cb652a2e9193d8ee7608f4c5ce9207b5d2d9ecae4022b  full.patch
~~~
