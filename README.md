<p align="center">
  <img src="./docs/assets/mechrevo-studio-collaboration.png" alt="谢清宇工作室与机械革命合作视觉：机械革命极光 X 2025 OpenCore EFI" width="100%">
</p>

<h1 align="center">机械革命 极光 X 2025 · OpenCore EFI</h1>

<p align="center">
  谢清宇工作室 × MECHREVO<br>
  面向 <strong>Mechrevo Aurora X 2025</strong> 的 macOS Sequoia 社区适配配置
</p>

<p align="center">
  <img alt="macOS 15.8.1" src="https://img.shields.io/badge/macOS-15.8.1-111827?style=for-the-badge&logo=apple&logoColor=white">
  <img alt="OpenCore" src="https://img.shields.io/badge/OpenCore-1.0.8-3b82f6?style=for-the-badge">
  <img alt="1401 Ready" src="https://img.shields.io/badge/1401-驱动可用-10b981?style=for-the-badge">
  <img alt="2560 x 1600" src="https://img.shields.io/badge/2560%C3%971600-180%20Hz-06b6d4?style=for-the-badge">
  <img alt="GPL 3.0" src="https://img.shields.io/badge/License-GPL--3.0-f59e0b?style=for-the-badge">
</p>

> [!WARNING]
> 这不是通用黑苹果 EFI。当前配置只针对 **机械革命极光 X 2025** 或硬件组合高度接近的机器。
> 系统可启动，键盘、显示、NVIDIA 图形栈、网络、蓝牙、音频、电池、USB 和摄像头可用；
> **内置 I2C 触控板仍未驱动**。覆盖现有 EFI 前必须完整备份。

---

## 项目速览

| 项目 | 当前状态 |
| --- | --- |
| 适配机型 | 机械革命 极光 X 2025 / Mechrevo Aurora X 2025 |
| 图形方案 | NullMoth NVIDIA 系统侧驱动 + 1401 引导配置 |
| 核心显示 | 2560 × 1600，180 Hz，HiDPI |
| 当前系统 | macOS Sequoia 15.8.1 / 24H32 |
| 引导环境 | OpenCore `DBG-109-2026-10-17`，`config.plist` 已通过 `ocvalidate` |
| 公开范围 | 已脱敏 EFI、配置、主题、组件说明和公开校验文件 |
| 已知缺口 | I2C 触控板只识别控制器与 `TPAD` 节点，没有生成可用 HID 设备 |
| 验证日期 | 2026-10-20 |

这是一个面向真实硬件调试的社区适配项目。合作视觉用于说明项目来源与适配对象，
**不代表机械革命官方提供或认可黑苹果支持**。

## 硬件配置

| 部件 | 本机配置 |
| --- | --- |
| CPU | Intel Core i7-13700HX，16 核 24 线程 |
| 独立显卡 | NVIDIA GeForce RTX 5060 Laptop GPU，8 GB |
| 内存 | 16 GB |
| 内置屏幕 | 2560 × 1600，180 Hz |
| 硬盘 | KINGSTON OM8TAP41024K1-A00，1 TB NVMe |
| 无线网卡 | Intel Wi-Fi 6 AX201 |
| 有线网卡 | Realtek RTL8125B 2.5 GbE |
| 声卡 | Conexant，使用 `VoodooHDA_BL.kext` |
| SMBIOS 机型 | `MacBookPro16,2` |
| Boot-Args 核心项 | `nvfb=1`、`nvaccel=1`、`nvfbheads=4`、`gfxrst=4`、`nvrmacpibl=1` |

## 1401 在本项目中的实际效果

当前 EFI 的关键作用不是把 NVIDIA 驱动“塞进 EFI”，而是为 macOS 系统卷中的
NullMoth 图形栈提供正确的 OpenCore 环境：开启帧缓冲和加速器、启用 4 个显示头，
关闭 Secure Boot 校验，并把 `IONDRVSupport` 排除，避免固件帧缓冲抢占
`NVRMFB` 的显示索引。

仓库现有信息能够确认以下结果：

- OpenCore 可以正常引导 macOS；
- 内置屏幕以 2560 × 1600、180 Hz、HiDPI 工作；
- NullMoth NVIDIA 系统侧内核扩展可加载，Metal 图形路径可用；
- Wi-Fi、蓝牙、2.5 GbE 有线网络、扬声器、麦克风、键盘、电池、USB 和摄像头可用；
- 两套 `NullMothSafe.efi` 恢复入口已启用，可仅跳过一次或在下一次启动移除驱动；
- 触控板仍未完成，不能把“控制器被识别”描述为“触控板可用”。

