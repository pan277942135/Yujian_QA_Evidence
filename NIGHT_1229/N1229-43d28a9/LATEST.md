# N1229-43d28a9

开发主干，未发布。按顺序查阅以下回执。

- [M0–M3 接管、准入与审查](https://github.com/pan277942135/Yujian_QA_Evidence/blob/499cd7fdbc88cbf465155e2722cd72a32c7ea601/NIGHT_1229/N1229-43d28a9/M3/REPORT.md) · 43d28a9
- [M4 合并及恢复](https://github.com/pan277942135/Yujian_QA_Evidence/blob/2d519b8824e462516dbe9a48b8d559dcbd458b22/NIGHT_1229/N1229-43d28a9/M4/REPORT.md) · 132ac5a
- [M5 设备候选](https://github.com/pan277942135/Yujian_QA_Evidence/blob/c56d716ff80e71716f2074e78d4d275ea67c2e59/NIGHT_1229/N1229-43d28a9/M5/REPORT.md) · eba7161 和状态 4d2b755 已回读。[Android CI 成功](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52560290940)
- [T1 R01 进展](https://github.com/pan277942135/Yujian_QA_Evidence/blob/494abad8542f6a76dfd3a119d4feb9385d308e2f/NIGHT_1229/N1229-43d28a9/T1/R01/EXPOSURE.md) · [本轮结论](T1/R01/REPORT.md)。已测 eba7161，未通过，剩余 2 轮。
- T2、T3、T4 未开轮，分别剩余 3、3、5。

[T1 R01 封轮](https://github.com/pan277942135/Yujian_QA_Evidence/blob/b95fae731dfa5642d6e4ec8f2b104b07f99d92cd/NIGHT_1229/N1229-43d28a9/T1/R01/REPORT.md) · [批修与本地构建](T1/R01/REPAIRS.md) · main 0356e36，状态 f56c0dd。T1 R02 已安装并进入五鱼，剩余新候选 1、3、3、5。R02 实屏验收进行中。

[T1 R02 首批实测](https://github.com/pan277942135/Yujian_QA_Evidence/blob/08704f2e02696e5a42671ace008333fc75bfc134/NIGHT_1229/N1229-43d28a9/T1/R02/INITIAL.md) · [Android CI 成功](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52583254538) · [控制面成功](https://github.com/pan277942135/Yujian_App_Aistudio/actions/runs/52583254596)。图 01 分支恢复但净位移不足。继续同包采集。

[T1 R02 结论](T1/R02/REPORT.md) · 实测 0356e36，剩余 1 轮冻结。同门禁含历史累计已达三次，需要联合诊断。T2、T3、T4 仅继续独立范围。

[T1 R02 封轮](https://github.com/pan277942135/Yujian_QA_Evidence/blob/e12975bed98c195bf372b501abed71e7b4e450b5/NIGHT_1229/N1229-43d28a9/T1/R02/REPORT.md) · [T2 R01 初筛](T2/R01/QUICK.md)。本机复用 0356e36，T2 已进入 1/3，余 2 轮。

[T2 首轮初筛归档](https://github.com/pan277942135/Yujian_QA_Evidence/blob/448f291a32cdcb951e3ed79796c0db730a2429e1/NIGHT_1229/N1229-43d28a9/T2/R01/QUICK.md) · [性能阶段](T2/R01/PERFORMANCE.md)。负责人调整为全任务首轮优先，保留 T1 两轮和独立停测，T2、T3 不开第二轮。集中修复由 T4 首轮处理，随后交统一审视。

[T2 R01 结果](T2/R01/REPORT.md) · [翻卡性能回执](https://github.com/pan277942135/Yujian_QA_Evidence/blob/a13ace1a6285910e2bf020dc9e3d1e651ae09115/NIGHT_1229/N1229-43d28a9/T2/R01/PERFORMANCE.md)。本地 0356e36，119 次采集。已用 1/3，余 2。T3 接续。

[T2 第一轮封存](https://github.com/pan277942135/Yujian_QA_Evidence/blob/edf6c95a0bbacde6da7708a98a53599cfa495aac/NIGHT_1229/N1229-43d28a9/T2/R01/REPORT.md) · [T3 主机与 630 组算法](T3/R01/API36.md)。本地 0356e36，T3 已用 1/3。

[T3 主机阶段回执](https://github.com/pan277942135/Yujian_QA_Evidence/blob/6af267e51ce5862277afbd50c435ca414b360159/NIGHT_1229/N1229-43d28a9/T3/R01/API36.md) · [T3 首轮](T3/R01/REPORT.md)。本地 0356e36，30 个受控组合完成。T3 首轮结束，剩余 2 轮冻结，独立 T4 集中修复。

[T3 首轮封存](https://github.com/pan277942135/Yujian_QA_Evidence/blob/a811c55f94d3eb2cb372cc51ed68a501eeafc079/NIGHT_1229/N1229-43d28a9/T3/R01/REPORT.md) · [T4 集中修复和软件门禁](T4/R01/BUILD.md)。9ebb441，状态 cae9c1d，设备验收中。

[T4 软件门禁](https://github.com/pan277942135/Yujian_QA_Evidence/blob/c26a2c8317f95e8ae3cac99de230cc6d96a3016d/NIGHT_1229/N1229-43d28a9/T4/R01/BUILD.md) · [T4 逐项判定](https://github.com/pan277942135/Yujian_QA_Evidence/blob/ff8ffcdab7cb0156693d8df8784f877369e1e7d6/NIGHT_1229/N1229-43d28a9/T4/R01/cases.csv) · [首轮诊断](T4/R01/REPORT.md)。9ebb441，状态 cae9c1d，两项 CI 通过。1/5，余 4。

[T4 首轮封存](https://github.com/pan277942135/Yujian_QA_Evidence/blob/f609edea1ccaac09d21bbe416b6803cb9ee6fb04/NIGHT_1229/N1229-43d28a9/T4/R01/REPORT.md) · [统一交接](FINAL.md) · [问题台账](ISSUES.csv)。主干 cae9c1d，实测 9ebb441，余 1/2/2/4，暂停待审。

[首轮统一交接快照](https://github.com/pan277942135/Yujian_QA_Evidence/blob/868633f5dce350683fd8f668fd7185eff8dd474c/NIGHT_1229/N1229-43d28a9/FINAL.md)。负责人追加 T4 两轮。第 2 轮 [软件门禁](T4/R02/BUILD.md)，主干 ae17065。

[T4 R02 验收](T4/R02/REPORT.md) · [软件回执](https://github.com/pan277942135/Yujian_QA_Evidence/blob/c847c9bcdd6436e8ff81b0424fbb0440beee8b96/NIGHT_1229/N1229-43d28a9/T4/R02/BUILD.md)。两项 CI 成功，账号两项关闭，翻卡性能封存。

[T4 R02 封存](https://github.com/pan277942135/Yujian_QA_Evidence/blob/db0765d754fcef6bcd59e9b7a58dd1c09734e707/NIGHT_1229/N1229-43d28a9/T4/R02/REPORT.md) · [T4 R03 软件门禁](T4/R03/BUILD.md)。主干 7e09291，实测源码 3b187e2。

[T4 R03 验收](T4/R03/REPORT.md) · [软件回执](https://github.com/pan277942135/Yujian_QA_Evidence/blob/38aedee592eaeddb8f38fbc95cafb7bc902c406f/NIGHT_1229/N1229-43d28a9/T4/R03/BUILD.md)。两项 CI 成功，检查器 JOINT_DIAGNOSIS，保留 2 轮。

[追加两轮最终验收快照](https://github.com/pan277942135/Yujian_QA_Evidence/blob/1d65357b2fd03fc63d0b00b710be425bccc24edf/NIGHT_1229/N1229-43d28a9/T4/R03/REPORT.md) · [当前统一交接](FINAL.md) · [问题清单](ISSUES.csv)。实测 3b187e2，主干 7e09291。
