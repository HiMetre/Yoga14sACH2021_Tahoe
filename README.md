# Yoga 14s ACH 2021 — macOS Tahoe 26.7 EFI

![关于本机：macOS Tahoe 26.7.2](about-this-mac.jpg)

联想 Yoga 14s ACH 2021（82MS）。Ryzen 7 5800H，Radeon Vega（Cezanne `1002:1638`），Realtek ALC287，Intel AX200。系统盘为内置 Fanxiang。

基于 macOS Tahoe **26.7.1**，已正常升级到 **26.7.3**。

OpenCore **1.0.8 RELEASE**。BIOS 为定制固件 GZCN27WW，因此不支持升级；该固件包含 32 GB 内存支持。本机 32 GB 为硬改内存，原厂为 16 GB。此配置理论上适用于 16 GB 原版。配置文件为 `EFI/OC/config.plist`。

## 1. 当前配置与硬件状态

### 1.1 引导

| 项 | 值 |
| --- | --- |
| OpenCore | 1.0.8 RELEASE（`BOOTx64.efi`、`OpenCore.efi`、`OpenRuntime.efi`、`OpenCanopy.efi`、`ResetNvramEntry.efi`） |
| `HfsPlus.efi` | acidanthera/OcBinaryData |
| `boot-args` | `keepsyms=1 -FIPeriodic -NRedDisplayFix -NRedVideoFix rhv_enable_svm=1 rhv_allow_users=1 rhv_hv=1 itlwm_he=1` |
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

`DisableLinkeditJettison` 供 SimpleHDA 保留运行时符号表，`keepsyms=1` 仍留在引导参数里。`-FIPeriodic` 做 TSC 周期同步。`-NRedDisplayFix -NRedVideoFix` 属于当前这份 NootedRed。`rhv_enable_svm=1` 打开 AMD-V，`rhv_allow_users=1` 允许普通用户使用虚拟化，`rhv_hv=1` 由 RyzenHV 提供 Hypervisor.framework（`com.docker.hyperkit` 的 5 处分支补丁直接打在磁盘二进制并重签，不再关闭全局 AMFI）。`itlwm_he=1` 开启 AirportItlwm-Tahoe 的 Wi-Fi 6（802.11ax / HE）支持。

