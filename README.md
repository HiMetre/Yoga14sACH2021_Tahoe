# Yoga 14s ACH 2021 — macOS Tahoe 26.7 EFI

![关于本机：macOS Tahoe 26.7.2](about-this-mac.jpg)

联想 Yoga 14s ACH 2021（82MS）。Ryzen 7 5800H，Radeon Vega（Cezanne `1002:1638`），Realtek ALC287，Intel AX200。系统盘为内置 Fanxiang。

基于 macOS Tahoe **26.7.1**，已正常升级到 **26.7.3**。

OpenCore **1.0.8 RELEASE**。BIOS 为定制固件 GZCN27WW，不支持升级；该固件包含 32 GB 内存支持（本机 32 GB 为硬改内存，原厂为 16 GB，此配置理论上同样适用于 16 GB 原版）。配置文件为 `EFI/OC/config.plist`。

## 1. 当前配置与硬件状态

### 1.1 引导

| 项 | 值 |
| --- | --- |
| OpenCore | 1.0.8 RELEASE（`BOOTx64.efi`、`OpenCore.efi`、`OpenRuntime.efi`、`OpenCanopy.efi`、`ResetNvramEntry.efi`） |
| `HfsPlus.efi` | acidanthera/OcBinaryData |
| `boot-args` | `keepsyms=1 -FIPeriodic -NRedDisplayFix -NRedVideoFix -NRedUMA rhv_enable_svm=1 rhv_allow_users=1 rhv_hv=1 itlwm_he=1 -amdcppc` |
| `Misc.Debug.Target` | `0` |
| `AppleDebug` / `LogModules` | `false` / 空 |
| `DisplayLevel` | `2147483650` |
| `ApplePanic` | `true`（panic 写成 EFI 根目录 `panic-*.txt`） |
| `EnableWriteUnprotector` | `true` |
| `RebuildAppleMemoryMap` | `false` |
| `SyncRuntimePermissions` | `false` |
| RestrictEvents | `revcpu=1`，`revcpuname=AMD Ryzen 7 5800H`，`revpatch=auto,sbvmm` |
| `csr-active-config` | `430A0000` |
| SMBIOS | `MacBookPro16,2`。`SystemSerialNumber`、`MLB` 为空，`SystemUUID` 与 `ROM` 为全 0 |

`DisableLinkeditJettison` 供 SimpleHDA 保留运行时符号表，`keepsyms=1` 保留内核符号。`-FIPeriodic` 做 TSC 周期同步。`-NRedDisplayFix -NRedVideoFix -NRedUMA` 属于当前自维护版 NootedRed（其中 `-NRedUMA` 开启统一内存扩展纹理预算，本机 32 GB 内存下约 11 GB；如需关闭外接音频修复可额外加入 `-NRedNoAudioFix`）。`rhv_enable_svm=1` 打开 AMD-V，`rhv_allow_users=1` 允许普通用户使用虚拟化，`rhv_hv=1` 由 RyzenHV 提供 Hypervisor.framework（`com.docker.hyperkit` 的 5 处分支补丁直接打在磁盘二进制并重签，不关闭全局 AMFI）。`itlwm_he=1` 开启 AirportItlwm-Tahoe 的 Wi-Fi 6（802.11ax / HE）支持。`-amdcppc` 在自维护版 `AMDRyzenCPUPowerManagement` 中启用基于 MSR 的 AMD CPPC2 硬件自治调频（详见 2.3 与 3.12）。

