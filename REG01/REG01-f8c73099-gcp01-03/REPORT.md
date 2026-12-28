# 渔见 AI · 首次注册验收 R1.4

**不放行。DIRECT 从桌面实启并唯一建号。自动登录取得凭据，但本人资料返回 404，未保存会话，退回登录页。**

REG01-f8c73099-gcp01-03　｜　2026-12-28 UTC　｜　GCP · Android 16 模拟器　｜　冻结版 f8c73099

两项优先修复。两份正式正文尚在复核，仍可建号。独立故障用例中，客户端保存了与登录主体不一致的资料 ID。未证明线上发生串号。

仅映射资料路径的 COMPAT 到达设置页，会员重进、资料及新机手动登录成功。可见成功回执 0 次。原路径仍失败。

主表 24 行。DIRECT 与旁路实际触达 20 项，3 通过、9 失败、6 部分、2 观察、4 未到达。加入 COMPAT 后 24 项均有实测，仍有子项缺证。华为真机 HUAWEI_VISUAL_PENDING。

先由法务及产品提供正式版本，客户端阻止无效协议和身份不一致的会话。两端对齐本人路径，再用全新库按原契约复测。

[运行环境及构建差异](environment.md) · [24 项主表](REG01.csv) · [子用例](subchecks.csv) · [问题清单](issues.csv) · [服务事件](auth_events.csv) · [动作与会话](events.csv) · [视频下载](ASSETS.md) · [回收](cleanup.json)

## 一次提交发生了什么

|节点|DIRECT 原契约|COMPAT 诊断|
|---|---|---|
|正式协议|两份均未发布仍可提交|相同风险|
|注册|03:50:44 单次 201，仅新增一人|03:54:15 单次 201，独立库|
|自动登录|200，有凭据，整段未完成|200，读回本人|
|本人资料|GET /api/v1/users/me 返回 404|仅将该 GET 映射至 /api/v1/me，返回 200|
|会话|未保存|凭据存在，资料与库相符|
|会员首页|未到达|零鱼获，入口显示个人中心语义|
|可见成功回执|0，未满足落地条件|0，落地后未见预期提示|
|重进|无会员会话|03:55:40 复核设置与会话一致，无重建|

## 冷启至协议返回

|启动片 3.39 秒 · 系统启动屏|03:50:15 · 晨湖游客首页|
|---|---|
|![direct-splash](screenshots/direct-splash.png)|![direct-home](screenshots/direct-home.png)|
|启动片第 126 帧 · 登录|03:50:23 · 注册|
|---|---|
|![direct-login](screenshots/direct-login.png)|![direct-register](screenshots/direct-register.png)|
|03:50:27 · 用户协议|03:50:31 · 隐私政策|
|---|---|
|![direct-terms](screenshots/direct-terms.png)|![direct-privacy](screenshots/direct-privacy.png)|
|03:50:32 · 阅读返回未勾选|03:50:40 · 主动勾选|
|---|---|
|![direct-privacyback](screenshots/direct-privacyback.png)|![direct-checked](screenshots/direct-checked.png)|

两次返回的三个字段长度均为 11、14、9。无二次输入即完成注册和登录凭据验证。未勾选负向场景有就地提示，计数只到服务边界。登录入口文字与创建页副标题的偏差分别记录，没有误判成走错页。

## 失败现场与诊断对照

|03:50:48 · 已建号但回登录|03:54:31 · 仅诊断轨道到达会员首页|
|---|---|
|![direct-submitresult](screenshots/direct-submitresult.png)|![compat-settled](screenshots/compat-settled.png)|
|03:54:44 · 设置页|03:55:40 · 保留数据重进|
|---|---|
|![compat-profile](screenshots/compat-profile.png)|![compat-reprofile](screenshots/compat-reprofile.png)|

设置页昵称与账号均匹配。三项计数都是 0，仍提示尚未核对云端记录。主库及诊断库实际均无鱼获。03:55:46 另从全新设备手动登录诊断账号，初始本地会话为空，03:56:10 再查设置资料一致。

## 旁路与用户影响

|03:52:25 · 超时未建号|03:52:58 · 已提交但响应丢失|
|---|---|
|![fixture-timedout](screenshots/fixture-timedout.png)|![fixture-lost](screenshots/fixture-lost.png)|

