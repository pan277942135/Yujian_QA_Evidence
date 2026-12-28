# 2026-12-28 UTC · REG-00 成品溯源

03:30–03:32 以 GitHub API 读取 pan277942135/Yujian_App_Aistudio。冻结 f8c730999f13b91f63f1145df0d9e30e14843ae2，父提交 b00587b7a9498210817db56b901daa16ca43a47b。查询时 main 为 8456b9f78258fabe228071e7a4e880903a415f6b，前移一提交，涉及 18 文件。本批只取冻结成品。

- control-plane-admission 52199443372 与 Android CI 52199443396 均为上述仓库、main、冻结 SHA、success。job 161417592999 第 7 步 Run Main-owned control-plane admission 成功。01 的 AUTHORIZED_TASK_BRANCH_REJECTED 和 TASK_ID_REQUIRED_FOR_NON_MAIN_BRANCH 是分支历史检查。本次外部测试不开展开发工作，历史成功不赋予分支权限。
- 缓存 runtime 18013235385 未过期，归属该 CI，归档实算与 API 均为 187f749ea9e356963b53cd4d7f8a7ddb98dbeceb4480724894e2859f25dc7cbe。18012552459 同 run 未过期，归档 e625a417f74ced9a6a99f7b90131adb28bbf2e78f520a38e05e4989820b3ac17，未用。
- 归档内 app-debug.apk 与缓存普通 Debug 一致，281687204 字节，SHA-256 c4c778cb0bbec6bab186ca6f06411016c420e4605c2f7a76087fc6978545e40a。aapt 36 核 com.yujian.ai.uiv2、versionCode 6、debuggable、x86_64、桌面 com.yujian.ai.MainActivity。apksigner 验签成功，证书 3ca05eaeb5179d6d7408de423333653aae961bf7f52b43d26041e566b7e56e93。
- R1.1 缓存原件对应 dabdd810a963a2f114c14e0a02ffa81645e5e70b，e903f89540d409d1f25561e3abca7f07bc6cabd3058db873d44841e1ec530b31。路径和链接检查后 50 项摘要通过。preflight 含 APK 核验通过。check_demo 和 check_reg 只记 SIMULATED。旧空首页画面未作本批依据。
