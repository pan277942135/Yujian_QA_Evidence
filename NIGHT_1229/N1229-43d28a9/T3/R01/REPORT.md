T3 首轮未通过。已用 1/3，检查器 JOINT_DIAGNOSIS，余 2 冻结。本轮不再追加，独立问题移交 T4 首轮。

## N1229-43d28a9 · UIUX_1229

2026-12-29T21:58:34+00:00 至 2026-12-29T23:00:52+00:00，设备动作跨度 62.3 分钟。计划 b352a2306c5fb8f71ecff50bbc676e9cd6e5c5a7b13e4ed7b55c8a8eefe12139。已索引 52 组原检查及 15 组鱼境。通过/失败/受阻/未跑分别为组 0/0/63/4、设备 314/0/832/48，有效覆盖 26.30%。宿主 48 项 3/0/25/20，另有 19 项现场待验。设备采集 52 次，见 attempts.csv。原始物料私有留存。

批次|断言|通过/失败/受阻/未跑
---|---:|---
|品牌图标|56|0/0/50/6|
|启动|72|0/0/56/16|
|首次体验和鱼境|1032|314/0/696/22|
|真实交接|34|0/0/30/4|

- 复用 T1 R02 [源码](https://github.com/pan277942135/Yujian_App_Aistudio/commit/0356e363ce36207c56e1111d63ff132132995c2a)、[远端](https://github.com/pan277942135/Yujian_App_Aistudio/commit/f56c0ddc6e9e775ca4a3fb603e3b6c39642fada4) 和本地三包。两机 x86_64、标准 720×1600、280 dpi、动画 1×。新装、恢复、完成态分别核对，独立 skip36 与 upgrade30 请求 4 GiB，模拟器实际创建 6 GiB 数据盘。模拟器 API 36 与 30 各 15 组，受控断言成功 30/30，演示前后归档不变 30/30。普通随机另计。未据汇总日志签零副作用。
- [主机采样](API36.md) 630 组全数值合格。两机实际视频共 52 段，28552 帧。原始 PTS 与屏幕状态对齐 {'INSUFFICIENT': 745, 'VISUAL_REVIEW_REQUIRED': 5}。最长录屏帧间隔 5345.19 ms 含静态。frames.csv 为灰度缩略帧的相邻差，不能替代设计图逐像素复核。API 30 的相同回调仅对相同内容去重后核验独立功能，W03 动作时间不一致仍保留。查 clock-exceptions.csv、waters.csv 和 axes.csv。
- 两机真实首存均核对原图、唯一记录、详情返回和冷开摘要。升级已有记录游客后原记录与照片摘要保留，升级空游客另列缺口。第一台的系统权限包与资源前缀不同，首次控件未命中已保留，绑定当前弹窗的实际按钮完成拒绝。缺登录、网络异常、故障注入和部分逐帧对照的项分别挂账。未对后端发请求做授权验证。

### 真实业务模型分段

- fresh30-firstReal DETECTOR 558 ms
- fresh30-firstReal CLASSIFIER 1281 ms
- fresh30-firstReal MAGIC_TOUCH 11900 ms
- fresh36-firstReal DETECTOR 243 ms
- fresh36-firstReal CLASSIFIER 226 ms
- fresh36-firstReal MAGIC_TOUCH 7520 ms

### 提交与交接

本阶段无产品改动。此前单测 1726、Lint 零错误，[控制](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52583254596) 和 [Android](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52583254538) 已成功。新登记 5 组证据缺口，未签产品问题关闭，历史独立停止仍有效。下一步按冻结影响面集中修复，并在 T4 首轮交审。私有断点 t3runner/r1。

3d0e5c56989c1ecca5d97097bb3e27d3ffaa70269114d27c8ce7ae8344294d6b  app-debug-androidTest.apk
3cd4b3466efa0068332b4b36fb55edb5fd3b70771c8a7969c0fbc9f1d74523f6  app-debug.apk
0f81d6c3f79d49b93dee1aa7ee2b3fc9f6e3e256196b2e2bcf5707a290355d08  recognition-ui-debug-androidTest.apk
fcd04032f75d45a3404cb652a2e9193d8ee7608f4c5ce9207b5d2d9ecae4022b  full.patch