<p align="center">
  <img src="./docs/assets/1401-performance-signals.svg" alt="1401 驱动性能与能力图谱" width="100%">
</p>

### 性能图谱的证据边界

当前仓库没有附带 FPS、游戏帧率、拷帧耗时或本机 GPU 跑分的原始日志。
因此本 README 不编造本机性能数字，而是把内容拆成两类：

1. **本机可核验状态**：由当前 `config.plist`、硬件清单和既有验证记录直接确认；
2. **上游公开改进**：仅引用 NullMoth 变更记录中明确写出的量化变化，并显著标注
   “版本说明，非本机跑分”。

| 公开量化项 | 变化 | 来源口径 |
| --- | ---: | --- |
| Core Animation 着色器变体翻译 | 1.60 秒 → 0.48 秒 | NullMoth 2.9 变更记录 |
| VFX 计算内核编译 | 249 / 312 → 312 / 312 | NullMoth 3.1 变更记录 |
| 桌面窗口复制 | 最高 35× | NullMoth 2.9 变更记录 |
| 高刷新率 HiDPI | 保留 180 Hz 模式 | NullMoth 2.9 变更记录与本机验证 |

> 这三组上游数字用于说明 1401 图形栈的优化方向，不是在这台极光 X 2025 上重新跑出的
> 同条件基准。后续补充本机数据时，应同时记录驱动版本、macOS 构建号、分辨率、
> 缩放模式、电源模式和测试程序，才能做可复现比较。

## 本机功能覆盖

<p align="center">
  <img src="./docs/assets/efi-status-matrix.svg" alt="极光 X 2025 macOS 功能覆盖矩阵" width="100%">
</p>

| 模块 | 状态 | 实现 / 说明 |
| --- | :---: | --- |
| 启动 | 可用 | OpenCore 正常进入 macOS |
| 内置显示 | 可用 | 2560 × 1600，180 Hz，HiDPI |
| NVIDIA 图形 | 可用 | NullMoth 系统侧帧缓冲与加速器 |
| Wi-Fi | 可用 | `AirportItlwm_Sequoia.kext` 2.4.0 |
| 蓝牙 | 可用 | `IntelBluetoothFirmware.kext` 2.5.0 + `BlueToolFixup.kext` |
| 有线网络 | 可用 | `RTL812xLucy.kext` 1.1.100 |
| 音频 | 可用 | `VoodooHDA_BL.kext` 3.7.0 |
| 键盘 | 可用 | `VoodooPS2Controller.kext` 2.3.8 |
| 电池 | 可用 | `SMCBatteryManager.kext` |
| USB | 可用 | `USBToolBox.kext` + `UTBDefault.kext` |
| 摄像头 | 可用 | 内置 UVC 摄像头可识别 |
| 启动界面 | 已配置 | OpenCanopy 工作室主题 |
| 内置触控板 | 未完成 | 识别到 `PciRoot(0x0)/Pci(0x15,0x0)`，ACPI 节点为 `_SB.PC00.I2C0.TPAD`，`GPI0 / INTC1085` 存在，但未生成可用 HID 设备 |

## 1401 图形链路

<p align="center">
  <img src="./docs/assets/1401-pipeline.svg" alt="1401 Metal、NVK、NVRM 与显示链路" width="100%">
</p>

当前链路可以概括为：

```text
Metal / WindowServer / Core ML
              │
              ▼
     NVMTLDriver.bundle
       Apple AIR → SPIR-V
              │
              ▼
         NVK + NAK
              │
              ▼
          NVRM.kext
              │
              ▼
    NVIDIA RTX 5060 Laptop GPU
```

显示路径由 `NVRMFB.kext`、`NVAccel.kext` 和 `NVRMAGDC.kext` 配合完成。
这些组件安装在 macOS 系统卷，**不属于 EFI**。

## OpenCore 配置核对

当前 `config.plist` 中与本项目直接相关的值如下：