写入本机 EFI 前填写序列号、MLB、UUID，ROM 填网卡 MAC 的 6 字节。使用 iCloud / iMessage 前，到 [Apple 保修查询](https://checkcoverage.apple.com/) 确认序列号显示“无效”。

### 1.2 硬件状态

状态以 Tahoe 26.7 在本机上的结果为准。

| 硬件 | 状态 | 实现 |
| --- | --- | --- |
| 处理器 | 正常 | AMD_Vanilla PR #215 内核补丁，核心数 `08`；AMDRyzenCPUPowerManagement 0.7.2、SMCAMDProcessor |
| 核显、内屏 | 正常 | NootedRed。Metal 3，显存 2 GB。华星 CSOT `MNE007ZA1-1`，2880×1800，缩放 1440×900 @ 90 Hz，30-bit |
| 视频硬解、硬编 | 正常 | VCN 2，`AMDRadeonVADriver2`。`-NRedVideoFix` 仍在引导参数里。v1.0.0-pre-release.2 已重启核对 `NRedVCNUserDynamicMatched = 1`、`NRedVCNMinOn = 50`、`NRedVP9Applied = 16`；H.264、HEVC（Main / Main 10，最高等级 5.1）在 pre-release.15 上实测可硬解、硬编，v1.0.0-pre-release.2 未改解码队列。AV1、MPEG-2、MPEG-4、JPEG 无硬解 |
| 外接显示 | 正常 | 3840×2160 @ 60 Hz，30-bit。机身 HDMI 在 NootedRed 下识别为 DisplayPort |
| 亮度 | 正常 | BrightnessKeys 1.0.3 |
| 扬声器、麦克风 | 正常 | AppleALC 1.9.8 + SimpleHDA 1.0.3，`layout-id = 13`，普通 IOAudio。HAL 未安装 |
| 外接显示器音频 | 无输出 | 音频设备会建立，链路上没有有效数据。内置扬声器不受影响 |
| 无线 AX200 | 正常，功能受限 | AirportItlwm-Tahoe（`itlwm_he=1`，实测 802.11ax 5 GHz 80 MHz / MCS 11 / 1200 Mbps）。纯 WPA3、强制 PMF、AirDrop 不可用 |
| 蓝牙 | 已加载。2.4.0 固件上经典搜索会失败并让「附近的设备」闪烁，见 3.10 | IntelBluetoothFirmware / IntelBTPatcher 2.5.4 + BlueToolFixup 2.7.2 |
| 触摸板 | 正常 | VoodooI2C 2.9.1（VoodooGPIO、VoodooI2CServices、VoodooInput 1.1.6、VoodooI2CHID）。经 `Kernel → Patch` 修复 `registerService()` 竞态，见 3.9 |
| 键盘 | 正常 | VoodooPS2Controller 2.3.7。OpenCanopy 超时 3 秒，固件菜单只接受 USB 键盘 |
| Fn+Q 性能模式 | 正常 | YogaSMC 转发 VPC 事件，YogaControl 接收 |
| 键盘背光 | 仅硬件键 | Fn+空格。YogaSMC 报告本机不支持软件切换 |
| 电池读数 | 正常 | 原生 `_BIF` / `_BST` + ECEnabler 1.0.6 + SMCBatteryManager |
| 性能模式功耗 | 正常 | DYTC rev 5。短时满载：安静约 12 W / 1.5 GHz，均衡约 24 W / 2.7 GHz，性能约 40 W / 3.7 GHz。机身热透后性能模式持续约 32–36 W / 2.4–2.7 GHz（约 86 °C）。封装功耗含核显 |
| USB | 正常 | XHC0 / XHC1 原生枚举，未使用 USBMap |
| 摄像头 | 正常 | 系统自带 USB 视频 |
| 睡眠 | 内存睡眠 | `hibernatemode 0`。扩展坞保持插入时，`SSDT-XHCW` 去掉 `XHC0`/`XHC1`/`GP17` 的 `_PRW`，并在 `_PTS` 里清掉 PME，见 3.8 |
| 内置 NVMe | 正常 | Fanxiang。顺序读约 3600 MB/s，写约 2600 MB/s，见 3.5 |
| Docker / UTM | 正常 | RyzenHV 0.7.8，原生模式 `rhv_hv=1`（`com.docker.hyperkit` 采用磁盘静态补丁，不再关闭全局 AMFI，见 3.11） |
| 有线网 | 无此硬件 | `NullEthernet` 与 `SSDT-RMNE` 关闭，AX200 作为 `en0` |

重启前先拔扩展坞，系统把无线登记为 `en0`；之后再插入，扩展坞排在 `en0` 后面。

### 1.3 加载项

ACPI 正在加载：`SSDT-XOSI`、`SSDT-ALS0`、`SSDT-EC`、`SSDT-PLUG-ALT`、`SSDT-PNLF`（`GP17.VGA`）、`SSDT-USBX`、`SSDT-XHCW`。`SSDT-RMNE` 不加载。

DeviceProperties：`PciRoot(0x1)/Pci(0x8,0x1)/Pci(0x0,0x6)` 的 `layout-id = 13`，`Pci(0x0,0x5)` 的 `external-audio`。`\_SB.PCI0` 的 `_UID` 为 1，所以路径是 `PciRoot(0x1)`。日志和 Windows 里的 `PciRoot(0x0)` 是固件编号，不能写入 DeviceProperties。内置盘插槽 `PciRoot(0x1)/Pci(0x2,0x4)/Pci(0x0,0x0)` 上无注入属性。

启用的 kext，顺序同 `Kernel → Add`：

Lilu 1.7.2、VirtualSMC / SMCBatteryManager / SMCLightSensor 1.3.8、ForgedInvariant 1.5.0、ECEnabler 1.0.6、AppleMCEReporterDisabler、AMDRyzenCPUPowerManagement 0.7.2、SMCAMDProcessor、NootedRed 1.0.0-pre-release.2、NVMeFix 1.1.3、RestrictEvents 1.1.6、VoodooPS2 2.3.7、VoodooI2C 2.9.1（VoodooGPIO、VoodooI2CServices、VoodooInput 1.1.6）、VoodooI2CHID、BrightnessKeys 1.0.3、AppleALC 1.9.8、SimpleHDA 1.0.3、YogaSMC 1.5.3、IntelBluetoothFirmware 2.5.4、IntelBTPatcher 2.5.4、BlueToolFixup 2.7.2、AirportItlwm-Tahoe、RyzenHV。

SimpleHDA 与 AirportItlwm-Tahoe 限定 Darwin 25.x。SimpleHDA 位于 Lilu、AppleALC 之后。

关闭，文件仍在目录中：

| kext | 原因 |
| --- | --- |
| USBMap | 每个控制器端口少于 15 个。开启后安装阶段停在 `Waiting on boot-uuid-media` |
| FeatureUnlock 1.1.8 | `MaxKernel` 为 24.99.99，Tahoe 不加载 |
| NullEthernet | 本机无网口。虚拟网卡会占掉 `en0` |

系统侧（不在 EFI 内，重装后需重做）：

- 内屏名称：把 `PostInstall/DisplayOverride/` 复制到 `/Library/Displays/Contents/Resources/Overrides/`。名称 `Yoga 14s 2.8K (CSOT MNE007ZA1-1)`。EDID 三原色和白点与 sRGB 一致，颜色描述用默认或 sRGB IEC61966-2.1。
- 电源：`pmset -a` 为 `powernap 0`、`tcpkeepalive 0`、`proximitywake 0`、`standby 0`、`hibernatemode 0`，交流电源 `womp 0`。睡眠期间“查找我的 Mac”不可用。
- 性能模式面板：[YogaControl](https://github.com/HiMetre/YogaControl)，安装于 `/Applications/YogaControl.app`。原版 YogaSMCNC 与偏好面板已卸载。
- `PostInstall/SimpleHDA-HAL-1.0.3.pkg` 不安装。声卡引擎的 `IOAudioEngineCoreAudioPlugIn` 指向这个插件时，豆包输入法会自己退出。声音走普通 IOAudio。

检查：

```sh
ioreg -lw0 -r -n IGPU | grep -E 'NRed(DisplayFixEnabled|MetalTopologyApplied|OpenGLEnabled|OpenGLTopologyApplied|RBPlusABIState|VCNUserDynamicMatched|VCNMinOn|VP9Applied)'
kextstat | grep -E 'AppleALC|SimpleHDA|AppleHDA|AirportItlwm|IntelBluetooth|BlueToolFixup'
sysctl machdep.tsc
ioreg -rn IdeaVPC -d1
```

## 2. 第三方显卡与网卡

核显和无线不是本机编写的驱动。版本、构建和校验写在 `components.json`。

### 2.1 核显

| 项 | 值 |
| --- | --- |
| 硬件 | AMD Radeon Graphics，Cezanne `1002:1638` |
| 驱动 | NootedRed |
| 版本 | 1.0.0-pre-release.2，RELEASE |
| 发布 | [steve12311/NootedRed v1.0.0-pre-release.2](https://github.com/steve12311/NootedRed/releases/tag/v1.0.0-pre-release.2) |
| 选用原因 | steve12311 的 Cezanne 构建，这次装的是 v1.0.0-pre-release.2 的 RELEASE 包。VCN 最短开启来自 0.9.0，在 Ryzen 5 5600U、Tahoe 26.7.3 上测过。同平台可参考 [Kingtous/thinkbook14p-Gen2-ACH-hackintosh](https://github.com/Kingtous/thinkbook14p-Gen2-ACH-hackintosh) |
| 本机参数 | `boot-args` 含 `-NRedDisplayFix -NRedVideoFix` |
| 本机识别 | AMD Radeon RX Renoir Graphics，`1002:1638`，修订 `0x00c5`，ROM `113-CEZANNE-017`，PCIe x16 |
| 本机显示 | 内屏 2880×1800 @ 90 Hz，30-bit。外接 3840×2160 @ 60 Hz，30-bit。Metal 3 |
| 补丁属性 | v1.0.0-pre-release.2 在本机 Tahoe 26.7.3 上实测：`NRedDisplayFixEnabled = 1`、`NRedMetalTopologyApplied = 1`、`NRedOpenGLEnabled = 1`、`NRedOpenGLTopologyApplied = 1`、`NRedRBPlusABIState = 4`、`NRedVCNUserDynamicMatched = 1`、`NRedVCNMinOn = 50`、`NRedVCNMinOnDelays = 16`、`NRedVP9Applied = 16` |
| 硬解 | VCN 2，驱动 `AMDRadeonVADriver2`。`-NRedVideoFix` 启用 H.264、HEVC、VP9 Profile 0/2，以及 0.9.0 已有的队列排空和 50 ms 最短开启。H.264、HEVC 硬解和硬编的画面实测来自 pre-release.15：HEVC 为 Main / Main 10，最高等级 5.1，传统 VDA 可创建；v1.0.0-pre-release.2 未改这条路径。AV1、MPEG-2、MPEG-4、JPEG 系统不提供硬解 |

v1.0.0-pre-release.2 的 RELEASE 包。引导参数仍是 `-NRedDisplayFix -NRedVideoFix`。这一版在未写 `NRedECFix` 时默认自动选择 AMD 或 EC 背光。本机亮度原先由 BrightnessKeys 提供。外接音频无输出是这份 NootedRed 在 Renoir 上的限制，`external-audio` 已经注入。

### 2.2 无线与蓝牙

AX200 是组合卡。无线和蓝牙来自两个项目。

| 项 | 无线 | 蓝牙 |
| --- | --- | --- |
| 驱动 | AirportItlwm-Tahoe | IntelBluetoothFirmware、IntelBTPatcher、BlueToolFixup |
| 版本 | 2.4.0-alpha，提交 `7204c69` | 2.5.4；BlueToolFixup 2.7.2 |
| 发布 | [laobamac/itlwm](https://github.com/laobamac/itlwm) | [lshbluesky/IntelBluetoothFirmware 2.5.4](https://github.com/lshbluesky/IntelBluetoothFirmware/releases/tag/v2.5.4)、[acidanthera/BrcmPatchRAM 2.7.2](https://github.com/acidanthera/BrcmPatchRAM) |
| 界面 | 原生 Wi-Fi | 系统蓝牙栈 |
| 内核范围 | Darwin 25.x | Tahoe 26 |

不加载 `IntelBluetoothInjector`。Wi-Fi 6（HE）已通过 `itlwm_he=1` 开启，见 3.4。蓝牙版本更换的原因见 3.10。

### 2.3 其余第三方组件

| 组件 | 版本 | 来源 |
| --- | --- | --- |
| OpenCorePkg | 1.0.8 | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) |
| Lilu / VirtualSMC / AppleALC / RestrictEvents | 1.7.2 / 1.3.8 / 1.9.8 / 1.1.6 | acidanthera |
| NVMeFix / FeatureUnlock / VoodooPS2 / BrightnessKeys | 1.1.3 / 1.1.8 / 2.3.7 / 1.0.3 | acidanthera |
| ECEnabler | 1.0.6 | [averycblack/ECEnabler](https://github.com/averycblack/ECEnabler) |
| ForgedInvariant | 1.5.0 | [ChefKissInc/ForgedInvariant](https://github.com/ChefKissInc/ForgedInvariant) |
| SimpleHDA | 1.0.3 | [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) |
| VoodooI2C / VoodooI2CHID | 2.9.1 | [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) |
| RyzenHV | 0.7.8 | AMD-V 上的 Hypervisor.framework。本机 Docker、UTM 正常 |
| YogaSMC | 1.5.3 | [zhen-zen/YogaSMC](https://github.com/zhen-zen/YogaSMC) |
| AMD 内核补丁 | PR #215 @ `a174cca` | [AMD-OSX/AMD_Vanilla#215](https://github.com/AMD-OSX/AMD_Vanilla/pull/215) |
| HfsPlus.efi | OcBinaryData master | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData) |

14 个 Release 包（含 NootedRed v1.0.0-pre-release.2）的 SHA-256 与 GitHub release asset digest 一致。VoodooPS2 2.3.7、VoodooI2C 2.9.1、BrightnessKeys 1.0.3 的发布页没有摘要，`components.json` 中为本地计算值。

## 3. 本机改动

每条写根因、改动，以及能否用到别的机器。

### 3.1 无 MAT 固件写 NVRAM：`EnableWriteUnprotector`

**根因。** 定制固件 `GZCN27WW`（Phoenix SCT）没有提供 `EFI_MEMORY_ATTRIBUTES_TABLE`（`MAT support is 0`）。固件运行时驱动的整块镜像（含数据页）都被标成 `EfiRuntimeServicesCode`，而 XNU `efi_init`（`osfmk/i386/AT386/model_dep.c`）把这类区域一律映射成只读可执行（RX）。若按现代 MAT 平台模板关闭 `EnableWriteUnprotector`、开启 `RebuildAppleMemoryMap` / `SyncRuntimePermissions`，固件写 NVRAM 时修改自己的数据页会触发写只读页，导致整机冻结。NVRAM 介质本身正常。

**改动。** 使用 OpenCore 标准无 MAT 组合：`Booter → Quirks` 保持 `EnableWriteUnprotector = true`、`RebuildAppleMemoryMap = false`、`SyncRuntimePermissions = false`，配合 `OpenRuntime.efi` 在调用 `SetVariable` 等运行时服务期间临时清零 `CR0.WP`。早期曾额外打过一条将 `efi_init` 改为 RWX 映射的 `Kernel → Patch`，已实测移除该补丁后原生 NVRAM 写入、`IONVRAM-FORCESYNCNOW-PROPERTY` 强制落盘与重启持久化均正常，现已彻底删除，不再破坏 `EfiRuntimeServicesCode` 的 W^X，也不再依赖内核特征字节。

**是否通用。** 适用于所有 `MAT support is 0` 的无 MAT 固件（OpenCore 官方标准方案）。有 MAT（`MAT support is 1`）的机器应改用 `EnableWriteUnprotector = false`、`RebuildAppleMemoryMap = true`、`SyncRuntimePermissions = true`。

### 3.2 拔出罗技 USB 接收器后内核 panic

**根因。** `VoodooI2CHID` 的 Multitouch、Precision Touchpad、Stylus、Touchscreen 匹配项不限总线。USB 上带触摸用途页（Usage Page `0x0D`）的接口被认成触摸设备，`VoodooInput` 再包一层模拟触控板。接收器拔出时，该 HID 设备在 `IOHIDDevice::didTerminate` 空指针 panic。内置触摸板在 I2C 上，不依赖 USB 匹配。

**改动。** 本机这份 `VoodooI2CHID.kext`（来自 VoodooI2C 2.9.1）的上述四个 personality 均增加 `IOPropertyMatch` / `Transport = I2C`。Generic Mouse 原先已限定 I2C。替换成上游整包后会丢掉这四处匹配限制，需重新补回。

**是否通用。** 使用未限制总线的 VoodooI2CHID，且 USB 上有触摸描述符的机器会遇到同一故障。这不是接收器固件的缺陷。

### 3.3 启动黑屏：AMD 各核 TSC 不对齐

**根因。** 各核 TSC 不一致。macOS 要求各核时间戳同步，本机固件不保证。调度停在用户态，停在 `IOConsoleUsers` 附近，不 panic，也不再读写磁盘。打开 NootedRed 时表现为黑屏，是显示被接管之后的结果。`AmdTscSync` 不能用于这份核显驱动；NootedRed 只认可 ForgedInvariant（[ChefKissInc/NootedRed#270](https://github.com/ChefKissInc/NootedRed/issues/270)）。Tahoe 26.4 及以上，非单调时间还会在 `thread_invoke` / `thread_dispatch` 中 panic。

**改动。** 使用 ForgedInvariant 1.5.0，紧跟 Lilu 与 VirtualSMC，`boot-args` 含 `-FIPeriodic`。不与 AmdTscSync、VoodooTSCSync、CpuTscSync 同时启用。另加 [AMD_Vanilla PR #215](https://github.com/AMD-OSX/AMD_Vanilla/pull/215)（`a174cca`）里 Darwin 25.4.0–25.99.99 的 laobamac 时间补丁。26.7 是 Darwin 25.7，需要这一组。该 PR 尚未进入 master。

**是否通用。** ForgedInvariant 替代 AmdTscSync，以及 PR #215 的 26.4 以上时间补丁，适用于同期 AMD 系统。

### 3.4 开启 Wi-Fi 6（`itlwm_he=1`）

**背景。** 早期在 `738d4c6` 上开启 HE 时曾遇到过一次登录界面无画面（指针可用、无内核 panic），当时误判为 HE 导致而关闭。换到 `7204c69` 后单独验证，登录界面正常，未再复现黑屏。

**改动。** 在 `boot-args` 中加入 `itlwm_he=1`（驱动内通过 `PE_parse_boot_argn("itlwm_he", &val, 4) && val == 1` 判断）。实测 AX200 正常协商至 `802.11ax`、5 GHz 80 MHz、`MCS 11`、`1200 Mbps`。纯 WPA3、强制 PMF 和 AirDrop 仍不支持。

**是否通用。** 适用于使用 `laobamac/itlwm` Tahoe 构建且网卡支持 802.11ax（如 AX200）的机器。

### 3.5 内置 NVMe

**现状。** GPP6 上的 Fanxiang 作系统盘。顺序读约 3600 MB/s，写约 2600 MB/s。这条插槽是 PCIe 3.0 x4（8.0 GT/s），有效载荷上限约 3.94 GB/s。读速顶到这条上限，写速由颗粒决定。

**改动。** 该插槽不注入 `built-in`、`class-code`、`ps-max-latency-us`。NVMeFix 1.1.3 开启。

**是否通用。** 只针对本机 GPP6 与当前 BIOS。

### 3.6 Tahoe 移除 AppleHDA 后没有声音

**根因。** Tahoe 删除了系统中的 AppleHDA，AppleALC 的布局无法单独出声。

**改动。** AppleALC 1.9.8 之后加载 SimpleHDA 1.0.3（Darwin 25.x）。SimpleHDA 经 OpenCore 注入 AppleHDA，符号表由 `DisableLinkeditJettison` 保留。ALC287 使用 `layout-id = 13`（`PciRoot(0x1)/Pci(0x8,0x1)/Pci(0x0,0x6)`）。不安装 HAL。引擎属性指向该插件时豆包输入法会自己退出，所以声音保持普通 IOAudio。

**是否通用。** AppleALC 加 SimpleHDA 可用于 Tahoe 上恢复 AppleHDA 布局。`layout-id = 13` 只对应本机 ALC287。这个插件属性让豆包退出，不限于这台机器。

### 3.7 其余差异

| 项 | 根因 | 改动 | 是否通用 |
| --- | --- | --- | --- |
| USBMap | XHC0/XHC1 端口都少于 15 个，不需要映射。启用后停在 `Waiting on boot-uuid-media` | 关闭。personality 的 `model` 已是 `MacBookPro16,2` | 端口少于 15 个的控制器可以不映射 |
| 机型 | `MacBookPro16,3` 不在 Tahoe 支持列表 | `MacBookPro16,2` | 支持列表是通用约束 |
| ACPI | DSDT 的 EC 在 `\_SB.PCI0.LPC0.EC0`，没有 `LPCB`、`H_EC`、`HKEY`，也没有 `_BIX` | 不加载 `SSDT-BATS`、`SSDT-THINK`、`SSDT-ECRW`、`SSDT-RCSM`、`SSDT-YVPC`、`SSDT-PS2FN`、`SSDT-HPET`、`SSDT-PNLF1`，以及对应重命名和 IRQ 补丁。电池使用原生 `_BIF` / `_BST` | 只适用于这份 DSDT |
| `npci=0x2000` | 该参数禁止 64 位 PCI 窗口。核显与 XHC 在 `GP17`（00:08.1）下、地址在 4 GB 以上 | 删除 | 4 GB 以上的核显或 USB 控制器都应去掉 |
| 虚拟网卡 | 本机没有网口。虚拟网卡地址与 AX200 相同时接口不起 | 关闭 `NullEthernet.kext` 与 `SSDT-RMNE`，AX200 作为 `en0` | 无内置网口、且无线应作为 `en0` 的机器同样适用 |

### 3.8 扩展坞把合盖睡眠反复唤醒，随后整机冻结

**根因。** 扩展坞挂在 `GP17` 下的 `XHC0`、`XHC1`。桥和两颗控制器的唤醒 GPE 都是 25（`0x19`），盖子不用这个 GPE。2026-11-03 20:58 合盖后连续睡了 96 分钟，22:34 由电源键唤醒。22:39 再次合盖，7 秒后被 `XHC0 / XHC1` 暗唤醒，之后大约每 4 分钟一次，到 03:39 共 62 次都回到了系统。03:40 进入下一次睡眠，03:44 的唤醒没有回到 `powerd`。08:00 强制重启，没有内核恐慌。`hibernatemode` 为 0。

`SSDT-GPRW` 只改了 `GPRW(0x19)` 的睡眠级别。改完之后唤醒原因里不再有 `GP17`，`XHC0`/`XHC1` 仍在：正常唤醒后 `AppleUSBXHCIPCI` 会重新打开这两颗控制器的 PME。两颗控制器的 `acpi-pmcap-offset` 都是 80，PME Enable / PME Status 在配置空间 `0x54`。反复暗唤醒后，某一次恢复停住；2026-11-01 那次停在 `VoodooI2CHIDDevice` 等待 `XHC1`。

**改动。** 去掉 `SSDT-GPRW` 和 `GPRW`→`XPRW`。加载 `SSDT-XHCW.aml`。`ACPI → Patch` 都作用在 DSDT 上：

- `_PTS`→`ZPTS`：Find `5F 50 54 53 01`，Replace `5A 50 54 53 01`，`Count = 1`。新的 `_PTS` 先调用 `ZPTS`，再把 `GP17`、`XHC0`、`XHC1` 的 PME Enable 清 0、PME Status 写 1。
- 方法体为 `Return (GPRW (0x19, 0x03))` 或 `0x04` 的 `_PRW`→`XPRW`，`Count = 0`。这是 `XHC0`/`XHC1`。
- `GP17` 里 `If (WKPM)` 再 `Return (GPRW (0x19, 0x03))` 或 `0x04` 的 `_PRW`→`XPRW`，各 `Count = 1`。

GPE `0x19` 因此不会被武装。扩展坞可以保持插入。交流电源仍是 `womp 0`。开盖和电源键不走这两颗控制器。

**是否通用。** 只适用于 `\_SB.PCI0.GP17.XHC0` / `XHC1`，且电源管理能力在配置空间偏移 80 的机器。`_PTS` 的方法标志不是 `01`，或 `_PRW` 字节对不上时，OpenCore 日志里对应 Count 为 0，那一条没有生效。`0x03` 与 `0x04` 两条里只有实际存在的那条 Count 大于 0。

### 3.9 重启后触摸板偶发失灵：`VoodooI2CNativeEngine` 的 `registerService()` 竞态

**现象。** I2C 触摸板设备、`VoodooI2C`、`VoodooI2CHID` 都在，`VoodooI2CPrecisionTouchpadHIDEventDriver` 正常打开了设备，`VoodooI2CNativeEngine` 在 IORegistry 里也已标出 `VoodooInputSupported = Yes`，但 `VoodooInput` 未挂上，没有 `VoodooInputSimulatorDevice` / `AppleMultitouchDevice`，触摸板无响应。重启一次往往恢复。

**根因。** `VoodooI2C`（2.8、2.9.1 及上游 master 均存在）中，父类 `VoodooI2CMultitouchEngine::start()` 在末尾直接调用了 `registerService()`；子类 `VoodooI2CNativeEngine::start()` 先调用 `super::start(provider)`，之后才依次设置 `Logical Max X/Y`、`Physical Max X/Y` 与 `VoodooInputSupported = true`，且之后不再调用 `registerService()`。在多核 CPU 上，如果 IOKit 后台匹配线程在 `registerService()` 与写入 `VoodooInputSupported` 之间的几微秒内完成匹配检查，就会因缺少 `VoodooInputSupported` 而永久错过 `VoodooInput`。此前仅靠把 `VoodooInput` 加进 `VoodooI2C` 的 `OSBundleLibraries` 强制预加载，无法消除该竞态。

**改动。** 升级至官方 `VoodooI2C 2.9.1`（移除 `OSBundleLibraries` 改动，保持原版 `VoodooI2C.kext` 二进制不变），在 `config.plist` 的 `Kernel → Patch` 中加入 4 条针对 `com.alexandred.VoodooI2C` 的等长补丁（`Count = 1`）：

- 在 `VoodooI2CMultitouchEngine::start` 中将提前执行的 `registerService(0)`（`callq *0x5b0(%rax)`）替换为 6 字节 `nop`。
- 将 `VoodooI2CNativeEngine::start` 内两处失败跳转从 `0x7c2e` 改指 `0x7c30`（跳转时 `%al` / `%rax` 已为 0，直接走 epilogue 返回 `false`）。
- 复用 `VoodooI2CNativeEngine::start` 末尾冗余的 `movl $0x0, 0x2f0(%rbx)`（构造函数已清零）与返回段空间，在 `setProperty("VoodooInputSupported", kOSBooleanTrue)` 之后原地调用 `registerService(0)` 再返回 `true`。

**是否通用。** 适用于存在同样竞态的 `VoodooI2C 2.8` / `2.9.1`（x86_64 RELEASE 构建的这 4 组特征字节完全一致，且不含重定位偏移）。升级到更新构建时需重新核对 `Count = 1`。

### 3.10 系统设置「附近的设备」疯狂闪烁

**根因。** 打开这一页会发起连续的经典蓝牙搜索。本机 AX200 在 IntelBluetoothFirmware 2.4.0 下，搜索命令 `HCI Inquiry` 立刻以传输错误 `STATUS 1205`（`OI_HCITRANS_IO_ERROR`）失败。`bluetoothd` 把失败当成搜索结束，因为会话仍要求连续搜索，马上再搜一次。2026-11-04 22:01 大约 10 秒内重复了 18720 次，设置页每次开始和结束都重画列表。控制器本身保持开启，读地址等短命令正常。BlueToolFixup 2.7.2 和两条蓝牙 NVRAM 已经就位，不是缺这两项。

**改动。** `IntelBluetoothFirmware.kext` 与 `IntelBTPatcher.kext` 换为 lshbluesky 2.5.4。其中包含 2.5.1 更新过的 AX200 固件、26.5 之后的 LE 补丁，以及 2.5.4 新增的蓝牙 USB 空闲挂起支持。不加入 `IntelBluetoothInjector.kext`。无线仍用现有的 AirportItlwm-Tahoe。

**是否通用。** 适用于 Tahoe 上用官方 2.4.0 蓝牙固件、经典搜索报 1205 的 AX200。需要重启后新固件才会上传。重启后若固件版本仍是 `v256 c256`，说明启动分区里的 kext 没有换上。

### 3.11 去掉 `amfi_get_out_of_my_way=0x1`：恢复 AMFI 并改用 HyperKit 静态补丁

**现象。** 启用 `amfi_get_out_of_my_way=0x1` 后，带有 macOS Library Load Constraints 的应用（如 Helium 0.22.7.1 / 0.23.1.1 的 `Helium Helper (Aperitif)`）启动时被 `dyld` 拒绝加载自身动态库（`Library violates process' library load contraint`）并立即崩溃退出。

**根因。** `amfi_get_out_of_my_way=0x1` 会跳过 AMFI 对证书链的校验，内核不为运行中的进程填充 `codeSigningTeamID`（崩溃日志中为空字符串），导致依赖 Team ID 校验的 Library Load Constraint 比对必然失败。本机所有黑苹果驱动与 UTM（原版 `QEMUHelper.xpc` 直接调用 `Hypervisor.framework`）均不依赖关闭 AMFI；此前加入该参数仅是为了让 `RyzenHV.kext` 在运行时修改 `com.docker.hyperkit` 内存代码页而不被 AMFI 终止。

**改动。**
- 从 `config.plist` 的 `boot-args` 中移除 `amfi_get_out_of_my_way=0x1`，恢复系统正常 AMFI。
- 将 `RyzenHV.kext`（0.7.8）原本对 `com.docker.hyperkit` 进行的 5 处运行时分支补丁（`CPUID vendor check`、`verify_gla`、`pidfile`、`vsock connect error`、`vsock accept error`）静态写入磁盘文件 `/Applications/Docker.app/Contents/Resources/bin/com.docker.hyperkit`（原文件留作 `.orig`），随后仅保留 `com.apple.security.hypervisor=true` 做 ad-hoc 重签。
- 重启后实测：`rhv-info log` 显示 5 处补丁全部为 `already in place`（内核不再写入进程代码页），Docker 与 UTM 均正常，未改签名的原版 Helium 也可直接通过 Library Load Constraint 检查并正常启动。

**是否通用。** 适用于仅因 RyzenHV + Docker Desktop 而开启 `amfi_get_out_of_my_way=0x1` 的机器。更新 Docker Desktop 会覆盖 `com.docker.hyperkit`，届时需重新打静态补丁并重签；若还需使用 Parallels 等依赖 `DYLD_INSERT_LIBRARIES` 注入的方案，则仍需放宽 AMFI。

## 目录

```
./
├── EFI/                         复制到磁盘 EFI 分区根目录
├── PostInstall/
│   ├── SimpleHDA-HAL-1.0.3.pkg  不安装；装上后豆包输入法自毁并反复拉起
│   └── DisplayOverride/         内屏名称
├── components.json              下载地址与 SHA-256
└── README.md
```
