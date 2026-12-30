# Mate Xs 2 GPU 可用配置：Sysmem + 新版 Mesa Turnip

**记录日期：2026-12-29。2026-12-30 已集成进公开 Release 的 `UltraDroid-MateXs2-v2000.apk`（替换重建，版本号仍为 2000 / `0.13.0-matexs2.6`）。** 适用于 **HUAWEI Mate Xs 2（PAL-AL00，SM8350，Adreno 660，HarmonyOS 4.2 / Android 12）** 上基于 iDroid v0.13.0 的 UltraDroid / 测试包。

这是当前真机上已验证“无黑条”的一套 GPU 配置存档。它**只包含 GPU 和显示设置、屏幕性能基准、以及测试过的 Turnip 驱动**；不包含 iOS 固件、iAuth/App Store、Apple 账号、应用数据、设备备份或签名密钥。

## 实测结果

- **画面**：`Sysmem` 模式下，Home Screen 图标、App 资源库和文件夹不再出现横向黑条/黑块。
- **帧率**：Home Screen 连续 6 个来回横向滑动，`gpu-host` 每秒投递给应用的帧数统计为 **59.3 fps**（776 帧 / 13.08 秒）。逐秒区间为 **57.4–60.4 fps**，中位数 **59.4 fps**。
- 这是持续滑动期间的结果，不是“所有场景锁死 60 fps”的保证：启动阶段、首次着色器编译、App 资源库/键盘等更重的画面仍可能掉帧。顶部悬浮的 HUD 在启动或截图瞬间也可能显示较低值，应以 `benchmark_gpu.py` 的区间统计为准。
- 其它模式在真机上的结果：`安全模式（禁用 UBWC）`、`UBWC On + Flag Hint`、`UBWC On` 都会出现图标黑条/黑块；另外在 Actions 中编译的三个 A660 对齐变体（`gran96`、`gran192`、`store192`）也仍然失败，均**未采用**。系统自带 Vulkan 只有 1.1.128，低于 iDroid 运行门槛，也不能替代 Turnip。

## 设置值

以下都是 **Android 侧 iDroid 设置 → 显示与图形** 里的选项（不是 iOS 的“设置”）。不同版本的文案可能略有差异；括号内是实际写入的键和值，搜索设置时可用界面文案。

| 界面选项 | 选择的值为 | 内部键 / 值 |
| --- | --- | --- |
| GPU 驱动 | **Turnip** | `gpu_driver_mode=TURNIP` |
| Turnip GPU 模式 | **系统内存回退模式**（英文 `Sysmem Fallback`） | `turnip_mode=SYSMEM`；启动参数 `TU_DEBUG=sysmem,noubwc` 和 `MESA_VK_ENABLE_SUBMIT_THREAD=1` |
| 刷新率 | **60 Hz** | `refresh_mode=HZ60` |
| 界面大小 | **360 pt** | `shared_prefs/phone-display.xml` 的 `points=360` |
| 渲染质量 | **2×** | 同一文件的 `scale=2`，`boot-scale=2` |
| 灵动岛 / Dynamic Island | **关闭** | `dynamic_island_mode=off` |

在旧版 APK/测试包里，**`files/gpu-host.args`** 还需要写入：

```text
--env
MESA_VK_ENABLE_SUBMIT_THREAD=1
```

集成后的 APK 已把 `MESA_VK_ENABLE_SUBMIT_THREAD=1` 作为 Sysmem 模式的一部分传入，不再需要这个文件。旧包可以用本包的 `apply_gpu_config.py` 写入，或手动通过 ADB 写入；测试和上面的帧率数字是在该项**开启**时得到的。

> 界面文案对照：简体中文为“GPU 驱动 / Turnip GPU 模式 / 系统内存回退模式 / 刷新率 / 界面大小 / 渲染质量 / 灵动岛”；英文为 “GPU driver / Turnip GPU mode / Sysmem Fallback / Refresh rate / Interface size / Rendering quality / Dynamic Island”。

## 包含的文件

这些文件打包在 `UltraDroid-MateXs2-GPU-config.zip` 中；解压后即为本 README 所在的目录。

| 路径 | 说明 |
| --- | --- |
| `profile.json` | 机器可读的配置：要写入的键、值、期望驱动哈希和基准信息 |
| `apply_gpu_config.py` | 通过 ADB 检查、备份、应用、恢复本配置；不会安装 APK 或替换驱动 |
| `benchmark_gpu.py` | 无 root 的 Home Screen 滑动基准，复现上面的帧率测量方法 |
| `gpu-host.args` | 上面那段启动参数的原样文件 |
| `driver/libvulkan_freedreno.so` | 测试过的 Turnip 驱动（Mesa main `f5d813219c2d00367b1a594bc0f5b6e85fdef4e6` + iDroid 的 Mesa 补丁；由 Actions run #4 / 预发布 `turnip-latest-4-1` 构建） |
| `driver/LICENSES.txt` | Mesa/Turnip 的版权与许可声明（MIT 等） |
| `driver/SHA256SUMS.txt` | 驱动的 SHA-256 |
| `LICENSE` | 项目代码的 GPL-3.0-or-later 许可证 |

驱动的 SHA-256：

```text
def38653e25924505b4223c60952c31c96d8abb1d26779b9ef40e16515105aa0  driver/libvulkan_freedreno.so
```

`libidroid_vulkan.so`（Vulkan shim）使用 iDroid v0.13.0 自带的文件即可，其 SHA-256 为 `099b5efece2bd9b2b5d91acbf2154739ba2e9217eb43771e6a83ce693ee1d6b2`，与本次构建产物一致，因此没有重复放进压缩包。

## 如何应用

### 集成 APK 的默认行为

