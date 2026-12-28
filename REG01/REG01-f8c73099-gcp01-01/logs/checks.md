# REG-00 核查摘要 | 2026-12-28 03:11–03:14 UTC

- 普通用户，私有目录 umask 077。远端只有初始提交 d518ab6，无 REG01 索引、标签或发布记录，未发现本地同批断点。
- 验收包来源 dabdd810a963a2f114c14e0a02ffa81645e5e70b，R1.1 ZIP SHA-256 为 e903f89540d409d1f25561e3abca7f07bc6cabd3058db873d44841e1ec530b31。路径与链接检查无异常，50 项摘要一致。
- Android 独立副本 origin 核对相符，qa/visual-r1-20261228 为 f8c730999f13b91f63f1145df0d9e30e14843ae2，父提交 b00587b7a9498210817db56b901daa16ca43a47b。检查前后工作树干净。main 为 8456b9f78258fabe228071e7a4e880903a415f6b，前移 1 提交，18 文件含快门、编辑、账号隐私及位置。未替换冻结版。
- 控制面六层登记与状态文件已核，阶段 MAIN_VISUAL_QA_R1_EVIDENCE。validate_control_plane_admission.py 退出 1，AUTHORIZED_TASK_BRANCH_REJECTED，TASK_ID_REQUIRED_FOR_NON_MAIN_BRANCH。登记例外不含此快照。没有修改控制面或执行构建。
- CI 52199443396 成功，head 与冻结版一致。runtime 18013235385 未过期，归档 SHA-256 为 187f749ea9e356963b53cd4d7f8a7ddb98dbeceb4480724894e2859f25dc7cbe。未使用另一候选或测试 APK。
- app-debug.apk 普通 Debug，281687204 字节，SHA-256 为 c4c778cb0bbec6bab186ca6f06411016c420e4605c2f7a76087fc6978545e40a。com.yujian.ai.uiv2，versionCode 6，debuggable。aapt / apksigner 验签有效，证书 SHA-256 为 3ca05eaeb5179d6d7408de423333653aae961bf7f52b43d26041e566b7e56e93。arm64-v8a、armeabi-v7a、x86、x86_64。DEX BuildConfig.EMPTY_LOGIN=true，HomeScreen.kt 102 使用此值。
- GCP，JDK 21.0.13，SDK 35/36，Build Tools 35.0.0，ADB 37.0.3，KVM 可读写。已有 6 个 AVD 均有用户数据镜像，没有独立空白与无恢复证明。未启动设备，未枚举个人连接，未安装，故安装回读、会话、鱼获、身份、迁移、API、分辨率、密度、字体、动画倍率、系统栏、录制与键盘遮挡能力均未知。无隔离网关及本地计数证明，未探测服务。
- preflight.py 退出 0，追加只读仓库及 APK 核查一致。Node 24.19.0，check_demo.cjs 与 check_reg.cjs 均退出 0。SIMULATED 仅说明 12 个参考状态及组合、协议返回、回执、身份和部分成功模拟断言符合脚本。未测 Android 行为。
