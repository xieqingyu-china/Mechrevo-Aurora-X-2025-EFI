# 第三方组件说明

本仓库分发由第三方项目生成的二进制文件。仓库原创的文档、配置整理和脱敏修改采用
[GNU General Public License v3.0](LICENSE)；该许可证不替代或覆盖任何上游许可证。

## 组件清单

| 组件 | 版本 | 上游项目 |
| --- | ---: | --- |
| OpenCorePkg / OpenCore.efi / OpenCanopy.efi / OpenRuntime.efi / ResetNvramEntry.efi | DBG-109-2026-10-17 | https://github.com/acidanthera/OpenCorePkg |
| Lilu | 1.7.3 | https://github.com/acidanthera/Lilu |
| VirtualSMC 与 SMC 插件 | 1.3.9 | https://github.com/acidanthera/VirtualSMC |
| WhateverGreen | 1.7.2 | https://github.com/acidanthera/WhateverGreen |
| NVMeFix | 1.1.4 | https://github.com/acidanthera/NVMeFix |
| RestrictEvents | 1.1.7 | https://github.com/acidanthera/RestrictEvents |
| BrightnessKeys | 1.0.4 | https://github.com/acidanthera/BrightnessKeys |
| VoodooPS2Controller | 2.3.8 | https://github.com/acidanthera/VoodooPS2 |
| CpuTopologyRebuild | 2.0.2 | https://github.com/b00t0x/CpuTopologyRebuild |
| AirportItlwm_Sequoia | 2.4.0 | https://github.com/OpenIntelWireless/itlwm |
| IntelBluetoothFirmware / IntelBTPatcher | 2.5.0 | https://github.com/OpenIntelWireless/IntelBluetoothFirmware |
| BlueToolFixup | 2.7.3 | 随 IntelBluetoothFirmware 或 BrcmPatchRAM 发布 |
| RTL812xLucy | 1.1.100 | https://github.com/Mieze/RTL812xLucy |
| VoodooI2C / VoodooI2CHID | 2.9.1 / 1 | https://github.com/VoodooI2C/VoodooI2C |
| USBToolBox / UTBDefault | 1.2.0 / 1.0 | https://github.com/USBToolBox/kext |
| AMFIPass | 1.4.1 | 仓库维护者引用的上游分发版本 |
| VoodooHDA_BL | 3.7.0 | 基于 VoodooHDA 的二进制版本，应保留上游许可证 |
| XHCI-unsupported | 0.9.2 | 黑苹果社区维护的 USB 注入组件 |
| HfsPlus.efi | 未标版本 | Apple 平台 EFI 驱动，再分发可能受到限制 |
| NullMothSafe.efi | 未标版本 | 随本 EFI 提供的 NullMoth 维护工具 |

## 许可证处理

部分二进制发行包没有附带许可证文件。再分发或修改组件前，应核对上游当前许可证、
源码版本和发布渠道。本表记录所含版本用于追溯，不代表所有二进制文件都适用同一种
许可证。

具有明确上游许可证的项目包括：

- OpenCorePkg、Lilu、WhateverGreen、VirtualSMC、RestrictEvents、
  BrightnessKeys 与 CpuTopologyRebuild：BSD-3-Clause；
- AirportItlwm / itlwm：GPL-2.0；
- IntelBluetoothFirmware：GPL-3.0；
- VoodooI2C：GPL-3.0。

`HfsPlus.efi` 用于启动兼容，但不属于 Acidanthera 的开源组件。若分发政策不允许
再分发，请删除或替换该文件。

## NVIDIA 系统侧组件

以下 NullMoth 内核扩展**不包含在本 EFI 中**：

```text
NVRM.kext
NVRMAGDC.kext
NVRMFB.kext
NVAccel.kext
```

这些组件安装在 macOS 系统卷，不属于本仓库的分发范围。仅应从上游发布渠道获取，
并遵守对应项目的许可证与安装说明。
