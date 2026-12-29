# M5 本地候选和软件门禁

本地软件通过，设备验收另计。T1–T4 上限 3、3、3、5。历史 R1 和 FLOW_R2 保持封存。未授权发布。

- [源码](https://github.com/pan277942135/Yujian_App_Aistudio/commit/eba716195e96347739fd1f949a5c3e60289e2bcb) `eba716195e96347739fd1f949a5c3e60289e2bcb`
- [状态](https://github.com/pan277942135/Yujian_App_Aistudio/commit/4d2b7550f0144bd5d33639f61e34d0e68c9b19e9) `4d2b7550f0144bd5d33639f61e34d0e68c9b19e9`。已回读。
- [M4 控制面失败](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557747405) 为合并后源码前移。已同步并通过[后续检查](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557976364)。
- 同一个 Gradle 任务图完成 projects、定向及全模块 test、lintDebug、Debug、AndroidTest 和识鱼模块 Kotlin 兼容编译。JDK 21。未执行 clean。1718 项，失败 0，异常 0，跳过 0。警告 104。
- 设备计划 `69eb5b06afe39df0f5902fce2fde2630e4e923e3f0af341d8726fc4469e8b324`。320 个索引保留。五鱼、三入口、方向、外物与兼容扩展后共 405 个设备断言。36 个离线对照另列。
- 同源历史回放中五鱼曾因排除区非空全部回退。MotionInput 先按同源支撑隔离，RealmMaster 先存基础动作，增强只在窗口内竞争画面。锁后不得换图。保留原图与存档审查。A43、A45 使用原图和手工轮廓，未恢复不存在的原始蒙版。同源离线回放显示 A01 断续，A02、A04、A05 轴向窄段，A12 尾向含混，五者方向均为空。前四预期前游，方向缺陷开放。正式动作和异物需要实屏证据。
- 快门冻结预览统一使用首图投影。历史角点误差 44.493 px，离线重新拟合约 0.394 px，设备结果另判。旋转保留同次进度。仪器报告改用目标应用缓存并回读。

## 本地包

- app-debug.apk · 287867781 B · `e4ac270305a28213c6df37e58e3de8ce25300741eadb4be6eb9cf6e0daa756da`

- app-debug-androidTest.apk · 8402981 B · `e00b71c431513becd5923ef01f105eed797862689a86d15bd67c1257b1adc841`

- recognition-ui-debug-androidTest.apk · 258598013 B · `923a3c77f9d36b45c49781f1d7c1f281084ee8039611e9e2ebce56bfd613670d`

- 132ac5a [Android CI](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557747505) in_progress

- 132ac5a [control-plane-admission](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557747405) failure

- 4f8cec8 [Android CI](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557976352) pending

- 4f8cec8 [control-plane-admission](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557976364) success

- 4f8cec8 [Normal Home Spec Governance](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557976247) success

- 4f8cec8 [Page Freeze Pipeline W1 Contract](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52557976148) success