两个场景都提示检查网络后重试。后者数据库已增加一人，未重发。建议先提供核实与继续登录路径。错归属场景见 [布尔断言说明](logs/observations.md) 及事件表，截图单独不能证明主体。全部旁路使用独立本地环境，未请求生产。

## 逐项裁定

|编号|检查|结论|设备所见及限制|
|---|---|---|---|
|REG-00|版本与隔离|PASS|六台独立新机，原生回环包安装回读一致。DIRECT 空库、无会话、无恢复、零鱼获。|
|REG-01|首次启动|PASS|桌面单击冷启，晨湖游客空首页，无旧身份或提前弹窗。|
|REG-02|启动体验|OBSERVED|图标后白底启动标记、浅色湖面再到首页。约 3.90 秒首次检出拍照语义，非精确可点击边界。|
|REG-03|唯一入口|PARTIAL|仅一个登录或注册热区，快门和相册可见。未做真实语音播报。|
|REG-04|头像展开|PARTIAL|点一次到 A01。采样缺口不能排除短暂丢帧、双影或闪白。|
|REG-05|登录空态|FAIL|欢迎回来与副标题正确，账号密码空，忘记密码存在。去注册入口实际为创建账号。|
|REG-06|切换注册|PARTIAL|一次点击到 A02，昵称及两链接均可见。录屏无法分辨 330 ms 连续交接。|
|REG-07|注册排版|FAIL|副标题为注册后，留住你的钓鱼轨迹。三行及主操作完整。|
|REG-08|表单与协议|PARTIAL|两次返回字段长度不变、仍未勾选。独立未勾场景提示可见，注册到达零，客户端内部调用未知。|
|REG-09|正式协议|FAIL|两份正文显示待复核，无生效版本。测试同意后实际创建。|
|REG-10|有效注册|PASS|单击一次，服务收到一次注册并返回 201，用户 0→1，鱼获 0。|
|REG-11|自动登录|FAIL|登录 200 且有凭据，自动读取本人 404，退回 A01，无保存会话。|
|REG-12|返回空首页|NOT_REACHED|DIRECT 资料失败，未到会员首页。|
|REG-13|成功回执|NOT_REACHED|DIRECT 未落地，未见成功回执，不能据此判回执功能。|
|REG-14|会员身份|NOT_REACHED|DIRECT 无会员会话，未进 A03。|
|REG-15|重进|NOT_REACHED|DIRECT 无有效会话，不能验证会员重进。|
|REG-16|切换保留|FAIL|A01 填写显密再切 A02，两字段清空。切回仅账号恢复，显密复位。|
|REG-17|边界与焦点|FAIL|21 组边界。无效值提示可见，提交未聚焦首错。合法边界仅核到达拒写层。|
|REG-18|并发与取消|PARTIAL|延迟下 Done 与追加双击只见一次注册。另一次返回取消后服务完成创建，迟到结果未接管。|
|REG-19|部分成功|FAIL|资料 404 和登录 401 均提示已建号并退回，口令清空但新账号也丢失。|
|REG-20|网络与重复账号|FAIL|重复、拒绝、离线、超时和已提交后响应丢失均实测。已建号仍提示检查网络后重试。|
|REG-21|异常会话|FAIL|资料 ID 被替换后仍保存错误主体并进入首页，当即停测该身份。|
|REG-22|可访问性|PARTIAL|窄屏、大字、减动、键盘、语义和返回已测。未开启读屏，减动下会员回执未核。|
|REG-23|可发现性|OBSERVED|自动化按语义单击入口。部分成功提示未保留账号，可能增加重复操作。没有真人犹豫数据。|

## 几何与动效

[41 点与偏差](comparison/Anchors.csv) · [时序判读](comparison/motion.md) · [关键帧](keyframes/timeline.csv) · [字段边界](logs/boundary.csv) · [可访问性摘要](logs/nodes.csv)

![同态对照](comparison/stable.jpg)

![同态对照](comparison/login.jpg)

![同态对照](comparison/loginfill.jpg)

![同态对照](comparison/register.jpg)

![同态对照](comparison/filled.jpg)

## C 级体验与复测边界

机器按语义找到头像，没有用户访谈数据。最明显的中断发生在部分成功后，用户需要自行重填新账号。建议复测首点、错误后的选择、草稿保留和重复尝试。窄屏下链接可分行，未启用有声读屏。首次启动建议、首页组合及回执避让位置待评审。缺帧不判动效通过。
