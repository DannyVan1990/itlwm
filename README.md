# AirportItlwm for macOS 15.7 (Sequoia)

A community-maintained, stability-hardened build of **AirportItlwm** (based on `itlwm 2.4.0-alpha`) targeting **macOS 15.7 Sequoia (`24G222`)**, with native macOS Wi-Fi menu bar scanning, connection, 5GHz reliability, CMD ring leak/stall protection, and Intel Wireless-AC 8265 Bluetooth coexistence fixes.

> [!CAUTION]
> **CRITICAL: Revert OCLP / OCLP-Mod Modern Wireless Root Patches BEFORE Installing!**
>
> If you previously applied **OpenCore Legacy Patcher (OCLP / OCLP-Mod) Modern Wireless Root Patches**, you **MUST revert them first** (via OCLP → *Post-Install Root Patch* → *Revert Root Patches*) and reboot.
>
> The OCLP Modern Wireless patch replaces userspace `IO80211.framework` with `IO80211Old.dylib` (which hardcodes `IOC_SCAN_RESULT` `req_len = 1164 B`), whereas native macOS 15.7 `IO80211Family` strictly requires `2264 B` (`0x8d8`) and rejects mismatched requests with `EINVAL (22)`. Leaving `IO80211Old.dylib` installed will result in an **empty Wi-Fi list** even though the kext is working properly.

---

## Verified Environment

- **OS**: macOS 15.7 Sequoia (`24G222`, Darwin 24, x86_64)
- **Tested Machine**: Xiaomi Mi Notebook Pro 15.6" (`TM1701` / `Timi TM1701`, 8th Gen Intel Core)
- **Hardware**: Intel Wireless-AC 8265 (and compatible `iwm` family adapters)
- **Baseline**: `itlwm 2.4.0-alpha` (see `patches/` for full unified diffs against upstream `itlwm`)
- **Binary SHA-256 (`AirportItlwm.kext/Contents/MacOS/AirportItlwm`)**:
  ```
  338e82758a3eda76e33e4e1b052ed47301ca104d2085bcfa5b33388f8b31467f
  ```

---

## Core Fixes Included (10 Items)

1. **`IFF_RUNNING` State Synchronization** (`AirportItlwmV2.cpp`): Synchronizes BSD interface `IFF_RUNNING` flag in `enableAdapter()`, `setPOWER()`, and `disableAdapter()`, ensuring `airportd` recognizes the interface as active (`flags=8863`).
2. **`asr_nrates` Scan Result Rate Array Fix** (`AirportItlwmSkywalkInterface.cpp`): Fixes missing rate array population in `convertNodeToScanResult()` and prevents `setSCAN_REQ()` from clobbering the WCL `scanSource`.
3. **Immediate WCL Scan Abort & 8000ms Watchdog** (`WCL.cpp`, `ItlDriverController.hpp`, `ItlIwm.hpp/cpp`): Exposes `ItlIwm::abortScan()`, aborts in-flight hardware scans immediately in `beginWCLScan()` and `setWCL_SCAN_ABORT()`, and tightens the WCL scan watchdog timeout to `8000ms` so scans complete well within `airportd`'s 10s `-3905` timeout.
4. **Stale `IWM_SCAN_OFFLOAD_ABORTED` Filtering** (`rx.cpp`): Tracks `fScanAbortPending` to ignore stale aborted-scan completion notifications from firmware so they cannot prematurely terminate a newly started WCL scan.
5. **WCL Scan State Leak Fix (`kIOReturnBusy` Lockup)** (`WCL.cpp`, `ItlIwm.cpp`): Properly clears `IEEE80211_F_BGSCAN` and scan state on timeout/abort in `finishWCLScan()`, `stopWCL()`, `setWCL_SCAN_ABORT()`, and `ItlIwm::abortScan()`, preventing permanent `kIOReturnBusy (-536870187)` lockups.
6. **10s Monotonic Clock Stale-Scan Self-Recovery** (`WCL.cpp`, `AirportItlwmSkywalkInterface.hpp`): Adds `recoverStaleWCLScan()` backed by `clock_get_uptime()` to automatically abort and reset any scan stuck for >10s before returning `kIOReturnBusy`.
7. **5GHz Passive Dwell `110 / 90 TU` Restoration** (`scan.cpp`): Restores `passive_dwell = 110 TU` and `extended_dwell = 90 TU` (from `60 TU`), eliminating missed 5GHz passive beacons (102.4ms beacon interval).
8. **`rx.cpp` Cross-Packet `handled` Pollution Fix** (`rx.cpp`): Resets `handled = 1` at the top of the RX loop and ensures host command queue responses always invoke `iwm_cmd_done()`, eliminating CMD ring slot leaks.
9. **CMD Ring Zombie Slot Reclamation & Sync Timeout Cleanup** (`phy.cpp`): Automatically reclaims orphaned `commandPending && !commandWaiting` wrap-around slots in `iwm_send_cmd()`, cleans up synchronous command timeouts before returning, and rate-limits `ENOSPC` warnings.
10. **Intel Wireless-AC 8265 BT Coex Plan A** (`utils.cpp`, `coex.cpp`, `mac80211.cpp`): Applies the verified AC 8265 Bluetooth coexistence patch (uses 2.4GHz SISO to share antenna time cleanly with Bluetooth; 5GHz throughput is unaffected).

*(Verbose per-beacon/per-channel diagnostic logs are gated behind `#ifdef ITLWM_SCAN_DIAG_VERBOSE` and disabled in this Release build, while low-frequency error and self-recovery logs remain active.)*

---

## Installation (OpenCore)

1. **Back up your EFI** before making any changes.
2. **Revert OCLP Modern Wireless Root Patches** if previously installed, and reboot.
3. Extract `AirportItlwm-Sequoia-15.7-Release.zip` and copy `AirportItlwm.kext` into `EFI/OC/Kexts/`.
4. Add `AirportItlwm.kext` to `Kernel -> Add` in your `config.plist`:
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
   *(Disable `itlwm.kext` if present; do not load both `itlwm.kext` and `AirportItlwm.kext` simultaneously.)*
5. Reboot and connect via the native macOS Wi-Fi menu bar.

---

## Known Behavior

- When opening the Wi-Fi menu bar for the first time after boot or wake, the nearby network list may take **~1–2 seconds** to populate while the initial dual-band scan completes.

---

## License & Acknowledgments

- Licensed under the **GNU General Public License v2.0** (see [`LICENSE`](LICENSE)).
- Based on the `2.4.0-alpha` Sequoia fork [laobamac / itlwm](https://github.com/laobamac/itlwm) by **laobamac** — special thanks for the foundational macOS Sequoia adaptation work.
- Built upon the upstream [OpenIntelWireless / itlwm](https://github.com/OpenIntelWireless/itlwm) project by **zxystd** and all OpenIntelWireless contributors.

---

## Disclaimer

- This project is provided **"AS IS"**, without warranty of any kind, express or implied, for educational, research, and personal testing purposes only.
- It has only been verified on the specific hardware and macOS version listed above and is **not guaranteed** to work on all devices, wireless cards, or future macOS updates.
- Modifying EFI partitions, OpenCore configurations, or loading third-party kernel extensions (`.kext`) carries inherent risks, including kernel panics, boot failures, or data loss. **Always back up your EFI and important data beforehand.** You assume full responsibility for any consequences arising from the use of this software.
- This is an independent community effort and is not affiliated with, endorsed by, or sponsored by Apple Inc. or Intel Corporation.
