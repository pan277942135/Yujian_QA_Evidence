# 运行环境与差异

2026-12-28 UTC · GCP · 普通用户 · REG01-f8c73099-gcp01-03

## 来源证明

- R1.1 固定提交 dabdd810a963a2f114c14e0a02ffa81645e5e70b，ZIP SHA-256 为 e903f89540d409d1f25561e3abca7f07bc6cabd3058db873d44841e1ec530b31。路径与链接安全，包内 50 项复验一致。preflight 只核原包。两项 Node 校验为 SIMULATED，12 个参考状态及分支断言不计设备结果。
- Android 冻结 main 为 f8c730999f13b91f63f1145df0d9e30e14843ae2，产品父提交 b00587b7a9498210817db56b901daa16ca43a47b。完整独立克隆验证祖先关系，远端 main 为 8456b9f78258fabe228071e7a4e880903a415f6b，领先 1 提交，差异 18 文件（含快门、编辑、账号隐私及位置）。保留真实跟踪关系，六层及状态文件与冻结快照一致。本地历史 main 准入 PASS。远端 main 准入 52199443372，任务 161417592999 步骤 7 成功，Android CI 52199443396 成功，均为冻结 SHA。
- ORIGINAL 普通 Debug，runtime 18013235385 未过期。归档 187f749ea9e356963b53cd4d7f8a7ddb98dbeceb4480724894e2859f25dc7cbe。APK 281687204 字节，c4c778cb0bbec6bab186ca6f06411016c420e4605c2f7a76087fc6978545e40a。签名证书 3ca05eaeb5179d6d7408de423333653aae961bf7f52b43d26041e566b7e56e93。沿用 02 批同包前段，复核原清单，不用于注册。
- DIRECT 及本批其余设备使用 03:45 UTC 完成的同源码普通 Debug，SHA-256 为 8b19193fcb0969ce2507cc56dabd9fdc44a50aca2bcc6a21d03f1cb897a37341。本地 Debug 证书 6746e37d8b37488a6339a7db0fbcab7d6d0de432833f7f1086ab8c2499116f4b。JDK 21、SDK 35、构建工具 35.0.0、Gradle 9.3.1。使用本地缓存，三类服务地址统一为 IPv4 回环，反馈密钥空。核验两个模块 BuildConfig、DEX 中回环配置和清单原有明文许可，未改安全设置。未断言两包逐字节等价。
- 两包签名验证有效，应用 ID com.yujian.ai.uiv2，版本码 6，可调试，入口 com.yujian.ai.MainActivity，EMPTY_LOGIN 开启，支持 x86、x86_64、arm64-v8a、armeabi-v7a。
- 服务源码 84f875ab77c097409e5c4b33fc1dba382d775600。完整入口还涉及模型初始化、云资源及控制台。独立 FastAPI 加载原 auth、me 与 catches 路由、SQLAlchemy 模型及会话。未加载控制台 Cookie 中间件、云端依赖及其他业务入口。设备结论限定该环境，不推断线上网关行为。
- 非特权网络命名空间不可用。服务从空环境启动，导入应用前用 seccomp 禁止 connect、UDP、原始套接字及定向 sendto，回环连接自检被拒，服务只接受本机传入连接。新建库检查真实路径、SQLite 类型、用户与鱼获初始量。单独预检库真实注册 201、登录 200、本人 200，主体一致，鱼获查询 200 且为空。
- 每台设备独立创建，API 36 Google APIs x86_64，KVM 加速。只经定向 reverse 到本批回环服务，核只读批次标记。飞行模式并关闭数据与 Wi-Fi，核默认网络、代理、IPv4/IPv6 路由和端口。宿主业务子进程限制与设备断网分别验证。

## 实际环境

Gradle projects、assembleDebug、test、lintDebug、assembleDebugAndroidTest 均成功。251 份测试 XML 合计 1340 项，无跳过、错误或失败。App lint 为 0 错误、97 警告。测试 APK 未安装。结束时两端跟踪文件无改动。Android 平台工具 37.0.3，简体中文，竖屏 720 × 1600，280 dpi，字号及动画 1 倍，Gboard。独立旁路另测 570 × 1266、字号 1.3、动画 0。各机安装前包不存在，账户数 0，备份与自动还原关闭，桌面已就绪，短录可解码。首次安装后拉回 base.apk 核签名摘要，停止与未启动标记为真。

意外情况包括本机网络命名空间不可用、设备监听表权限受限、首次只读就绪检查管道提前关闭。使用进程级出站限制和离线设备，修正等待后核对专属响应。每台独立设备首次安装一次。无现有 AVD 复用，无云主机或共享网络变更。
