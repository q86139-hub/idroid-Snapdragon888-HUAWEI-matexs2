# UltraDroid for HUAWEI Mate Xs 2 / HarmonyOS 4.2

版本：`v0.13.0-matexs2.6`（versionCode 2000；**2026-12-30 替换重建版**）  
基线：iDroid v0.13.0，commit `4303b0f16d2c339d9c2df44ad9711fa0fa5d4673`  
应用：UltraDroid（独立品牌，非官方；包名 `io.github.q86139hub.ultradroid`）

> 本 Release 中的 `UltraDroid-MateXs2-v2000.apk` 已替换为集成 GPU 配置和新版 Turnip 驱动的重建版本，文件名和版本号保持不变。请重新下载；`SHA256SUMS.txt` 与源码包也已同步更新。

## 本次集成（2026-12-30）

- **驱动**：把 APK 内的 `libvulkan_freedreno.so` 从官方 v0.13.0 版本替换为 Mesa main `f5d813219c2d00367b1a594bc0f5b6e85fdef4e6` 加 iDroid 两项 Mesa 补丁编译的 Turnip：SHA-256 `def38653e25924505b4223c60952c31c96d8abb1d26779b9ef40e16515105aa0`。其余官方原生库和 Metal bundle 不变。
- **默认配置**：在骁龙 888 / Adreno 660（SM8325、SM8350 系列及 `lahaina` 主板）上，首次运行默认使用 **Turnip + 系统内存回退模式（Sysmem Fallback）+ 60 Hz + 360 pt + 2× 渲染 + 灵动岛关闭**；Sysmem 模式同时传入 `TU_DEBUG=sysmem,noubwc` 和 `MESA_VK_ENABLE_SUBMIT_THREAD=1`。
- **已保存设置不被覆盖**：只有对应的偏好为空时才使用新默认值；其他 SoC 继续沿用 iDroid v0.13.0 的原有默认值。
- **实测依据**：这些配置与驱动已在本机的 `dev.idroid.panel` 测试包上验证——Home Screen 图标无黑条/黑块，连续 6 个来回滑动基准为 **59.3 fps**（逐秒区间 57.4–60.4 fps，中位数 59.4）。本次集成到公开 UltraDroid APK 完成了编译、打包、签名校验和 `GpuPreferenceTest` 单元测试，**没有在真机上重新验证公开 APK**。

## 修复与适配

1. 修复 `resources.arsc` 被重新压缩导致 APK 无效、文件管理器没有安装选项的问题（Android 11+ 要求 STORED + 4 字节对齐）。
2. `targetSdk=31`、`minSdk=26`；探测 APK 使用 Android 12 / API 31 SDK 工具链；标准 Android Debug 签名（v2 + v3；minSdk 26 不需要 v1）；无需华为开发者证书。
3. 骁龙 888 / Adreno 660 在 Auto 模式优先加载 APK 自带的 Mesa Turnip，保留系统驱动和 adapter 回退。
4. 本次为 Adreno 660 加入上述 GPU 默认配置和最新 Turnip 驱动。
5. 新增基于 `/proc/self/auxv` 的 `HWCAP_PACA` 检测和 `Kernel PAuth` 诊断；面向无 PAuth 的 5.4 内核走 ikernel 软件 PAC 路径。
6. 独立品牌：应用名 UltraDroid、包名 `io.github.q86139hub.ultradroid`、原创图标与启动动画；保留上游 GPL-3.0 许可与出处说明。

## 文件

- `UltraDroid-MateXs2-v2000.apk` — 主 APK（替换重建版，含最新 Turnip 与默认 GPU 配置）
- `UltraDroid-MateXs2-probe-v6.apk` — 内核/GPU 探测 APK
- `UltraDroid-MateXs2-source.zip` — 完整源码（已包含本次默认值改动）
- `SHA256SUMS.txt` — 校验和
- `unlock-phantom-processes.bat` — 解除子进程限制的辅助脚本

GPU 配置存档和旧安装用的应用/恢复脚本继续放在仓库的 `GPU-CONFIG.md` 与 `UltraDroid-MateXs2-GPU-config.zip`；集成的 APK 已不需要额外应用这些设置。

## 已知限制

- 公开 UltraDroid APK 的完整首次冷启动、固件准备过程没有在本次集成后重新上机验证；如失败请附应用内日志。
- 当前 GPU 配置在测试包的 Home Screen 连续滑动作业中达到 59.3 fps，但不保证所有 App、动画或热降频状态下稳定 60 fps。
- 若其它内核启用了 PAuth 却没有密钥控制 prctl，iDroid 不支持。
- 不包含 Apple 固件；iOS 固件由 iDroid 从 Apple 服务器下载，使用须遵守 Apple 许可。

## 出处与许可

基于 [tiann/iDroid](https://github.com/tiann/iDroid)，GPL-3.0-or-later。Turnip 来自 Mesa（MIT 等）；iDroid 名称与原图标归上游项目所有；本分支不使用原图标作为标识。非官方分支，与上游、Apple、Google、华为无关联。
