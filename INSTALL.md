# UltraDroid for Mate Xs 2 — 安装与验证

## 下载哪个文件

- `UltraDroid-MateXs2-v2000.apk`：主 APK，包名 `io.github.q86139hub.ultradroid`，桌面名称 **UltraDroid**，版本 `0.13.0-matexs2.6`。
- `UltraDroid-MateXs2-probe-v6.apk`：轻量内核/GPU 探测 APK，包名 `dev.idroid.matexs2probe2`，可与官方 iDroid 并装。
- `UltraDroid-MateXs2-source.zip`：完整修改版源码（v0.13.0 基线 + 全部补丁）。
- `SHA256SUMS.txt`：校验和。

## 安装

1. 传输 APK 到手机并在文件管理器点安装（APK 的 `resources.arsc` 已按 Android 11+ 要求不压缩且对齐）。
2. 主 APK 使用标准 Android Debug 签名，且是独立包名；若装过官方 iDroid，UltraDroid 不会沿用官方数据。可以把官方 iDroid 留着并装 UltraDroid，也可以先卸载官方版。
3. 首次设置中遇到“缺少 jscvt, paca, pacg, sha3，由软件代为执行”的黄色提示属于正常，继续即可；内核 5.4.86 已验证无 HWCAP_PACA。
4. 图形探测应优先使用自带 Turnip；若没有，进入“设置 → 显示与图形 → GPU 驱动”手动选 Turnip。
5. 需要约 50GB 空闲存储来下载并展开 iOS 固件。APK 不含 Apple 固件，由 iDroid 在手机上从 Apple 服务器下载。

## 解除 Android 12 子进程限制（可选）

有 ADB 时：

```powershell
adb shell device_config set_sync_disabled_for_tests persistent
adb shell device_config put activity_manager max_phantom_processes 2147483647
adb shell settings put global settings_enable_monitor_phantom_procs false
```

可用 Release 里的 `unlock-phantom-processes.bat` 自动执行并回读数值。

## 验证

```powershell
adb shell uname -a
adb shell "od -An -tx8 /proc/self/auxv"
```

实测本机输出：`5.4.86-qgki-...`，`AT_HWCAP=0x119fff`，无 `HWCAP_PACA`。

如主程序启动失败：在应用内 **设置 → 反馈与诊断 → 分享日志** 导出 ZIP；日志中 `device.txt` 会记录 `Kernel PAuth`，`gpu-host.log` 会记录 Turnip 是否加载。请把日志附到 GitHub Issue。
