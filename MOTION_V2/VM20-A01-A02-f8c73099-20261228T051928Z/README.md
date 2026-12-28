# REG-06 复核与重采

本目录的表格使用 UTF-8。轻量仓库包含报告、匿名表格和热 2 图组。请从同批 Release 获取完整公开 ZIP 后解压到新目录。需要 Python 3、Pillow、ffmpeg 与 ffprobe。

在解压根目录复核文件、视频解码及逐帧时间戳。

```sh
python3 tools/verify.py .
```

从画面回看时先打开 video/warm2.mp4 和 keys/warm2.png，按 frames.csv 的 frame0 从零定位。原速 VFR，首尾静止段可能无新包。图组只裁取内容区。markers.csv 的 before 和 after 指相邻真实帧，不表示指定时刻有帧。tokens.csv 的 app 和 display 是帧编号。long_tasks.csv 单位为纳秒和毫秒。空白表示没有该数据或未能可靠匹配。区域 MAE 是相对首尾的灰度差，头像响应为端点模板投影，不能按透明度解释。anchors.csv 的编号对应 png 下 points 图，signed_delta 为实际减目标，正 y 向下，末边使用半开区间。

## 同条件独立采集

Linux、KVM、JDK 17、Android SDK、平台 35、构建工具 35.0.0、API 36 google_apis x86_64 镜像、adb、avdmanager、emulator、vmstat、zip、DejaVu Sans、numpy、Pillow、OpenCV、ffmpeg 和 trace_processor v60。设好 ANDROID_HOME 和 PATH。使用已获授权的本地冻结输入，文件名可替换为实际位置。程序按 profile.json 中的摘要拒绝不同 APK 或设计包。任务文件需含原版探针，摘要由脚本强制复核。

```sh
APK=qa.apk KIT=kit.zip TASK=task.txt TP=./tp bash tools/rerun.sh
```

从解压目录运行，创建独立私有子目录，使用新 AVD 与空闲端口。先做工具自检和校准，然后冷测、热测、两种对照和静态补测。执行前确认无并发同专项及资源争用。无任何上传步骤。工具不含 APK、指令附件、设计稿、追踪处理器或身份资料。分析要求本版录屏含 Winscope 时钟及指定帧表，条件不符应人工复核。旧负对照另用授权历史文件与提取后的 motion_probe.py 执行 pts direct-start.pts --window 13.821622 14.157200。

重采生成 raw 私有数据、private 私有比较图和 out 待复查结果，AUTO.md 为新试次自动摘要。本批人工报告不可套用到重采。视觉探针针对本批两种固定窗口，圆心与半径是本批人工复核标注，换版须重测。仅 tools/verify.py 可直接在脱敏包执行完整性复核。公开视频不含原始设备时钟轨。tools 中各采集和分析步骤已在本批运行，整理后的一键封装做了语法与离线验证，未再次启动整轮 AVD。

原始静止图、失败记录、完整追踪与窗口信息、含冻结稿的比较图均仅限私有审查。外部 SHA256SUMS 对应发布附件，ZIP 内清单对应解压文件，Git 目录另有轻量清单。发布回执单独追加到 TRANSFER.json。
