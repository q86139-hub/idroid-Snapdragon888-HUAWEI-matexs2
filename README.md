# iDroid-Snapdragon888 · HUAWEI Mate Xs 2 适配（非官方）

> **UltraDroid** 是一个**非官方、非商业的社区适配分支**，基于 [tiann/iDroid](https://github.com/tiann/iDroid)（commit `4303b0f16d2c339d9c2df44ad9711fa0fa5d4673`，v0.13.0）。
> 本项目与 iDroid 上游、Apple、Google、华为均无关联，也未获得其背书。应用名、包名、图标和开机动画已按上游 `TRADEMARKS.md` 的要求改成独立品牌 **UltraDroid**；代码继续遵循 GPL-3.0-or-later。

本仓库的目标是让 **华为 Mate Xs 2（PAL-AL00，骁龙 888 4G / SM8350，Adreno 660）在 HarmonyOS 4.2 上安装并运行 iDroid，而且使用 GPU 渲染**。

## 已集成到 APK 的 GPU 配置（2026-12-29 实测）

在 Mate Xs 2 上，**新版 Mesa Turnip + 系统内存回退模式（Sysmem Fallback）、60 Hz、2× 渲染、360 pt、灵动岛关闭、Vulkan 提交线程开启**已能消除桌面图标黑条；Home Screen 连续 6 个来回滑动基准为 **59.3 fps**（逐秒区间 57.4–60.4 fps）。

这套配置和 Mesa main 编译的 `libvulkan_freedreno.so` 已集成进当前 Release 的 `UltraDroid-MateXs2-v2000.apk`（2026-12-30 替换重建；文件名与版本号仍为 2000 / `0.13.0-matexs2.6`）。在骁龙 888 / Adreno 660 上，首次运行默认就是这套配置；旧安装里已经保存的显式设置不会被覆盖。其他 SoC 保持原有默认值。

配置值和驱动已经在 `dev.idroid.panel` 测试包上真机验证（无黑条、滑动基准 59.3 fps）；本次集成到公开 UltraDroid 包完成了编译、打包、签名校验和 Java 测试，**没有重新上机验证**。完整记录、旧安装用的 ADB 应用/恢复脚本和基准脚本见 [GPU-CONFIG.md](GPU-CONFIG.md) 与 [UltraDroid-MateXs2-GPU-config.zip](UltraDroid-MateXs2-GPU-config.zip)。

## 适用设备与配置

| 项目 | 要求 / 实测 |
| --- | --- |
| 机型 | **HUAWEI Mate Xs 2（PAL-AL00）**，本仓库主要适配对象 |
| 系统 | **HarmonyOS 4.2（Android 12 / API 31）**，实测 ROM `4.2.0.187(C00E180R2P3)` |
| SoC / GPU | **高通骁龙 888 4G（SM8350）/ Adreno 660** |
| 内核 | 实测 **Linux `5.4.86-qgki-g074206456458-dirty`（aarch64）**；CPU 特性中无 `paca/pacg`，`AT_HWCAP=0x119fff`，`HWCAP_PACA` 未设置，`PR_PAC_SET_ENABLED_KEYS` 返回 EINVAL |
| CPU | 需 arm64 且支持 LSE `atomics`（本机支持；`jscvt/paca/pacg/sha3` 由 ikernel 软件模拟） |
| 内存/存储 | 内存 6GB 起（8GB 推荐）；iOS 固件下载和解包预留约 50GB 空闲空间 |
| Android 版本 | GPU 渲染路径需 Android 11+；本适配目标为 API 31 |

### 内核兼容范围

- 若内核不向用户态公布 `HWCAP_PACA`（实测 Mate Xs 2 即如此），iDroid 走软件 PAC 模拟路径，内核门槛为 **Linux 4.19+**。
- 若内核公布 `HWCAP_PACA`，则必须带 PAC 密钥控制 prctl（Linux 5.13+，或 5.10/5.4 厂商内核回移了该 prctl），否则会明确报不支持——这是内核能力限制，不能靠跳过检查解决。
- 其它骁龙 888 机型（SM8325/SM8350/SM8350-AC、主板名 `lahaina`）也加入了 Turnip 优先规则，但没有真机验证；非 Adreno 660 / 非上述内核条件的设备不在支持承诺内。

## 实测探测结果

在 PAL-AL00 / HarmonyOS 4.2.0.187 上运行本仓库 Release 中的探测 APK：

```text
Device: HUAWEI PAL-AL00 (HWPAL)
Android: 12 / API 31
ROM: PAL-AL00 4.2.0.187(C00E180R2P3)
SoC: QTI / SM8350
GL_VENDOR=Qualcomm
GL_RENDERER=Adreno (TM) 660
GL_VERSION=OpenGL ES 3.2 V@0530.0 (2021 driver)
uname.release: 5.4.86-qgki-g074206456458-dirty
AT_HWCAP: 0x119fff
HWCAP_PACA: not set
PR_PAC_SET_ENABLED_KEYS: fails (errno 22: EINVAL)
VERDICT: OK-KERNEL-5.4: HWCAP_PACA is off; ikernel uses software PAC emulation
Turnip preference: true
```

首次设置里处理器会显示黄色提示：`缺少 jscvt, paca, pacg, sha3，由软件代为执行，iOS 启动可能会慢一些`。这是**非阻塞的提示**，不是红项，点继续即可；该提示来自内核实际未向用户态提供这些特性，ikernel 会用软件模拟。

## 这个适配改了什么

### 1. 修复 APK 打包格式（最初“无效安装包/MT 无安装选项”的根因）

- 之前用脚本重新组装 ZIP 时把 `resources.arsc` 重新压缩了。Android 11+ 要求资源表必须 **STORED（不压缩）且 4 字节对齐**，否则解析阶段就判 APK 无效。
- 现在保留 aapt2 的 ZIP 条目属性；已验证 `resources.arsc` 的压缩方法为 0、数据偏移 4 字节对齐，`zipalign -c -p 4` 通过。
- 主 APK 从官方 v0.13.0 APK 复制了 68 个原生/资源条目；其中只有 `libvulkan_freedreno.so` 被替换为下面所述的新版 Mesa Turnip，其余 67 个逐字节一致（`libikernel.so`、`libfwprep.so`、`libgpuhost.so`、`libreims_vgpu.so`、Metal bundle 等未改动）。

### 2. 鸿蒙 4.2 安装兼容

- `targetSdkVersion=31`（编译 Java 仍用 API 37 SDK，但打包时不写入 compileSdk 37 元数据；探测 APK 直接用 Android 12 / API 31 SDK 工具链构建）。
- `minSdkVersion=26`。
- 使用 **标准 Android Debug 证书**（`CN=Android Debug, O=Android, C=US`），v2 + v3 签名校验通过（minSdk 26，不需要 v1）；不需要华为开发者证书、AGC 或企业签名。
- 注意：这是 Debug 签名，不能覆盖官方 iDroid；且包名独立，安装 UltraDroid 不会继承旧 iDroid 的数据/固件。

### 3. GPU：骁龙 888 / Adreno 660 优先使用自带 Mesa Turnip

- 新增 `GpuPreference`：`SM8325`、`SM8350`、`SM8350-AC`、`SM6475`、`ro.soc.model` 含 `888` 或主板/硬件名含 `lahaina` 时，Auto 模式优先尝试 APK 自带的 Turnip（`libvulkan_freedreno.so`）。
- 失败后仍按原逻辑回退到系统驱动、Vulkan 1.1/1.2 adapter 和小下限模式。
- 在 Mate Xs 2 上，UBWC 模式会出现图标黑条/黑块；实测无黑条且能维持约 60 fps 的是 **系统内存回退模式（Sysmem Fallback）**。集成构建为骁龙 888 / Adreno 660 默认选择 Sysmem，并同时传入 `TU_DEBUG=sysmem,noubwc` 与 `MESA_VK_ENABLE_SUBMIT_THREAD=1`、把刷新率上限设为 60 Hz、界面大小设为 360 pt、渲染质量设为 2×、灵动岛默认关闭。
- 集成构建的 `libvulkan_freedreno.so` 来自 Mesa main `f5d813219c2d00367b1a594bc0f5b6e85fdef4e6` 加 iDroid 的 Mesa 补丁（SHA-256 `def38653e25924505b4223c60952c31c96d8abb1d26779b9ef40e16515105aa0`）；除此之外，GPU host、Metal bundle 等仍直接复用官方 v0.13.0 APK。

### 4. 内核兼容判断

- 新增 `KernelCompat`：从 `/proc/self/auxv` 读取 `AT_HWCAP` 的 `HWCAP_PACA`，不再仅凭 `/proc/cpuinfo` 的 `paca` 判断；`device.txt` 增加 `Kernel PAuth:` 一行。
- 对实测 PAL-AL00：内核没有启用用户态 PAuth，走 `ikernel` 的软件 PAC 模拟路径。原版内核门槛检查在该机 `/proc/cpuinfo` 实际也不含 `paca`，所以这块修改主要是让判断与内核真实能力一致，并为有需要的内核提供更准确的诊断。
- 没有修改或绕过设备内核；iDroid 的 `ikernel` 原生库沿用 v0.13.0 官方构建。

### 5. 独立品牌（上游 TRADEMARKS 要求）

- Android 包名改为 `io.github.q86139hub.ultradroid`。
- 应用显示名与桌面名称改为 **UltraDroid**。
- 使用原创的 U/轨道图标、深色背景和原创启动动画，不再使用上游的“Android 机器人 + 苹果”图标/开机画面。
- 保留上游版权、GPL-3.0 许可与出处说明；完整上游源码和第三方 notices 在原源码包/官方 APK 中保留。

## 安装

1. 从本仓库 **Releases** 页面下载 `UltraDroid-MateXs2-v2000.apk`（2026-12-30 替换重建版，已集成最新 Turnip 和 Mate Xs 2 默认 GPU 配置）。
2. 若安装了官方 iDroid 或旧的测试包，先卸载（或直接装成并存的 UltraDroid；两者包名不同，但调试签名也不允许升级覆盖）。
3. 打开 UltraDroid，按首次设置走：
   - 处理器黄色提示可忽略继续（软件模拟 PAC/jscvt/sha3）；
   - 内核项应通过；
   - 图形项应选择自带 Turnip；如仍提示不可用，可在设置 → 显示与图形 → GPU 驱动里手动选择 Turnip。
4. 准备 iOS 27.2.1 固件约需 11GB 下载、50GB 空闲空间。iDroid 会直接从 Apple 服务器下载固件，本仓库和 APK **不包含任何 Apple 固件**。
5. 华为手机建议在系统设置中允许 UltraDroid 自启动/后台运行，并把电池优化设为不限制。Android 12 的子进程限制可参考上游提示或使用 ADB 命令解除（详见 Release 中的 `INSTALL.md`）。

## 下载与源码

- Releases：APK、探测 APK、源码压缩包、SHA-256 校验文件。
- 源码包：v0.13.0 源码 + 本次全部修改（包名/品牌、图标、启动动画、内核/GPU 适配、打包脚本说明），详见 `README.source.md` 与包内 `docs/mate-xs2-harmonyos.md`。
- 上游项目：[https://github.com/tiann/iDroid](https://github.com/tiann/iDroid)；本仓库的修改基于 commit `4303b0f16d2c339d9c2df44ad9711fa0fa5d4673`。

## 已验证与未验证

**已验证：**

- 探测 APK 在本机 PAL-AL00 实机成功安装、打开，取得上述内核、CPU、GPU 信息。
- 新 APK 的 `resources.arsc` 不压缩且对齐、zipalign 通过、aapt2 可解析、v2/v3 签名校验通过。
- 主 APK 从官方复制的 68 个原生/资源条目中，除 `libvulkan_freedreno.so` 外的 67 个与官方 v0.13.0 逐字节一致；该 Turnip 使用已验证的新版 Mesa 构建。
- 新增 Java 测试 `KernelCompatTest`、`GpuPreferenceTest` 通过。
- 在当前测试包（`dev.idroid.panel`，新版 Mesa Turnip 测试驱动）上验证了 Sysmem 配置：桌面图标无黑条，连续滑动基准 59.3 fps。
- 公开 UltraDroid v2000 的集成构建已通过编译、打包与签名校验，且应用默认值测试通过；集成后的公开 APK 没有重新上机验证。

**未验证 / 已知限制：**

- UltraDroid 主 APK 的完整首次启动、iOS 固件准备/开机过程尚未公开验证；如失败请提供应用内导出的日志。
- Adreno 660 的 GPU 渲染在其它机型上有“能出图但偏慢”的报告（iDroid #1608）；当前 Sysmem 配置在测试包上滑动基准为 59.3 fps，但不保证所有场景稳定 60 fps。
- 其它骁龙 888 机型、其它 HarmonyOS 版本、其它内核未测试；如内核启用了 PAuth 又没有密钥控制 prctl，则不支持。

## 许可与商标

- 项目代码遵循 **GNU GPL v3.0 或更高版本**（见 `LICENSE`）。修改版同样按 GPL-3.0-or-later 发布。
- iDroid 的名称和原图标属于上游项目（见上游 `TRADEMARKS.md`）；UltraDroid 不使用其作为本分支的标识，仅以文字注明来源。Apple、iPhone、iOS 是 Apple Inc. 的商标；Android 是 Google LLC 的商标；HUAWEI、HarmonyOS 是华为的商标。
- 本项目不包含 Apple 固件、密钥或任何绕过授权的内容；使用 Apple 软件须遵守其许可。

## 致谢

感谢 [tiann/iDroid](https://github.com/tiann/iDroid) 提供 iDroid、reims-vgpu、metal2vulkan 的移植与测试基础，感谢 Mesa/Turnip、libadrenotools 等开源项目。