写入本机 EFI 前请填写序列号、MLB、UUID，ROM 填网卡 MAC 的 6 字节。使用 iCloud / iMessage 前，到 [Apple 保修查询](https://checkcoverage.apple.com/) 确认序列号显示“无效”。

### 1.2 硬件状态

状态以 Tahoe 26.7.3 在本机上的实测结果为准。

| 硬件 | 状态 | 实现 |
| --- | --- | --- |
| 处理器 | 正常 | AMD_Vanilla PR #215 内核补丁，核心数 `08`；[HiMetre/SMCAMDProcessor](https://github.com/HiMetre/SMCAMDProcessor)（`0.7.2` + MSR CPPC2 + S3 唤醒睿频恢复，`-amdcppc`）、SMCAMDProcessor |
| 核显、内屏 | 正常 | [HiMetre/NootedRed](https://github.com/HiMetre/NootedRed)（`v1.0.0-pre-release.2-vcn2-audio.2`）。Metal 3，静态显存 2 GB，`-NRedUMA` 动态纹理预算约 11 GB。华星 CSOT `MNE007ZA1-1`，2880×1800，缩放 1440×900 @ 90 Hz，30-bit |
| 视频硬解、硬编 | 正常 | VCN 2，`AMDRadeonVADriver2`。`-NRedVideoFix` 开启 H.264、HEVC（Main / Main 10，最高 5.1）、VP9 硬解及 H.264 / HEVC 硬编；另含 VCN2 多队列联合复位与 fence-only replay 恢复修复（`NRedVCNResetFix = 1`、`NRedVCNResetGroupReady = 1`、`NRedVCNFenceReplayFix = 1`）。AV1、MPEG-2、MPEG-4、JPEG 无硬解 |
| 外接显示 | 正常 | 3840×2160 @ 60 Hz，30-bit。机身 HDMI 在 NootedRed 下识别为 DisplayPort |
| 扬声器、麦克风 | 正常 | AppleALC 1.9.8 + SimpleHDA 1.0.3，`layout-id = 13`，普通 IOAudio（未安装 HAL） |
| 外接显示器音频 | 正常 | 由 [HiMetre/NootedRed](https://github.com/HiMetre/NootedRed) 修复 APU HDMI/DP 音频 Pin NID 动态映射（`NRedAudioFix = 2`），外接显示器音频正常输出；内置扬声器不受影响 |
| 亮度 | 正常 | BrightnessKeys 1.0.3 |
| 无线 AX200 | 正常，功能受限 | AirportItlwm-Tahoe（`itlwm_he=1`，实测 802.11ax 5 GHz 80 MHz / MCS 11 / 1200 Mbps）。纯 WPA3、强制 PMF、AirDrop 不可用 |
| 蓝牙 | 正常 | IntelBluetoothFirmware / IntelBTPatcher 2.5.4 + BlueToolFixup 2.7.2（已避开 2.4.0 固件经典搜索 1205 闪烁问题，见 3.10） |
| 触摸板 | 正常 | 官方原版 VoodooI2C 2.9.1（含 VoodooGPIO 1.1）与 VoodooI2CHID 2.9.1，经 `Kernel → Patch` 热补丁分别修复 `registerService()` 竞态、USB 接收器拔出 panic 与 `VoodooGPIOAMD` 并发注册/共享 IRQ 7 竞态（见 3.2、3.9、3.13） |
| 键盘 | 正常 | VoodooPS2Controller 2.3.7。OpenCanopy 超时 3 秒，固件菜单只接受 USB 键盘 |
| Fn+Q 性能模式 | 正常 | YogaSMC 转发 VPC 事件，[YogaControl](https://github.com/HiMetre/YogaControl) 接收 |
| 键盘背光 | 仅硬件键 | Fn+空格。YogaSMC 报告本机不支持软件切换 |
| 电池读数 | 正常 | 原生 `_BIF` / `_BST` + ECEnabler 1.0.6 + SMCBatteryManager |
| 性能模式功耗 | 正常 | DYTC rev 5 + CPPC2 联动（[YogaControl](https://github.com/HiMetre/YogaControl)）。省电（`<3.2GHz`）短时满载约 12 W / 1.5 GHz；均衡（`<3.6GHz`）约 24 W / 2.7 GHz；性能（`∞`）约 40 W / 3.7 GHz，机身热透后持续约 32–36 W / 2.4–2.7 GHz（约 86 °C）。封装功耗含核显 |
| USB | 正常 | XHC0 / XHC1 原生枚举，未使用 USBMap |
| 摄像头 | 正常 | 系统自带 USB 视频 |
| 睡眠 | 内存睡眠 | `hibernatemode 0`。扩展坞保持插入时，`SSDT-XHCW` 屏蔽 `XHC0`/`XHC1`/`GP17` 的 `_PRW` 并在 `_PTS` 里清掉 PME，见 3.8 |
| 内置 NVMe | 正常 | Fanxiang。顺序读约 3600 MB/s，写约 2600 MB/s，见 3.5 |
| Docker / UTM | 正常 | [HiMetre/ryzen-hypervisor.framework](https://github.com/HiMetre/ryzen-hypervisor.framework) `0.7.27`，原生模式 `rhv_hv=1`（支持休眠保持 Guest TSC 连续与只读客户机内存映射；`com.docker.hyperkit` 采用磁盘静态补丁，不关闭全局 AMFI，见 3.11） |
| 有线网 | 无此硬件 | `NullEthernet` 与 `SSDT-RMNE` 关闭，AX200 作为 `en0` |

重启前先拔扩展坞，系统把无线登记为 `en0`；之后再插入，扩展坞排在 `en0` 后面。

### 1.3 加载项

ACPI 正在加载：`SSDT-XOSI`、`SSDT-ALS0`、`SSDT-EC`、`SSDT-PLUG-ALT`、`SSDT-PNLF`（`GP17.VGA`）、`SSDT-USBX`、`SSDT-XHCW`。`SSDT-RMNE` 不加载。

DeviceProperties：`PciRoot(0x1)/Pci(0x8,0x1)/Pci(0x0,0x6)` 的 `layout-id = 13`，`Pci(0x0,0x5)` 的 `external-audio`。`\_SB.PCI0` 的 `_UID` 为 1，所以路径是 `PciRoot(0x1)`。日志和 Windows 里的 `PciRoot(0x0)` 是固件编号，不能写入 DeviceProperties。内置盘插槽 `PciRoot(0x1)/Pci(0x2,0x4)/Pci(0x0,0x0)` 上无注入属性。

启用的 kext（顺序同 `Kernel → Add`）：

Lilu 1.7.2、VirtualSMC / SMCBatteryManager / SMCLightSensor 1.3.8、ForgedInvariant 1.5.0、ECEnabler 1.0.6、AppleMCEReporterDisabler、AMDRyzenCPUPowerManagement（HiMetre fork `0.7.2` + CPPC2）、SMCAMDProcessor、NootedRed（HiMetre fork `v1.0.0-pre-release.2-vcn2-audio.2`）、NVMeFix 1.1.3、RestrictEvents 1.1.6、VoodooPS2 2.3.7、VoodooI2C 2.9.1（VoodooGPIO、VoodooI2CServices、VoodooInput 1.1.6）、VoodooI2CHID 2.9.1、BrightnessKeys 1.0.3、AppleALC 1.9.8、SimpleHDA 1.0.3、YogaSMC 1.5.3、IntelBluetoothFirmware 2.5.4、IntelBTPatcher 2.5.4、BlueToolFixup 2.7.2、AirportItlwm-Tahoe 2.4.0、RyzenHV（HiMetre fork `0.7.27`）。

> 除 `NootedRed.kext`、`RyzenHV.kext` 与 `AMDRyzenCPUPowerManagement.kext` 来自本机自维护的 Fork 仓库外，其余所有 kext（包括 `VoodooI2C.kext` 与 `VoodooI2CHID.kext`）均保持官方原版，未修改任何二进制或 `Info.plist`。

SimpleHDA 与 AirportItlwm-Tahoe 限定 Darwin 25.x。SimpleHDA 位于 Lilu、AppleALC 之后。

关闭（文件仍在目录中）：

| kext | 原因 |
| --- | --- |
| USBMap | 每个控制器端口少于 15 个。开启后安装阶段停在 `Waiting on boot-uuid-media` |
| FeatureUnlock 1.1.8 | `MaxKernel` 为 24.99.99，Tahoe 不加载 |
| NullEthernet | 本机无网口。虚拟网卡会占掉 `en0` |

系统侧（不在 EFI 内，重装后需重做）：

- 内屏名称：把 `PostInstall/DisplayOverride/` 复制到 `/Library/Displays/Contents/Resources/Overrides/`。名称 `Yoga 14s 2.8K (CSOT MNE007ZA1-1)`。EDID 三原色和白点与 sRGB 一致，颜色描述用默认或 sRGB IEC61966-2.1。
- 电源：`pmset -a` 为 `powernap 0`、`tcpkeepalive 0`、`proximitywake 0`、`standby 0`、`hibernatemode 0`，交流电源 `womp 0`。睡眠期间“查找我的 Mac”不可用。
- 性能模式面板：[YogaControl](https://github.com/HiMetre/YogaControl)，安装于 `/Applications/YogaControl.app`。原版 YogaSMCNC 与偏好面板已卸载。
- `PostInstall/SimpleHDA-HAL-1.0.3.pkg` 不安装。声卡引擎的 `IOAudioEngineCoreAudioPlugIn` 指向该插件时，豆包输入法会自行退出，因此保持普通 IOAudio。

状态核对命令：

```sh
ioreg -lw0 -r -n IGPU | grep -E 'NRed(DisplayFixEnabled|MetalTopologyApplied|OpenGLEnabled|VCNUserDynamicMatched|VP9Applied|VCNResetFix|VCNResetGroupReady|VCNFenceReplayFix|AudioFix|UMAState|UMATextureBudgetBytes)'
kextstat | grep -E 'NootedRed|RyzenHV|AppleALC|SimpleHDA|AirportItlwm|IntelBluetooth|BlueToolFixup|VoodooI2C'
sysctl machdep.tsc kern.hv_support
ioreg -rn IdeaVPC -d1
ioreg -rn AMDRyzenCPUPowerManagement -d1 | grep -E 'CPPC(Supported|Active|EPP|MaxPerf|NominalPerf|HighestPerf|WakeRestoreCount)'
```

## 2. 自维护与第三方驱动

所有下载链接与 SHA-256 校验记录在 `components.json`。

### 2.1 核显：`NootedRed`（自维护 Fork）

| 项 | 值 |
| --- | --- |
| 硬件 | AMD Radeon Graphics，Cezanne `1002:1638`（修订 `0x00c5`，ROM `113-CEZANNE-017`） |
| 仓库 | [HiMetre/NootedRed](https://github.com/HiMetre/NootedRed)（Fork 自 [steve12311/NootedRed](https://github.com/steve12311/NootedRed)） |
| 版本 / 发布 | [`v1.0.0-pre-release.2-vcn2-audio.2`](https://github.com/HiMetre/NootedRed/releases/tag/v1.0.0-pre-release.2-vcn2-audio.2)（RELEASE） |
| 本机参数 | `boot-args` 含 `-NRedDisplayFix -NRedVideoFix -NRedUMA`（关闭外接音频修复可用 `-NRedNoAudioFix`） |
| 本机显示 | 内屏 2880×1800 @ 90 Hz，30-bit；外接 3840×2160 @ 60 Hz，30-bit；Metal 3 |
| 实测属性 | `NRedDisplayFixEnabled = 1`、`NRedMetalTopologyApplied = 1`、`NRedOpenGLEnabled = 1`、`NRedVCNUserDynamicMatched = 1`、`NRedVP9Applied = 16`、`NRedVCNResetFix = 1`、`NRedVCNResetGroupReady = 1`、`NRedVCNFenceReplayFix = 1`、`NRedAudioFix = 2`、`NRedUMAState = 5`、`NRedUMATextureBudgetBytes = 11811160064` |

在 `steve12311/NootedRed v1.0.0-pre-release.2` 基础上，本 Fork 新增两项由 AI 辅助（Vibe Coding）完成并在本机实机验证通过的修复：
1. **VCN2 多队列联合复位与 Fence-Only Replay**（`NootedRed/VCN.cpp`）：修复 VCN2 硬件编解码并发或唤醒卡死后的重置恢复流程，按原生 `stopQueue` 引用计数同步停用并重启同引擎全部活跃伴随环以触发硬件级复位，配合 fence-only replay 避免无限 GPU Reset 循环与 `WindowServer` 看门狗崩溃。
2. **AMD APU HDMI / DP 外接音频修复**（`NootedRed/X6000FB.hpp` / `.cpp`）：动态读取 AMD DC 实际分配给外接 DIG 的 Azalia 端点（跳过内置 eDP），在 `reportCapabilities_LinkInfo` 中将 `"audio-codec-info"` 重映射到真实存在的 Pin NID（避免写入不存在的幽灵 Pin 节点），同时补全 CEA-861 EDID 回退与 `converter_disable_audio` 保护。

### 2.2 虚拟化：`RyzenHV`（自维护 Fork）

| 项 | 值 |
| --- | --- |
| 仓库 | [HiMetre/ryzen-hypervisor.framework](https://github.com/HiMetre/ryzen-hypervisor.framework)（Fork 自 OverlordDev 并合入 thanhnndev 改动） |
| 版本 / 发布 | [`v0.7.27`](https://github.com/HiMetre/ryzen-hypervisor.framework/releases/tag/v0.7.27) |
| 本机参数 | `rhv_enable_svm=1 rhv_allow_users=1 rhv_hv=1` |
| 用途 | 在 AMD-V（SVM）上提供 `Hypervisor.framework`，本机 Docker Desktop（HyperKit）与 UTM 均正常运行 |

在合并上游 `v0.7.9-beta` 与 `thanhnndev`（`0.7.11`–`0.7.26`）优化的基础上，本 Fork 新增休眠唤醒后自动补偿 VMCB `tscOffset` 保持 Guest TSC 连续、支持只读客户机内存映射与 `settings-store.json` 完整写入修复（同样为 Vibe Coding 产出并在本机实测通过）。

### 2.3 处理器电源管理：`AMDRyzenCPUPowerManagement`（自维护 Fork）

| 项 | 值 |
| --- | --- |
| 仓库 | [HiMetre/SMCAMDProcessor](https://github.com/HiMetre/SMCAMDProcessor)（Fork 自 [trulyspinach/SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor)） |
| 版本 / 提交 | `0.7.2`（提交 [`f601d58`](https://github.com/HiMetre/SMCAMDProcessor/commit/f601d58)，保持与原版 `SMCAMDProcessor.kext` 及 `AMD Power Gadget` 的 ABI 与版本白名单完全兼容） |
| 本机参数 | `boot-args` 含 `-amdcppc`（可选 `amdcppc_epp` / `amdcppc_max` / `amdcppc_min` / `amdcppc_des`） |
| 实测属性 | `CPPCSupported = Yes`、`CPPCCapValid = Yes`、`CPPCActive = Yes`、`CPPCLowestPerf = 15`、`CPPCLowestNonlinearPerf = 41`、`CPPCNominalPerf = 119`、`CPPCHighestPerf = 196` |

在原版 `0.7.2` 基础上新增通用 MSR CPPC2 实现（支持所有 `CPUID 0x80000008 EBX[27] = 1` 且 BIOS 开启 CPPC 的 Zen 3 APU / Zen 3+ / Zen 4 / Zen 5 处理器，不支持时自动回退传统 P-State）：
1. **硬件自治细粒度调频**：通过 `0xC00102B0`–`0xC00102B4` 交由 AMD SMU 以 25 MHz 步进微秒级调频，保留 BIOS 原生 P-State 表（`3200 / 1300 / 1200 MHz`）不被改写，并用各核 `CAP1.HIGHEST_PERF` 为 `pmRyzen_choose_cpu()` 提供首选核调度提示。
2. **S3 睡眠唤醒睿频恢复**：唤醒后自动重刷 `CPPC_ENABLE` 与 `CPPC_REQ`，并通过非阻塞定时器状态机（等待 2000 ms 避开共享 SMU 核显 `ATY,RadeonFramebuffer` 500–600 ms 的唤醒覆盖后，将 `HWCR.CpbDis` 置 `1` 维持 150 ms 再恢复 `0`）解除 Cezanne/Zen 3 唤醒后 SMU 锁死在基频的问题，并导出 `CPPCWakeRestoreCount` 计数供核验。
3. **运行时控制与面板联动**：扩展 UserClient selector `20–23` 与 IORegistry 属性，支持 `tools/cppc_ctl.py` 命令行调节以及 [YogaControl](https://github.com/HiMetre/YogaControl) 随 DYTC 档位联动；同时合入 Zen 5 (`0x1A`) 支持、安全 `rdmsr_carefully` 防 panic 与 32 位 RAPL 溢出修复。完整技术细节见该仓库 [README_CN.md](https://github.com/HiMetre/SMCAMDProcessor/blob/master/README_CN.md)。

### 2.4 无线与蓝牙

AX200 是组合卡，无线与蓝牙来自两个项目：

| 项 | 无线 | 蓝牙 |
| --- | --- | --- |
| 驱动 | AirportItlwm-Tahoe | IntelBluetoothFirmware、IntelBTPatcher、BlueToolFixup |
| 版本 | 2.4.0-alpha，提交 `7204c69` | 2.5.4；BlueToolFixup 2.7.2 |
| 发布 | [laobamac/itlwm](https://github.com/laobamac/itlwm) | [lshbluesky/IntelBluetoothFirmware 2.5.4](https://github.com/lshbluesky/IntelBluetoothFirmware/releases/tag/v2.5.4)、[acidanthera/BrcmPatchRAM 2.7.2](https://github.com/acidanthera/BrcmPatchRAM) |
| 界面 | 原生 Wi-Fi | 系统蓝牙栈 |
| 内核范围 | Darwin 25.x | Tahoe 26 |

不加载 `IntelBluetoothInjector`。Wi-Fi 6（HE）通过 `itlwm_he=1` 开启，见 3.4。

### 2.5 其余第三方组件

| 组件 | 版本 | 来源 |
| --- | --- | --- |
| OpenCorePkg | 1.0.8 | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) |
| Lilu / VirtualSMC / AppleALC / RestrictEvents | 1.7.2 / 1.3.8 / 1.9.8 / 1.1.6 | acidanthera |
| NVMeFix / FeatureUnlock / VoodooPS2 / BrightnessKeys | 1.1.3 / 1.1.8 / 2.3.7 / 1.0.3 | acidanthera |
| ECEnabler | 1.0.6 | [averycblack/ECEnabler](https://github.com/averycblack/ECEnabler) |
| ForgedInvariant | 1.5.0 | [ChefKissInc/ForgedInvariant](https://github.com/ChefKissInc/ForgedInvariant) |
| SimpleHDA | 1.0.3 | [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) |
| VoodooI2C / VoodooI2CHID | 2.9.1 | [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) |
| YogaSMC | 1.5.3 | [zhen-zen/YogaSMC](https://github.com/zhen-zen/YogaSMC) |
| AMD 内核补丁 | PR #215 @ `a174cca` | [AMD-OSX/AMD_Vanilla#215](https://github.com/AMD-OSX/AMD_Vanilla/pull/215) |
| HfsPlus.efi | OcBinaryData master | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData) |

`components.json` 中 15 个带 GitHub Release digest 的组件（含自维护的 `HiMetre/NootedRed` 与 `HiMetre/ryzen-hypervisor.framework`）均已核对 SHA-256；VoodooPS2 2.3.7、VoodooI2C 2.9.1、BrightnessKeys 1.0.3 发布页无摘要，记录为本地计算值。

## 3. 本机改动

每条写根因、改动，以及能否用到别的机器。

### 3.1 无 MAT 固件写 NVRAM：`EnableWriteUnprotector`

**根因。** 定制固件 `GZCN27WW`（Phoenix SCT）没有提供 `EFI_MEMORY_ATTRIBUTES_TABLE`（`MAT support is 0`）。固件运行时驱动的整块镜像（含数据页）都被标成 `EfiRuntimeServicesCode`，而 XNU `efi_init` 把这类区域映射成只读可执行（RX）。若按现代 MAT 平台模板关闭 `EnableWriteUnprotector`、开启 `RebuildAppleMemoryMap` / `SyncRuntimePermissions`，固件写 NVRAM 时修改自己的数据页会触发写只读页导致整机冻结。

**改动。** 使用 OpenCore 标准无 MAT 组合：`Booter → Quirks` 保持 `EnableWriteUnprotector = true`、`RebuildAppleMemoryMap = false`、`SyncRuntimePermissions = false`，配合 `OpenRuntime.efi` 在调用运行时服务期间临时清零 `CR0.WP`。实测原生 NVRAM 写入、`IONVRAM-FORCESYNCNOW-PROPERTY` 落盘与重启持久化均正常，无需破坏 `EfiRuntimeServicesCode` 的 W^X。

**是否通用。** 适用于所有 `MAT support is 0` 的无 MAT 固件。有 MAT（`MAT support is 1`）的机器应改用 `EnableWriteUnprotector = false`、`RebuildAppleMemoryMap = true`、`SyncRuntimePermissions = true`。

### 3.2 拔出罗技 USB 接收器后内核 panic

**根因。** `VoodooI2CHID` 的 Multitouch、Precision Touchpad、Stylus、Touchscreen 匹配项不限总线。USB 上带触摸用途页（Usage Page `0x0D`）的接口会被误认成触摸设备，接收器拔出时该 HID 设备在 `IOHIDDevice::didTerminate` 空指针 panic。内置触摸板在 I2C 上，不依赖 USB 匹配。

**改动。** 保持官方原版 `VoodooI2CHID.kext`（含 `Info.plist` 与 `_CodeSignature`，来自 VoodooI2C 2.9.1）不做任何修改，改由 `config.plist` 的 `Kernel → Patch` 对 `com.alexandred.VoodooI2CHID` 打 1 条单字节等长补丁（`Count = 1`）：在基类 `VoodooI2CMultitouchHIDEventDriver::handleStart()` 中，将已有的 `strncmp(transport, "USB", 4) == 0` 跳转从跳过 `setProperty`（`74 24` → `je 0x418d`）改为跳至同函数提前失败跳转点（`74 D6` → `je 0x413f` → `je 0x42be` 直接 `return false`），让 4 个子类在遇到 USB 设备时统一安全退出并交回系统自带 `AppleUserHIDEventDriver` / `IOHIDEventDriver`。升级到更新版 `VoodooI2C` 时直接替换官方整包并核对 `Count = 1` 即可。

**是否通用。** 适用于使用未限制总线的 VoodooI2CHID 2.9.1、且 USB 上存在触摸描述符外设的机器。

### 3.3 启动黑屏：AMD 各核 TSC 不对齐

**根因。** 本机固件不保证各核 TSC 同步。macOS 要求各核时间戳同步，否则调度停在用户态（`IOConsoleUsers` 附近），开启 NootedRed 后表现为黑屏；Tahoe 26.4 及以上还会因非单调时间在 `thread_invoke` / `thread_dispatch` 中 panic。此外 NootedRed 只认可 ForgedInvariant，不兼容 `AmdTscSync`（[ChefKissInc/NootedRed#270](https://github.com/ChefKissInc/NootedRed/issues/270)）。

**改动。** 使用 ForgedInvariant 1.5.0，紧跟 Lilu 与 VirtualSMC，`boot-args` 含 `-FIPeriodic`（不与其他 TSC 同步 kext 共用）；另合入 [AMD_Vanilla PR #215](https://github.com/AMD-OSX/AMD_Vanilla/pull/215)（`a174cca`）里 Darwin 25.4.0–25.99.99 的 laobamac 时间补丁。

**是否通用。** 适用于运行 Tahoe 26.4+ 且搭配 NootedRed 的 AMD 机器。

### 3.4 开启 Wi-Fi 6（`itlwm_he=1`）

**改动。** 在 `boot-args` 中加入 `itlwm_he=1`（驱动内通过 `PE_parse_boot_argn("itlwm_he", &val, 4) && val == 1` 判断）。实测 AX200 在 `AirportItlwm-Tahoe 2.4.0-alpha (7204c69)` 下正常协商至 `802.11ax`、5 GHz 80 MHz、`MCS 11`、`1200 Mbps`。纯 WPA3、强制 PMF 和 AirDrop 仍不支持。

**是否通用。** 适用于使用 `laobamac/itlwm` Tahoe 构建且网卡支持 802.11ax（如 AX200）的机器。

### 3.5 内置 NVMe

**现状。** GPP6 上的 Fanxiang 作系统盘。顺序读约 3600 MB/s，写约 2600 MB/s（PCIe 3.0 x4 有效载荷上限约 3.94 GB/s）。

**改动。** 该插槽不注入 `built-in`、`class-code`、`ps-max-latency-us`，仅开启 NVMeFix 1.1.3。

**是否通用。** 只针对本机 GPP6 与当前 BIOS。

### 3.6 Tahoe 移除 AppleHDA 后的音频配置

**根因。** Tahoe 删除了系统内置的 AppleHDA，单独加载 AppleALC 无法让板载声卡出声。

**改动。** 在 AppleALC 1.9.8 之后加载 SimpleHDA 1.0.3（限定 Darwin 25.x），配合 `DisableLinkeditJettison` 保留符号表；板载 ALC287 注入 `layout-id = 13`（`PciRoot(0x1)/Pci(0x8,0x1)/Pci(0x0,0x6)`）。不安装 `SimpleHDA-HAL-1.0.3.pkg`（引擎属性指向该 HAL 插件会导致豆包输入法自行退出），保持普通 IOAudio。外接 HDMI/DP 显示器音频则由 [HiMetre/NootedRed](https://github.com/HiMetre/NootedRed) 的 `NRedAudioFix = 2` 负责。

**是否通用。** AppleALC + SimpleHDA 适用于 Tahoe 上恢复 AppleHDA 布局；`layout-id = 13` 对应本机 ALC287。

### 3.7 其余配置差异

| 项 | 根因 | 改动 | 是否通用 |
| --- | --- | --- | --- |
| USBMap | XHC0/XHC1 端口均少于 15 个，不需要映射；启用后停在 `Waiting on boot-uuid-media` | 关闭（personality 的 `model` 已是 `MacBookPro16,2`） | 端口少于 15 个的控制器可不映射 |
| 机型 | `MacBookPro16,3` 不在 Tahoe 支持列表 | 改为 `MacBookPro16,2` | 支持列表是通用约束 |
| ACPI | DSDT 的 EC 在 `\_SB.PCI0.LPC0.EC0`，无 `LPCB`、`H_EC`、`HKEY`、`_BIX` | 不加载 ThinkPad / 通用 EC 电池相关 SSDT 与对应重命名；电池走原生 `_BIF` / `_BST` | 只适用于这份 DSDT |
| `npci=0x2000` | 禁止 64 位 PCI 窗口；核显与 XHC 在 `GP17`（00:08.1）下、地址在 4 GB 以上 | 不使用 | 4 GB 以上的核显或 USB 控制器均不应添加 |
| 虚拟网卡 | 本机无有线网口，虚拟网卡会占掉 `en0` | 关闭 `NullEthernet.kext` 与 `SSDT-RMNE`，AX200 作为 `en0` | 无内置网口且需无线作 `en0` 的机器适用 |

### 3.8 扩展坞导致合盖睡眠反复暗唤醒并冻结

**根因。** 扩展坞挂在 `GP17` 下的 `XHC0`、`XHC1`，桥与两颗控制器的唤醒 GPE 均为 `0x19`（盖子与电源键不用此 GPE）。正常唤醒后 `AppleUSBXHCIPCI` 会重新打开这两颗控制器的 PME（`acpi-pmcap-offset` 为 80，PMCSR 在配置空间偏移 `0x54`），导致合盖后每几分钟被反复暗唤醒，最终某次恢复卡死冻结。

**改动。** 加载 `SSDT-XHCW.aml` 并配合 DSDT `ACPI → Patch`：

- `_PTS`→`ZPTS`：Find `5F 50 54 53 01`，Replace `5A 50 54 53 01`，`Count = 1`。新的 `_PTS` 先调用 `ZPTS`，再将 `GP17`、`XHC0`、`XHC1` 的 PME Enable 清 0、PME Status 写 1。
- 方法体为 `Return (GPRW (0x19, 0x03))` 或 `0x04` 的 `_PRW`→`XPRW`（`XHC0`/`XHC1`），以及 `GP17` 内 `If (WKPM)` 对应 `_PRW`→`XPRW`。

GPE `0x19` 不会被武装，扩展坞可保持插入正常睡眠；开盖与电源键唤醒不受影响。

**是否通用。** 只适用于 `\_SB.PCI0.GP17.XHC0` / `XHC1` 且电源管理能力在配置空间偏移 80 的机器。

### 3.9 重启后触摸板偶发失灵：`VoodooI2CNativeEngine` 的 `registerService()` 竞态

**根因。** `VoodooI2C`（2.8、2.9.1 及上游 master 均存在）中，父类 `VoodooI2CMultitouchEngine::start()` 在末尾提前调用了 `registerService()`；子类 `VoodooI2CNativeEngine::start()` 先调用 `super::start(provider)`，之后才设置 `Logical/Physical Max X/Y` 与 `VoodooInputSupported = true`，且之后不再调用 `registerService()`。若 IOKit 匹配线程在两者之间完成匹配检查，就会因缺少 `VoodooInputSupported` 而永久错过 `VoodooInput`，表现为触摸板无响应。

**改动。** 保持官方原版 `VoodooI2C 2.9.1` 不变，在 `config.plist` 的 `Kernel → Patch` 中加入 4 条针对 `com.alexandred.VoodooI2C` 的等长补丁（`Count = 1`）：

- 在 `VoodooI2CMultitouchEngine::start` 中将提前执行的 `registerService(0)`（`callq *0x5b0(%rax)`）替换为 6 字节 `nop`。
- 将 `VoodooI2CNativeEngine::start` 内两处失败跳转从 `0x7c2e` 改指 `0x7c30`（直接走 epilogue 返回 `false`）。
- 复用 `VoodooI2CNativeEngine::start` 末尾冗余的 `movl $0x0, 0x2f0(%rbx)` 与返回段空间，在 `setProperty("VoodooInputSupported", kOSBooleanTrue)` 之后原地调用 `registerService(0)` 再返回 `true`。

**是否通用。** 适用于存在同样竞态的 `VoodooI2C 2.8` / `2.9.1`（x86_64 RELEASE 构建特征字节一致且不含重定位偏移）。升级到更新版本时需重新核对 `Count = 1`。

### 3.10 系统设置「附近的设备」持续闪烁

**根因。** 本机 AX200 在 `IntelBluetoothFirmware 2.4.0` 下，经典蓝牙搜索 `HCI Inquiry` 会立即返回 `STATUS 1205`（`OI_HCITRANS_IO_ERROR`），`bluetoothd` 立即重试并在 10 秒内循环上万次，导致「附近的设备」列表反复重绘闪烁。

**改动。** 使用 `lshbluesky/IntelBluetoothFirmware` 与 `IntelBTPatcher` **2.5.4**（包含更新后的 AX200 固件、26.5+ LE 补丁与蓝牙 USB 空闲挂起支持），搭配 `BlueToolFixup 2.7.2`，不加载 `IntelBluetoothInjector`。

**是否通用。** 适用于 Tahoe 上用 2.4.0 固件遇到 `STATUS 1205` 闪烁的 AX200 网卡。

### 3.11 保持完整 AMFI：使用 HyperKit 静态补丁替代 `amfi_get_out_of_my_way=0x1`

**根因。** 启用 `amfi_get_out_of_my_way=0x1` 会跳过 AMFI 证书链校验，内核不为进程填充 `codeSigningTeamID`，导致带有 macOS Library Load Constraints 的应用（如 Helium）启动时被 `dyld` 拒绝加载自身动态库并崩溃。本机黑苹果驱动与 UTM（原版 `QEMUHelper.xpc`）均不依赖关闭 AMFI；此前关闭 AMFI 仅是为了让 `RyzenHV.kext` 在运行时修改 `com.docker.hyperkit` 内存代码页。

**改动。**
- `boot-args` 不包含 `amfi_get_out_of_my_way=0x1`，系统保持完整 AMFI。
- 将 `RyzenHV`（当前版本 `0.7.27`）对 `com.docker.hyperkit` 的 5 处分支补丁（`CPUID vendor check`、`verify_gla`、`pidfile`、`vsock connect error`、`vsock accept error`）静态写入磁盘文件 `/Applications/Docker.app/Contents/Resources/bin/com.docker.hyperkit`（原文件保留 `.orig`），随后仅保留 `com.apple.security.hypervisor=true` 做 ad-hoc 重签。
- 重启后 `rhv-info log` 显示 5 处补丁全部为 `already in place`，Docker、UTM 与带 Library Load Constraints 的应用均可正常运行。

**是否通用。** 适用于仅因 RyzenHV + Docker Desktop 需要放宽 AMFI 的机器。更新 Docker Desktop 会覆盖 `com.docker.hyperkit`，届时需重新打静态补丁并重签；若需使用依赖 `DYLD_INSERT_LIBRARIES` 注入的方案（如 Parallels），仍需放宽 AMFI。

### 3.12 60W PD 供电下频率剧烈震荡与 S3 唤醒锁基频：启用 MSR CPPC2

**根因。** 原版 `AMDRyzenCPUPowerManagement 0.7.2` 采用旧式软件 P-State 轮询（固定把 P1 改写成 2557 MHz、锁死 `PSTATE_LIMIT = 1` 永不进 P2，且 2.4–14 秒才降一档）。使用单口 60W PD 充电器时，单核瞬间冲上 4.1 GHz 叠加核显与 2.8K 屏整机触碰 60W 供电上限，触发 EC 反复切断充电并把全核打回 1.6 GHz，表现为插电反而不如电池稳定。此外，5800H（BIOS `GZCN27WW`）在 S3 睡眠唤醒后即便 `CPPC_ENABLE = 1`、`HWCR.CpbDis = 0`，SMU 仍会将睿频锁在基频（3.2 GHz），需要保持约 100 ms 的 `CpbDis 1 → 0` 切换才能重新激活睿频。

**改动。** 替换为自维护版 [HiMetre/SMCAMDProcessor](https://github.com/HiMetre/SMCAMDProcessor)（提交 `f601d58`），并在 `boot-args` 中加入 `-amdcppc` 开启原生 MSR CPPC2 硬件自治调频与非阻塞 S3 唤醒 CPB 复位（2000 ms + 150 ms，避开共享 SMU 核显唤醒时序竞态）；配合 [YogaControl](https://github.com/HiMetre/YogaControl) 将 DYTC 档位与 CPPC2 联动（省电 `EPP=0xC0 / <3.2GHz`、均衡 `EPP=0x40 / <3.6GHz`、性能 `EPP=0x00 / ∞`）。实测 60W PD 均衡档下频率与充电彻底平稳，S3 唤醒后自动恢复完整睿频（均衡稳冲 3.55 GHz、性能 4.0+ GHz）。

**是否通用。** `-amdcppc` 与驱动本身完全通用，适用于所有 `CPUID 0x80000008 EBX[27] = 1` 且 BIOS 开启 CPPC 的 AMD 处理器（桌面与移动端均支持，不支持的机器自动回退原版 Legacy P-State）。

### 3.13 开机后触摸板偶发无中断：`VoodooGPIOAMD` 多设备并发注册与共享 IRQ 竞态

**根因。** 本机 `TPD0`（`I2CB`，GPIO pin 9）与 `SHUB`（`I2CD`，GPIO pin 16）共用同一个 AMD GPIO 控制器 `AMDI0030`（IOAPIC IRQ 7）。原版 `VoodooGPIO 1.1` 的 `VoodooGPIOAMD` 存在三处并发与共享中断缺陷：

- `VoodooGPIOAMD::registerInterrupt()` 全程无锁：先把 pin 加入 `active_pins` 并打印 `IOLog`，之后仅当 `active_pins->getCount() == 1` 时才向父设备注册 `AMDI0030` IRQ 7（`getProvider()->registerInterrupt(0, this, InterruptOccurred, 0)`）。当 `TPD0` 与 `SHUB` 在开机时于两个 IOKit 匹配线程中并发进入 `registerInterrupt()`，双方都会看到 `getCount() == 2` 而同时跳过父中断注册，导致 `TPD0` 与 `SHUB` 双双吃满 12 秒复位超时且整次开机 GPIO 中断计数为 0（触摸板驱动树完整但完全无响应）。
- `active_pins->setObject()` 无锁并发写 `OSArray` 存在数据竞争风险；且 `active_pins` 在 `VoodooGPIOAMD` 中唯一用途就是控制父中断注册/注销时机。
- `VoodooGPIOAMD::disableInterrupt()` 屏蔽单个 pin 后会无条件调用 `getProvider()->disableInterrupt(0)`，在多设备共用 IRQ 7 时可能误关另一路设备的中断。

**改动。** 保持官方原版 `VoodooGPIO.kext 1.1`（随 `VoodooI2C 2.9.1` 附带）不变，在 `config.plist` 的 `Kernel → Patch` 中加入 6 条针对 `org.coolstar.VoodooGPIO` 的等长补丁（`Count = 1`）：

- 在 `VoodooGPIOAMD::start()` 中用 `callq amd_gpio_irq_init` 替换内联清零循环，利用腾出的字节在 `registerService()` 之前单线程调用 `provider->registerInterrupt(0, this, InterruptOccurred, 0)`，确保子设备可见之前父中断已完成注册。
- 在 `VoodooGPIOAMD::registerInterrupt()` 中跳过无锁的 `OSNumber` / `active_pins->setObject()` 与末尾 `getCount() == 1` 父中断注册逻辑，仅写入各自 pin 对应的回调表项。
- 在 `VoodooGPIOAMD::unregisterInterrupt()` 中跳过 `active_pins` 移除与提前注销父中断的逻辑，改为在 `VoodooGPIOAMD::stop()` 中统一调用 `getProvider()->unregisterInterrupt(0)`，保持与 `start()` 对称。
- 在 `VoodooGPIOAMD::disableInterrupt()` 中屏蔽对应 pin 硬件中断位后直接返回 `0`，不再调用 `getProvider()->disableInterrupt(0)` 误关共享 IRQ 7。

**是否通用。** 适用于使用 `VoodooGPIO 1.1`（随 `VoodooI2C 2.9.1` 发布，x86_64 RELEASE 构建特征字节一致且不含重定位偏移）且有多个 I2C/GPIO 设备共用 `AMDI0030` 的 AMD 笔记本。升级 `VoodooI2C`/`VoodooGPIO` 时需重新核对 `Count = 1`。

## 目录

```
./
├── EFI/                         复制到磁盘 EFI 分区根目录
├── PostInstall/
│   ├── SimpleHDA-HAL-1.0.3.pkg  不安装；装上后豆包输入法会自行退出
│   └── DisplayOverride/         内屏名称
├── components.json              下载地址与 SHA-256
└── README.md
```
