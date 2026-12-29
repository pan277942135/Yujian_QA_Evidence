T2 首轮 20 分钟初筛未全过。Q04 两条独立记录和 Q05 的手记持久化取得实证。Q03 改鱼种与翻面未完成。未授权发布。

UTC 19:59:23 至 20:19:23，不重置计时，窗口内最后一次补证在 683.57 秒。API 36 独立空白测试盘，三包回读一致。[同源软件与 CI](../../T1/R01/REPAIRS.md)。分支和动效不借此解除 T1 门禁。

- Q01 冷启显示空首页，相册、快门可用。未观察到教学跳过操作，首帧闪回仍需逐帧确认。
- Q02 以 A02 做已知头向样本，另一张 A12 为未知，分别进入 SWIM、IN_PLACE 并确认首绘。快门实际 onImageSaved，随后 MASK_UNAVAILABLE，未获动态交接。分支名不等于视觉通过。
- Q03 首个缺口为鱼种面板选择器未匹配候选，未改鱼种。长重成功，长手记输入有丢字，尚需区分模拟键入、IME 与产品。A/B 控件未命中，首笔记录背面状态 NONE。
- Q04 游客首次两项均填回首页、第二次均空到记忆，0→1→2，各一次提交，落页正确。两张不同图片重启后均按字节数、摘要、解码核对。未代签首存提示与飞行动效。
- Q05 首次定位因卡片语义节点未标 clickable 中断。保留原录像。按鱼种、长重和时间区域回到目标卡，编辑后保存、再取消另一次修改。只有显式保存内容在强停重开后仍显示。原始 guest 快照没有改写，详情的 localCatchOverlays 叠加编辑另证。翻面未触发。
- Q06 两次重启有两条同身份游客数据，均能回到首页。跨账号与统计完整核对未签收。未使用真实外部身份。后续按原清单独立验证。

# T2 20 分钟初筛
本轮自首次启动累计 683.57 秒。限时按首次启动后 1200 秒截断。仅汇总现场采集，不代签逐帧、归属或人工验收。
测试源码 `0356e363ce36207c56e1111d63ff132132995c2a`，包摘要 `3cd4b3466efa0068332b4b36fb55edb5fd3b70771c8a7969c0fbc9f1d74523f6`。

|采集|对应项|累计秒|状态|观测|
|---|---|---:|---|---|
|qLaunch|Q01|16.18|已采集|{'skip': False, 'album': True, 'usable': True}|
|qKnown|Q02|81.74|已采集|{'mode': 'SWIM', 'drawn': True}|
|qSpecies|Q03 RES/R11|102.86|已采集|False|
|qResultFlip|Q03 A02|111.69|已采集|0|
|qSAVE01|Q03 Q04 SAVE01|179.26|已采集|{'count': 1, 'measure': True, 'correctTarget': True}|
|qCard|Q05 A02|189.81|需核对|None|
|qUnknown|Q02|272.12|已采集|{'mode': 'IN_PLACE', 'drawn': True}|
|qSAVE08|Q03 Q04 SAVE08|292.17|已采集|{'count': 2, 'measure': True, 'correctTarget': True}|
|qCamera|Q02|326.98|已采集|{'mode': None, 'drawn': False}|
|qRestart|Q06|346.48|已采集|{'count': 2, 'home': True}|
|qTarget|Q05|468.98|已采集|0|
|qEdit|Q05|490.47|已采集|{'changedStories': 0, 'cancel': False}|
|qCancel|Q05|515.60|已采集|{'changedStories': 0, 'cancel': True}|
|qBack|Q05|527.74|已采集|None|
|qEditRestart|Q06|545.40|已采集|{'count': 2, 'home': True}|
|qStoryReadback|Q05 Q06|683.57|已采集|{'savedPrefix': True, 'cancelledAbsent': True, 'identity': True}|

缺项须逐项对照 Q01–Q06。未取得同源确认的项目继续挂账。

## 私有原件摘要

- t2_qBack eed7ac00e71e54be1c8cda6cab6005e3ffa4b246c24119f0a77845c9adb8c6d6
- t2_qCamera 071a918036d4fe4d7043745edbedb01ae82c348a9b9be228fe7c360c2079e29d
- t2_qCancel 49b84c7ce7e3d8ea100ddf231d762097a90081c9000c3defef40d717fe3ca6dc
- t2_qCard 34fbf3ce6ea998742597f238364c69171c87bcce07082190e23986f860e8f420
- t2_qEdit fe0b52d1776cd682775450d566716d36405acde3c36573a7f3d709d31f8a5252
- t2_qEditRestart e374591f9fc01633f0e3ff9ee5768d992d1fc6a9d2fee641d5eebf1ff5a075bc
- t2_qKnown 517789282ef10ae9870fbaf3a97eb1ed559f6f5f29d0ad4a1d7e93c8ab1feb84
- t2_qLaunch acb58cbbab3cc761c2e098c96618f7bcd012c61a0454ef36a63da7bb4858200b
- t2_qRestart 09e4e6ec504c8802b02f67a328489e035daf7b834001c4d6a58e8f73e63160e2
- t2_qResultFlip 931c0af128e09f2683e0baaa5231cbba54dcde36b93f36c335e295170f0e2a73
- t2_qSAVE01 18b1a3dfe5de28a85e69772f5c2951eabd64bde4b0cc34e47dd866f495c15529
- t2_qSAVE08 bf38ee11ff87486941fa9cc91a343c5814a3cb45d095a7bd443d51df270d6576
- t2_qSpecies dc06f2b51d8e3e520b470733dd438c60842faff538cadba3d07990108e5a5120
- t2_qStoryReadback 8b514fa4af948bd6b32c8352f50d8d316328d4811f8bfcf33a9974634329487f
- t2_qTarget b1358f9dce8b2f87f513556e07efe2d05396ce5115bd65005fecb7d262c4e51b
- t2_qUnknown 23e28d9c901b0a32cd2f364cce7717127e1c7630fab369e4b9625b42b70b36c2
