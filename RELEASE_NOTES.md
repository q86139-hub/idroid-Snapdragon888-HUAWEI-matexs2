# UltraDroid for HUAWEI Mate Xs 2 / HarmonyOS 4.2

版本：`v0.13.0-matexs2.6`（versionCode 2000）
基线：iDroid v0.13.0，commit `4303b0f16d2c339d9c2df44ad9711fa0fa5d4673`
应用：UltraDroid（独立品牌，非官方；包名 `io.github.q86139hub.ultradroid`）

## 适用设备

- HUAWEI Mate Xs 2（PAL-AL00），骁龙 888 4G / SM8350，Adreno 660，HarmonyOS 4.2（Android 12 / API 31）。
- 实测内核：`5.4.86-qgki-g074206456458-dirty`；`AT_HWCAP=0x119fff`，`HWCAP_PACA` 未设置；`PR_PAC_SET_ENABLED_KEYS` 返回 EINVAL。
- 其它骁龙 888（SM8325/SM8350/SM8350-AC/lahaina）设备加入了 Turnip 优先规则，但未逐一验证。

## 修复/改动

1. 修复 `resources.arsc` 被重新压缩导致 APK 无效、文件管理器没有安装选项的问题（Android 11+ 要求 STORED + 4 字节对齐）。
2. `targetSdk=31`、`minSdk=26`；探测 APK 使用 Android 12 / API 31 SDK 工具链；标准 Android Debug 签名，v1+v2+v3；无需华为开发者证书。
3. 骁龙 888 / Adreno 660 在 Auto 模式优先加载 APK 自带的 Mesa Turnip，保留系统驱动和 adapter 回退。
4. 新增基于 `/proc/self/auxv` 的 `HWCAP_PACA` 检测和 `Kernel PAuth` 诊断；面向无 PAuth 的 5.4 内核走 ikernel 软件 PAC 路径。
5. 独立品牌：应用名 UltraDroid、包名 `io.github.q86139hub.ultradroid`、原创图标与启动动画；保留上游 GPL-3.0 许可与出处说明。

## 文件

- `UltraDroid-MateXs2-v2000.apk` — 主 APK
- `UltraDroid-MateXs2-probe-v6.apk` — 内核/GPU 探测 APK
- `UltraDroid-MateXs2-source.zip` — 完整源码
- `SHA256SUMS.txt` — 校验和

## 已知限制

- 主程序首次启动/固件准备/完整开机过程尚未由维护者展示完整成功日志；失败请附应用内日志。
- Adreno 660 GPU 渲染可能偏慢（iDroid #1608）；不保证高帧率。
- 若其它内核启用了 PAuth 却没有密钥控制 prctl，iDroid 不支持。
- 不包含 Apple 固件；iOS 固件由 iDroid 从 Apple 服务器下载，使用须遵守 Apple 许可。

## 出处与许可

基于 [tiann/iDroid](https://github.com/tiann/iDroid)，GPL-3.0-or-later。iDroid 名称与原图标归上游项目所有；本分支不使用原图标作为标识。非官方分支，与上游、Apple、Google、华为无关联。
