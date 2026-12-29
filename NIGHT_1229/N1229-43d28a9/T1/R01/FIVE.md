# T1 R01 五鱼初测

前游路由 0/4，原地路由 1/1。已用本夜 T1 第 1/3 轮，历史 R1 另计，未封轮。五条均在拍照页相册经真实模型生成蒙版，分别完成一次结果交接。实际可见运动、外物和角点误差待逐帧核对。

源码 eba716195e96347739fd1f949a5c3e60289e2bcb，Main 4d2b7550f0144bd5d33639f61e34d0e68c9b19e9。API36 x86_64、720×1600、280 dpi、4 核、4096 MiB、1×。本地 APK e4ac270305a28213c6df37e58e3de8ce25300741eadb4be6eb9cf6e0daa756da，主包和两测试包安装后逐包回读一致。

|样本|预期|实际路由|首个方向判断|交接|分割|原速视频 SHA256|
|---|---|---|---|---|---|---|
|A01|SWIM|IN_PLACE|BODY_DISCONTINUOUS|1|READY|70de5c3c4c69fb3238cd84cd7ab085a1f5d0e105033afd0bca37830cb9215cb2|
|A02|SWIM|IN_PLACE|BODY_NARROW_OR_BROKEN|1|READY|d579597dd0321823b7ef0e4e548cb9e6a6bacce39f3def11ff87e73bd5452fd8|
|A04|SWIM|IN_PLACE|BODY_NARROW_OR_BROKEN|1|READY|0b538637edd2f6c2cc755b73ea179e383da37c8678cea048b410fc37c454cf38|
|A05|SWIM|IN_PLACE|BODY_NARROW_OR_BROKEN|1|READY|dc33186ac93a506e96efd58f371ca09efd951cef0a380e96ef74a14ecb98da88|
|A12|IN_PLACE|IN_PLACE|TAIL_AMBIGUOUS|1|READY|5041fa76e881e29875eaef6622ad67309abf0ce37c9b374af3ec686365fb58c5|

原五鱼全部回退原照。本轮已进入独立层。前四样本仍未达到前游，保留 ROUTE 首败。方向估计在核对真实虹膜前因宽度或断续判断提前返回。下一候选将在隔离原鱼上独立复核方向、躯干连续性及后段，保留证据不一致时的原地动作。未经复验不关闭问题。