| 配置项 | 当前值 | 作用 |
| --- | --- | --- |
| `nvfb` | `1` | 启用 NVIDIA 帧缓冲 |
| `nvaccel` | `1` | 启用 WindowServer 加速器 |
| `nvfbheads` | `4` | 启用 4 个显示头 |
| `csr-active-config` | `0x0A43` | 允许当前环境加载未签名系统侧组件 |
| `SecureBootModel` | `Disabled` | 避免 Apple Secure Boot 拒绝未签名内核扩展 |
| `Kernel > Block` | `com.apple.iokit.IONDRVSupport` | 排除固件帧缓冲对 `NVRMFB` 的抢占 |
| `ResizeGpuBars` | `-1` | 保留固件 BAR 布局 |
| `ResizeAppleGpuBars` | `0` | 使用安装器安全的小 BAR 设置 |
| NVIDIA kext 注入 | 无 | 驱动由 macOS 系统卷加载，不从 EFI 重复注入 |

完整引导参数：

```text
-v debug=0x100 keepsyms=1 -vi2c-force-polling ctrsmt=full
nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth amfi=0x80
-amfipassbeta ipc_control_port_options=0 gfxrst=4 nvrmacpibl=1
```

这些设置适合当前黑苹果调试环境，不适合要求 Secure Boot 或生产级安全基线的主机。
不同机型、不同 BIOS 和不同 1401 驱动版本不应直接套用全部参数。

## 安装

### 1. 完整备份

先备份当前可启动 EFI、macOS 数据和恢复分区。不要把本目录直接覆盖到唯一一份可用
EFI 上。

### 2. 校验公开包

下载后先核对 `SHA256SUMS.txt`。任何文件校验失败都应停止安装。

### 3. 准备 EFI 分区

准备 FAT32 分区或容量不少于 200 MB 的 U 盘 EFI 分区，将仓库中的 `EFI` 目录放到
分区根目录：

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/
    ├── Drivers/
    ├── Kexts/
    ├── Resources/
    ├── Tools/
    ├── OpenCore.efi
    └── config.plist
