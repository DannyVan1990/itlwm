# AirportItlwm for macOS 15.7 (Sequoia)

基于 `itlwm 2.4.0-alpha` 源码针对 **macOS 15.7 Sequoia (`24G222`)** 进行深度稳定性修复与优化的开源发布版，支持原生 macOS 菜单栏 Wi-Fi 扫描与连接、5GHz 稳定发现、CMD Ring 泄漏/卡死自愈，以及 Intel Wireless-AC 8265 蓝牙共存优化。

> [!CAUTION]
> **重要警告：安装前必须先还原 OCLP / OCLP-Mod 的 Modern Wireless Root Patch！**
>
> 如果你的系统此前打过 **OpenCore Legacy Patcher (OCLP / OCLP-Mod) 的 Modern Wireless 无线根补丁**，安装本驱动前**必须先撤销该补丁**（在 OCLP 中选择 *Post-Install Root Patch* → *Revert Root Patches*）并重启系统。
>
> 原因：OCLP 无线根补丁会将用户态 `IO80211.framework` 替换为旧版 `IO80211Old.dylib`（硬编码 `IOC_SCAN_RESULT` 请求长度为 `1164 B`），而原版 macOS 15.7 内核 `IO80211Family` 强制校验 `2264 B` (`0x8d8`) 并直接返回 `EINVAL (22)`。若未撤销旧补丁，即使驱动完全正常，菜单栏 Wi-Fi 列表也会一直为空。

---

## 实测验证环境

- **系统版本**：macOS 15.7 Sequoia (`24G222`, Darwin 24, x86_64)
- **实测机型**：小米笔记本 Pro 15.6 英寸（`TM1701` / `Timi TM1701`，八代酷睿）
- **实测网卡**：Intel Wireless-AC 8265（及兼容 `iwm` 系列网卡）
- **源码基线**：`itlwm 2.4.0-alpha`（`patches/` 目录附带对照上游 `itlwm` 的完整 unified diff 补丁）
- **主二进制 SHA-256 (`AirportItlwm.kext/Contents/MacOS/AirportItlwm`)**：
  ```
  338e82758a3eda76e33e4e1b052ed47301ca104d2085bcfa5b33388f8b31467f
  ```

---

## 包含的 10 项核心修复

1. **`IFF_RUNNING` 接口状态同步**（`AirportItlwmV2.cpp`）：在 `enableAdapter()`、`setPOWER()`、`disableAdapter()` 中同步设置/清除 BSD 接口 `IFF_RUNNING` 标志，确保 `airportd` 识别接口为就绪状态（`flags=8863`）。
2. **`asr_nrates` 速率数组填充修复**（`AirportItlwmSkywalkInterface.cpp`）：修复 `convertNodeToScanResult()` 中速率数组未填充的缺陷，并防止 `setSCAN_REQ()` 覆盖 WCL 的 `scanSource`。
3. **WCL 扫描立即中止与 `8000ms` 看门狗**（`WCL.cpp`、`ItlDriverController.hpp`、`ItlIwm.hpp/cpp`）：暴露 `ItlIwm::abortScan()`，在 `beginWCLScan()` 和 `setWCL_SCAN_ABORT()` 中立即中止旧硬件扫描，并将 WCL 扫描超时收紧至 `8000ms`，避免触发 `airportd` 10 秒 `-3905` 超时。
4. **陈旧 `IWM_SCAN_OFFLOAD_ABORTED` 事件过滤**（`rx.cpp`）：引入 `fScanAbortPending` 标记，过滤被中止旧扫描的迟到固件完成通知，防止误杀新发起的 WCL 扫描。
5. **WCL 扫描状态泄漏修复（防 `kIOReturnBusy` 永久锁死）**（`WCL.cpp`、`ItlIwm.cpp`）：在 `finishWCLScan()`、`stopWCL()`、`setWCL_SCAN_ABORT()` 及 `ItlIwm::abortScan()` 中补齐 `IEEE80211_F_BGSCAN` 与扫描状态清理，彻底解决扫描永久卡死返回 `kIOReturnBusy (-536870187)` 的问题。
6. **10 秒单调时钟超时自愈 `recoverStaleWCLScan()`**（`WCL.cpp`、`AirportItlwmSkywalkInterface.hpp`）：基于 `clock_get_uptime()` 检测超过 10 秒未结束的僵死扫描，在返回 `kIOReturnBusy` 前自动中止并复位状态。
7. **恢复 5GHz Passive Dwell `110 / 90 TU`**（`scan.cpp`）：将 `passive_dwell` / `extended_dwell` 从 `60 TU` 恢复为 `110 TU` / `90 TU`，解决停留时间短于 102.4ms Beacon 周期导致的 5GHz 信道漏扫问题。
8. **`rx.cpp` 跨包 `handled` 污染修复**（`rx.cpp`）：在 RX 处理循环顶部重置 `handled = 1`，并确保主机命令队列响应必定调用 `iwm_cmd_done()`，杜绝未识别固件响应引起的 CMD Ring 槽位泄漏。
9. **`phy.cpp` CMD Ring 僵尸槽位回收与同步超时清理**（`phy.cpp`）：在 `iwm_send_cmd()` 绕环遇到 `commandPending && !commandWaiting` 僵尸槽位时自动安全回收；在同步命令超时返回前清理槽位与计数；对 `ENOSPC` 告警增加限频保护。
10. **Intel Wireless-AC 8265 蓝牙共存（BT Coex 方案 A）优化**（`utils.cpp`、`coex.cpp`、`mac80211.cpp`）：合入经实机验证的 AC 8265 蓝牙共存补丁（2.4GHz 频段采用 SISO 单流让渡共享天线给蓝牙，5GHz 频段不受影响）。