2026-12-30 起，Release 中的 `UltraDroid-MateXs2-v2000.apk` 已包含本驱动和默认配置：骁龙 888 / Adreno 660 首次运行（或对应偏好为空）时默认使用 Turnip + Sysmem + 60 Hz + 2× + 360 pt + 灵动岛关闭。旧安装里已经保存的设置不会被覆盖。此时无需再运行下面的 ADB 步骤；它们用于旧版 APK、核对当前值或恢复备份。

### 旧安装 / 手动重新打包的前置条件

1. 手机已安装基于 iDroid v0.13.0 的包：当前真机测试用的是旧测试包 `dev.idroid.panel`；本仓库的公开 UltraDroid 包名是 `io.github.q86139hub.ultradroid`。
2. 已安装的 APK 内已经包含上面这个 SHA-256 的 **新版 Turnip**（`lib/arm64-v8a/libvulkan_freedreno.so`）。脚本会检查它；不一致时会拒绝应用，除非加 `--force`。
3. 电脑有 Python 3.10+、`adb`，手机已连接并允许 USB 调试。

> **旧 APK：** 如果手上的 APK 仍使用官方 v0.13.0 的旧 Turnip，就要把本包的 `driver/libvulkan_freedreno.so` 放进一个基于 v0.13.0 的 APK 中重新打包并签名；打包时必须保留 `resources.arsc` 为 **STORED 且 4 字节对齐**，否则 Android 11+ 会判为无效安装包。本配置包本身不包含 APK；集成好的 APK 请下载 Release 中的 `UltraDroid-MateXs2-v2000.apk`。

### 方式 A：ADB 脚本（推荐，能同时写入 `gpu-host.args`）

在解压后的本目录中运行（Windows 下把 `adb` 换成你的实际路径）：

```powershell
# 1. 先检查当前状态和驱动哈希；不会改任何东西
python apply_gpu_config.py --adb "C:\path\toadb.exe" --package dev.idroid.panel --check

# 2. 应用；脚本会先备份到 .\gpu-config-backups\ ，再强制停止并重启 iDroid
python apply_gpu_config.py --adb "C:\path\toadb.exe" --package dev.idroid.panel

# 如果用的是公开 UltraDroid APK：
python apply_gpu_config.py --adb "C:\path\toadb.exe" --package io.github.q86139hub.ultradroid
```

脚本写入后会回读校验，重启 iDroid 后等待 iOS 启动完成（约 1–2 分钟）。想恢复到应用前的设置：

```powershell
python apply_gpu_config.py --adb "C:\path\toadb.exe" --package dev.idroid.panel --restore ".\gpu-config-backups\gpu-config-backup-YYYYMMDD-HHMMSS"
```

脚本只通过 `run-as` 读写 iDroid 自己的偏好文件；不会替换驱动、不会安装软件，也不会修改 Android 或 iOS 的系统设置。

### 方式 B：只在界面里手动设置

在 iDroid 的 Android 设置中进入 **显示与图形**，按上表把驱动、Turnip 模式、刷新率、界面大小、渲染质量和灵动岛设好；然后**完全关闭并重新打开 iDroid**（只退出 iOS 桌面不够）。集成后的 APK 在选择 Sysmem 时自动带上 `MESA_VK_ENABLE_SUBMIT_THREAD=1`；旧版 APK 的界面不能设置该项，请用方式 A 写入 `gpu-host.args`。

## 复现帧率测量

手机在 iOS Home Screen、竖屏、已应用本配置时：

```powershell
python benchmark_gpu.py --adb "C:\path\toadb.exe" --package dev.idroid.panel --home
```

- 脚本会先从右边缘做一次 Home 手势，然后做 6 个来回（12 次）横向滑动，读取 `files/gpu-host.log` 中每秒“frames to the app”的记录。
- 第一个日志区间可能包含操作前的空闲时间，脚本会自动剔除。
- 测试机参考输出：`fps=59.3`、`interval_min=57.4`、`interval_median=59.4`、`interval_max=60.4`、`frames=776`、`seconds=13.08`。不同固件/温度/后台负载会有差异。
- 结果和日志片段保存在当前目录的 `gpu-benchmark/` 下。

## 为什么不是别的模式

- 在这台 Mate Xs 2 上，Turnip 使用 GMEM 分块路径时，桌面图标会被切出横向黑条/黑块；关闭 UBWC 或调整对齐都没有消除。`Sysmem`（`TU_DEBUG=sysmem,noubwc`）让渲染绕过该路径，画面恢复干净，但带宽开销更大。
- 这就是当前配置用帧率换正确性的原因。上面的滑动基准仍能接近 60 fps；但这不等于所有 App、所有动画都能锁定 60 fps。
- 本配置**不修改内核和固件**：内核仍是 `5.4.86-qgki-g074206456458-dirty`，HWCAP 未设置 PAuth，iDroid 继续使用软件 PAC 模拟。

## 来源与许可

- 驱动来自 Mesa main `f5d813219c2d00367b1a594bc0f5b6e85fdef4e6`，应用 iDroid 的两项 Mesa 补丁（`u_gralloc: query GraphicBufferMapper modifier in fallback`、`tu: commit autotune batches only after successful submission`），用 iDroid 的 `scripts/build-gpu.sh driver` 构建；对应 GitHub Actions run 4、预发布标签 `turnip-latest-4-1`。
- 配置脚本和基准脚本按项目许可证 **GPL-3.0-or-later** 提供；Mesa 驱动采用 MIT 等许可证，详见 `driver/LICENSES.txt`。
- iDroid 来源：[tiann/iDroid](https://github.com/tiann/iDroid)，GPL-3.0-or-later。UltraDroid 是该项目的非官方分支，与上游、Apple、Google、华为无关联。