```

### 4. 生成自己的 SMBIOS

公开版的以下字段已清空：

```text
PlatformInfo > Generic > SystemSerialNumber
PlatformInfo > Generic > MLB
PlatformInfo > Generic > SystemUUID
PlatformInfo > Generic > ROM
```

当前配置使用 `MacBookPro16,2`。使用 GenSMBIOS 生成自己设备的数据并填写 `ROM`
（6 字节本机网卡 MAC，不加冒号），保存后再次运行对应版本的 `ocvalidate`。

> 1401 上游公开示例常使用 `iMacPro1,1`。本仓库保留 `MacBookPro16,2`，
> 是因为这份 EFI 是按当前机器的既有验证结果整理；全新重建时应以所安装
> 1401 版本的当前说明为准。

### 5. 从 U 盘测试

先在 BIOS 中选择 U 盘启动，确认 OpenCore 和 macOS 都可进入。不要一开始覆盖
内置硬盘 EFI。首次加载 1401 图形栈时，`PCI configuration end` 可能停留约一分钟，
给 GPU 完成初始化。

### 6. 安装系统侧 NVIDIA 组件

全新安装时，先完成 macOS 安装，再通过当前版本的 1401 应用安装系统侧驱动。
本仓库只提供 EFI 和配置，不包含：

```text
NVRM.kext
NVRMAGDC.kext
NVRMFB.kext
NVAccel.kext
```

仅复制本 EFI 不会自动得到相同的 NVIDIA 加速效果。

### 7. 迁移到内置硬盘

U 盘启动后，确认触控板以外的功能正常，再将 EFI 迁移到内置硬盘，并设置正确的
BIOS 启动项。保留可启动 U 盘，直到内置硬盘配置稳定。

## 恢复入口

当前 OpenCore 工具菜单包含两项：

| 入口 | 行为 |
| --- | --- |
| `1401: Start once without NVIDIA driver` | 仅本次跳过 NVIDIA 驱动 |
| `1401: Remove NVIDIA driver` | 下一次启动移除驱动并恢复安装前的相关设置 |

如果驱动更新后出现黑屏、启动循环或显卡初始化失败，优先使用恢复入口进入系统，
再检查 OpenCore 配置和当前驱动版本的公开说明。

## 目录内容

### ACPI

```text
SSDT-EC.aml              SSDT-GPI0.aml
SSDT-MCHC.aml            SSDT-PLUG-ALT.aml
SSDT-RTCAWAC.aml         SSDT-SBUS.aml
SSDT-USB-Reset.aml       SSDT-USBX.aml
SSDT-XOSI.aml
```

### OpenCore 驱动

```text
HfsPlus.efi
OpenRuntime.efi
ResetNvramEntry.efi
OpenCanopy.efi
```

### EFI 内核扩展

| Kext | 版本 |
| --- | ---: |
| Lilu | 1.7.3 |
| VirtualSMC | 1.3.9 |
| SMCBatteryManager | 1.3.9 |
| SMCLightSensor | 1.3.9 |
| SMCProcessor | 1.3.9 |
| SMCSuperIO | 1.3.9 |
| WhateverGreen | 1.7.2 |
| NVMeFix | 1.1.4 |
| RestrictEvents | 1.1.7 |
| BrightnessKeys | 1.0.4 |
| AMFIPass | 1.4.1 |
| CpuTopologyRebuild | 2.0.2 |
| AirportItlwm_Sequoia | 2.4.0 |
| IntelBluetoothFirmware | 2.5.0 |
| IntelBTPatcher | 2.5.0 |
| BlueToolFixup | 2.7.3 |
| RTL812xLucy | 1.1.100 |
| VoodooHDA_BL | 3.7.0 |
| VoodooI2C | 2.9.1 |
| VoodooI2CHID | 1 |
| VoodooPS2Controller | 2.3.8 |
| USBToolBox | 1.2.0 |
| UTBDefault | 1.0 |
| XHCI-unsupported | 0.9.2 |

### 工具

```text
NullMothSafe.efi
```

## 触控板问题

当前已启用 `VoodooI2C.kext`、`VoodooI2CHID.kext` 和
`-vi2c-force-polling`，但系统只检测到 I2C 控制器与 `TPAD` 节点，没有生成可用
触控板 HID 设备。

```text
PCI 路径:     PciRoot(0x0)/Pci(0x15,0x0)
PCI 兼容 ID:  pci1d05,5002 / pci8086,7a4c
ACPI 路径:    _SB.PC00.I2C0.TPAD
GPIO 控制器:  GPI0 / INTC1085
```

欢迎提交脱敏后的 DSDT、`ioreg` 和相关内核日志，不要提交机器序列号、MLB、
硬件 UUID、Wi-Fi MAC 或 Windows 激活信息。

## 隐私与公开范围

公开包不包含：

- `EFI/Microsoft` 下的 Windows 引导文件；
- OpenCore 启动日志；
- `config.plist.xieqingyu-*`、`CONFI~29.NU0` 等备份；
- Spotlight、Trash、fseventsd 等卷元数据；
- 原始 `SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM`；
- 本机 Wi-Fi 和蓝牙 MAC 地址。

## 数据来源与可复现性

本 README 的配置和状态取自仓库内的 `README.md`、`EFI/OC/config.plist` 与
现有组件清单。1401 图形链路和公开量化项同时参考了：

- [NullMoth NVIDIA 驱动说明](https://github.com/nullmoth/nvidia-macos-driver)
- [NullMoth 变更记录](https://github.com/nullmoth/nvidia-macos-driver/blob/main/CHANGELOG.md)
- [NullMoth 工作原理](https://github.com/nullmoth/nvidia-macos-driver/blob/main/docs/HOW-IT-WORKS.md)
- [1401 安装项目](https://github.com/nullmoth/1401)

当前仓库没有记录 1401 应用或驱动包的精确版本号。复现实验前，请同时记录
1401 版本、macOS 构建号、OpenCore 版本和完整 `config.plist` 校验值。

## 许可证与第三方组件

仓库原创的文档、配置整理和机型适配内容采用
[GNU General Public License v3.0](LICENSE)。

OpenCore、内核扩展、驱动和工具分别遵循各自上游项目的许可证。GPLv3 不替代或
修改第三方许可证，完整来源入口见
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 项目署名

机型适配、配置整理、实测记录、文档和视觉资产由 **谢清宇工作室** 制作。
项目成果由谢清宇与 AI 助手持续讨论、逐轮实测和反复修订形成。

## 免责声明

黑苹果配置存在损坏引导、无法启动、数据丢失、系统不稳定和硬件兼容性风险。
请先备份数据和现有 EFI，并在可恢复环境中测试。作者不保证本配置适用于其他机器，
也不对使用本配置造成的直接或间接损失承担责任。