*（本 Release 版已通过 `#ifdef ITLWM_SCAN_DIAG_VERBOSE` 关闭高频刷屏诊断日志，仅保留低频关键错误与自愈日志。）*

---

## 安装说明（OpenCore）

1. 修改前请务必**完整备份你的 EFI 分区**。
2. 如曾安装过 OCLP / OCLP-Mod 的 Modern Wireless 根补丁，请先**撤销根补丁并重启**。
3. 解压 `AirportItlwm-Sequoia-15.7-Release.zip`，将 `AirportItlwm.kext` 复制到 `EFI/OC/Kexts/` 目录。
4. 在 `config.plist` 的 `Kernel -> Add` 中添加如下配置（注意：请勿同时启用 `itlwm.kext`）：
   ```xml
   <dict>
       <key>Arch</key>
       <string>x86_64</string>
       <key>BundlePath</key>
       <string>AirportItlwm.kext</string>
       <key>Comment</key>
       <string>AirportItlwm for macOS 15.7 Sequoia</string>
       <key>Enabled</key>
       <true/>
       <key>ExecutablePath</key>
       <string>Contents/MacOS/AirportItlwm</string>
       <key>MaxKernel</key>
       <string></string>
       <key>MinKernel</key>
       <string>24.0.0</string>
       <key>PlistPath</key>
       <string>Contents/Info.plist</string>
   </dict>
   ```
5. 重启电脑，直接通过 macOS 原生菜单栏 Wi-Fi 图标扫描并连接无线网络。

---

## 已知现象

- 开机或唤醒后首次展开菜单栏 Wi-Fi 列表时，约需 **1~2 秒**完成首轮双频扫描并刷新列表，属正常现象。

---

## 开源协议与致谢

- 本项目遵循 **GNU General Public License v2.0 (GPL-2.0)** 开源协议，详见 [`LICENSE`](LICENSE)。
- 特别感谢 `2.4.0-alpha` 基准源码作者 **laobamac** 及其仓库 [laobamac / itlwm](https://github.com/laobamac/itlwm)，为 macOS Sequoia 原生适配奠定了关键基础。
- 衷心感谢上游 [OpenIntelWireless / itlwm](https://github.com/OpenIntelWireless/itlwm) 项目作者 **zxystd** 及所有开源社区贡献者。

---

## 免责声明

- 本项目按**“现状”（AS IS）**提供，不附带任何明示或暗示的担保，仅供学习、技术研究与个人测试使用。
- 本驱动仅在前述实测机型与 macOS 版本上通过验证，**不保证**兼容所有硬件平台、Intel 无线网卡型号或后续 macOS 系统更新。
- 修改 EFI 分区、OpenCore 配置或加载第三方内核扩展（`.kext`）存在引发内核崩溃（Kernel Panic）、无法开机或数据丢失的潜在风险。**操作前请务必完整备份 EFI 与重要数据**，使用本软件所产生的一切后果均由使用者自行承担。
- 本项目为独立社区维护版本，与 Apple Inc. 及 Intel Corporation 无任何官方关联或背书。
