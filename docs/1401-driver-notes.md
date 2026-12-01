# 1401 驱动核对说明

本文记录 README 中 1401 图谱与表述的证据来源，便于后续更新时复核。

## 核对日期

2026-12-02（中国标准时间）。

## 本仓库可用证据

| 证据 | 位置 | 用途 |
| --- | --- | --- |
| 硬件与功能状态 | `README.md` 原版验证记录 | 确认启动、显示、网络、音频、触控板等状态 |
| 1401 引导配置 | `EFI/OC/config.plist` | 确认 boot-args、SIP、Secure Boot、IONDRVSupport 和恢复工具 |
| 组件版本 | `THIRD_PARTY_NOTICES.md` 与原 README 清单 | 核对 EFI 内各 kext 和驱动的版本 |
| NVIDIA 系统侧范围 | 原 README 与 `config.plist` | 确认系统侧 kext 不随 EFI 分发 |

## 上游说明

| 来源 | 读取内容 |
| --- | --- |
| [NullMoth / nvidia-macos-driver README](https://github.com/nullmoth/nvidia-macos-driver) | 支持范围、安装条件、Metal/NVK/NVRM 分层、恢复入口 |
| [NullMoth CHANGELOG](https://github.com/nullmoth/nvidia-macos-driver/blob/main/CHANGELOG.md) | 3.1 的 VFX 编译率、2.9 的着色器翻译与窗口复制改进 |
| [NullMoth HOW-IT-WORKS](https://github.com/nullmoth/nvidia-macos-driver/blob/main/docs/HOW-IT-WORKS.md) | 帧缓冲、加速器、Metal 插件、NVK 与 NVRM 的链路 |
| [1401 项目](https://github.com/nullmoth/1401) | 安装、恢复与 OpenCore 配置修改方式 |

## 数据边界

本仓库目前没有可复核的本机 FPS、游戏帧率、拷帧耗时或 GPU 跑分原始记录。
因此：

- “2560 × 1600、180 Hz、HiDPI”“NVIDIA 图形栈可用”等状态来自本仓库现有验证记录；
- “1.60 秒 → 0.48 秒”“249 / 312 → 312 / 312”“最高 35×”来自 NullMoth 公开变更记录；
- 上述上游数字不标注为本机跑分，也不用于推测本机 FPS；
- 当前仓库没有明确记录 1401 应用或驱动包精确版本，不能默认等同于上游最新 3.1。

## 后续实测建议

若需要形成可比较的本机性能图谱，至少应记录：

1. 1401 驱动与应用版本；
2. macOS 构建号、OpenCore 版本和 `config.plist` SHA-256；
3. 2560 × 1600 原生与 HiDPI 模式；
4. 接通电源与电池两种电源状态；
5. 同一测试程序的三轮冷启动和三轮热启动结果；
6. GPU 温度、功耗、时钟、显存占用和是否触发降频；
7. 输出 JSON 或 CSV 原始数据，图表只作为汇总。
