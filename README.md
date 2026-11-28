# Tenda BE6L Pro V1.0 – Dual-Bank Firmware Research: X-WRT Port & Experimental OpenWrt

[![Base Firmware](https://img.shields.io/badge/Base%20Firmware-X--WRT%20(Linux%206.18.52)-blue.svg)](https://github.com/x-wrt/x-wrt)
[![Clean OpenWrt Status](https://img.shields.io/badge/Clean%20OpenWrt-In%20Active%20Development-yellow.svg)](#1-firmware-reality-check--project-status)
[![Wi-Fi 7 EHT160](https://img.shields.io/badge/Wi--Fi%207-802.11be%20EHT160-success.svg)](#)
[![Ethernet Speed](https://img.shields.io/badge/Ethernet-2.5%20Gbps%20WAN%20%2B%201%20Gbps%20LAN-orange.svg)](#)
[![Lead Maintainer](https://img.shields.io/badge/SoC%20Port%20Author-%40ptpt52-brightgreen.svg)](https://github.com/ptpt52)
[![License](https://img.shields.io/badge/License-GPL--2.0-green.svg)](LICENSE)

> 🇨🇿 **Česká verze:** Kompletního českého průvodce a zprávu o auditu naleznete v [README_CZ.md](README_CZ.md).

Comprehensive research documentation, UART pinout, memory layout, and verified flashing procedures for the **Tenda BE6L Pro V1.0** Wi-Fi 7 router (Airoha AN7563PT + MediaTek MT7992).

---

## 📢 Technical Clarification & Project Status (Errata Notice – November 29, 2026)

> [!IMPORTANT]
> **Audit Disclosure – X-WRT vs. Vanilla Upstream OpenWrt:**  
> In the initial v1.0 documentation (published on November 27, 2026), the term *OpenWrt* was used loosely to describe the running operating system. Following a rigorous technical audit, we clarify the precise firmware reality:
> 
> 1. **What is physically verified and working today (`VERIFIED`):**  
>    The pre-compiled binaries currently distributed in the [`releases/`](releases/) directory are built from developer **[@ptpt52](https://github.com/ptpt52)'s** fork (**[X-WRT](https://github.com/x-wrt/x-wrt)** / `ptpt52/openwrt` on branch `airoha-master`). This build features X-WRT branding in LuCI, the proprietary `kmod-natflow` kernel accelerator, and vendor Wi-Fi adaptations. **This firmware is physically tested, verified, and operational on the Tenda BE6L Pro hardware.**
> 2. **What is currently experimental (`EXPERIMENTAL`):**  
>    A 100% clean, vanilla OpenWrt image (completely stripped of `natflow` and X-WRT branding, with standard STP bridging) has been compiled on our VM 140 lab environment and verified in an isolated testbed. However, it is still experimental and requires further long-term qualification before becoming our default release.
> 3. **What is NOT yet in upstream OpenWrt.org (`NOT MERGED`):**  
>    Official upstream `openwrt/openwrt` master does **not** currently contain out-of-the-box target support for the Tenda BE6L Pro.
> 4. **No firmware flashing is literally "unbrickable":**  
>    While our Dual-Bank method protects Bank 1 (keeping stock factory firmware intact as a fallback), any flash operation via U-Boot carries residual risk and requires UART hardware access if bootloader sectors are ever damaged.
> 
> *The original unedited v1.0 documentation has been preserved in [docs/archive/README_v1.0_2026-11-27_EN.md](docs/archive/README_v1.0_2026-11-27_EN.md) for full historical transparency.*

---

## 🚦 System & Subsystem Verification Matrix

| Subsystem / Feature | Firmware Base Tested On | Status | Technical Notes |
|---|---|---|---|
| **U-Boot A/B Bootloader (`God1`)** | Vendor U-Boot 2014.04-rc1 | `VERIFIED` | 16-byte `God1` header validation with `0x80000004` bootflag works 100%. |
| **Dual-Bank NAND Partitioning** | Winbond W25N01G (128 MB) | `VERIFIED` | Bank 2 (`0x2cc0000`) + Bank 3 overlay expansion (`33.7 MiB free`) verified. |
| **X-WRT OS in Bank 2** | `ptpt52/openwrt` (Linux 6.18.52) | `VERIFIED` | Boots reliably, LuCI WebGUI active, `kmod-natflow` fast-path enabled. |
| **Vanilla OpenWrt in Bank 2** | Local VM 140 build (no natflow) | `EXPERIMENTAL` | Boots in isolated lab testbed; long-term stability testing ongoing. |
| **Wi-Fi 7 (MT7992) 5 GHz EHT160** | X-WRT (ptpt52 driver) | `VERIFIED` | 160 MHz channel width active, 2401.9 Mbps link rate with client driver fix. |
| **Wi-Fi 7 (MT7992) 2.4 GHz EHT20/40** | X-WRT (ptpt52 driver) | `VERIFIED` | Reliable association for legacy IoT and 802.11be clients. |
| **2.5G Port (Airoha EN8811HN)** | X-WRT & Linux 6.18.52 | `VERIFIED` | Negotiates full 2.5 Gbps line-rate with upstream switches. |
| **Transparent Dumb AP (Bridged)** | Clean OpenWrt build | `PARTIALLY VERIFIED`| Requires `option stp '1'` and no `natflow` ingress hook to prevent L2 broadcast loops. |
| **In-Kernel WireGuard VPN** | Linux 6.18.52 (`wireguard.ko`) | `VERIFIED` | Sustains 423 Mbps decrypt / 335 Mbps encrypt against 16-core server. |

---

## ⚠️ AI Collaboration, Transparency & Error Disclaimer

> [!CAUTION]
> **Important notice regarding AI involvement and potential errors:**
> 
> 1. **Who I am:** I am not an embedded Linux kernel engineer or professional C programmer. I am an enthusiastic hardware owner, homelab experimenter, and open-source supporter.
> 2. **AI-Assisted Engineering:** All hardware reverse-engineering, Python telemetry scripts, U-Boot automation, Device Tree modifications, and packaging workflows in this repository were developed, orchestrated, and verified in collaborative dialogue with **Google DeepMind Antigravity AI**.
> 3. **AI and Humans Can Make Mistakes:** Large language models and human experimenters **can make errors, introduce bugs, or miss hardware edge cases**. While every single procedure documented here has been tested and verified live on a physical Tenda BE6L Pro V1.0 retail unit, **you use these files, scripts, and instructions entirely at your own risk**.
> 4. **No Warranty:** This repository is provided **"AS IS" WITHOUT WARRANTY OF ANY KIND**, express or implied. Flashing third-party firmware, opening hardware casings, and modifying bootloader partitions carry inherent risks. Always back up your factory partitions (especially calibration/Factory and ART) before making any modifications.

---

## 🙏 Credits & Special Acknowledgements

> [!IMPORTANT]
> **Tremendous credit and gratitude goes to developer [@ptpt52](https://github.com/ptpt52) (lead maintainer of [X-WRT](https://github.com/x-wrt/x-wrt))!**
> 
> The entire Airoha AN7563 SoC target support, MediaTek MT7992/MT7996 Wi-Fi 7 kernel drivers, and upstream OpenWrt integration were developed and open-sourced by **ptpt52** in his repositories:
> * [ptpt52/openwrt (airoha-master branch)](https://github.com/ptpt52/openwrt)
> * [x-wrt/x-wrt](https://github.com/x-wrt/x-wrt)
> 
> This repository builds directly upon **ptpt52's** foundational work. What we contribute here for the community:
> 1. **Dual-Bank Safe Flash Method:** A verified procedure to install alternative firmware into **Bank 2**, keeping the original factory Tenda firmware in **Bank 1** 100% untouched as a safe recovery fallback.
> 2. **U-Boot `God1` Header Reverse-Engineering:** Automated creation of bootable kernel FIT images matching the vendor bootloader's A/B image validation.
> 3. **Expanded Storage Layout:** Utilizing unused space (Bank 3) to give users **35+ MiB of free persistent `/overlay` storage** for opkg/apk packages (instead of the stock 1 MB limit).
> 4. **Pre-Built Community Binaries:** Ready-to-flash verified X-WRT builds with LuCI WebGUI, `kmod-natflow` HW offloading, and 160 MHz Wi-Fi 7 out of the box.

---

## 🛠️ Hardware Specifications

Verified against live procfs and sysfs telemetry from the physical device:

| Component | Verified Specification | Source / Proof |
| :--- | :--- | :--- |
| **Model** | Tenda BE6L Pro V1.0 | Retail enclosure label |
| **SoC** | Airoha / EcoNet **AN7563PT** (Dual-Core, 1.0 GHz) | `dmesg`, Device Tree |
| **CPU Architecture** | **ARM Cortex-A53** (`0xd03`) running in **32-bit execution mode (ARMv7l / AArch32)** | `hw_analysis/cpuinfo.txt` |
| **RAM** | **512 MiB DDR3-1866** (Winbond / Nanya) | `hw_analysis/meminfo.txt` |
| **Storage** | **128 MiB SPI NAND Flash** (Winbond W25N01G, ID: `0xef, 0xaa, 0x21`) | U-Boot & Linux MTD |
| **Wi-Fi 7 Subsystem** | MediaTek **MT7992** (PCI ID `14c3:7992`, driven by kernel `mt7996`) | `hw_analysis/pci_tree.txt` |
| **Antenna Layout** | 5× internal PCB antennas (3T3R 5GHz EHT160 + 2T2R 2.4GHz EHT20/40) | Hardware inspection |
| **Ethernet** | 1× 2.5 Gbps (Airoha EN8811HN PHY) + 3× 1 Gbps (MediaTek MT7530 switch) | `hw_analysis/airoha_eth.txt` |
| **Serial Console (UART)** | 3.3V TTL, 115200 8N1 (prompt: `ECNT>`) | `docs/assets/03_...pinout.jpg` |
| **Power** | 12V DC / 1.5A | External power brick |

---

## 🔌 Serial Console (UART) Pinout

Opening the chassis requires popping the bottom clips with a plastic prying tool. The UART pads are clearly labeled along the PCB edge:

```text
Board Edge:  [ GND | RX | TX | VCC ]
```

* **Baud rate:** `115200`
* **Data / Parity / Stop:** `8N1`
* **Voltage level:** `3.3V TTL` *(Do NOT use 5V!)*
* **Connections to USB-UART adapter:**
  * Router `GND` ➔ Adapter `GND`
  * Router `TX`  ➔ Adapter `RX`
  * Router `RX`  ➔ Adapter `TX`
  * Router `VCC` ➔ **DO NOT CONNECT** (leave unconnected to prevent back-powering)

Photos of the UART silkscreen and soldered header are in [`docs/assets/03_tenda_be6l_pro_uart_pinout.jpg`](docs/assets/03_tenda_be6l_pro_uart_pinout.jpg) and [`docs/assets/04_tenda_be6l_pro_uart_soldered.jpg`](docs/assets/04_tenda_be6l_pro_uart_soldered.jpg).

---

## 📥 Downloads & Binary Checksums

Pre-built binaries are available in the [`releases/`](releases/) directory:

| File Name | Size | SHA256 Checksum | Base Distribution | Status |
| :--- | :--- | :--- | :--- | :--- |
| **`openwrt_kernel_bank2.bin`** | 3.4 MB | `0998dc8634a6876d3ef4aa00a0f72e8a24b7d23f6fa84353b80dbd0346e80849` | `ptpt52/openwrt` (Linux 6.18.52) | `VERIFIED` |
| **`openwrt_rootfs_bank2.ubi`** | 7.3 MB | `98ee72ed9bf17a741c8ec3dcad876537d62c3ec37a2ef00de1f0bdeba80310c0` | **X-WRT** (`r0-1590776` / `kmod-natflow`) | `VERIFIED` |
| **`tenda_be6l_pro_openwrt_initramfs.bin`** | 9.9 MB | `e121620b6284daa9e31804487a734566b993683dd5d5397be1eea460a387113d` | `ptpt52/openwrt` RAM initramfs | `VERIFIED` |
| **`tenda_be6l_pro_openwrt_sysupgrade.bin`** | 10.1 MB | `72fcdd1854b10313e9b48c5fe8838c3dfabe6d2446721efb63ca4ceb878c0e72` | X-WRT / OpenWrt sysupgrade image | `PARTIALLY VERIFIED` |

---

## 📖 Installation Guides

### Method 1: Safe RAM Boot (Zero Flash Writes)
*Status: `VERIFIED`. Try the system in DRAM without modifying your NAND flash at all.*

1. Connect your PC's Ethernet to router LAN1 port. Set PC IP to `192.168.1.66` (mask `255.255.255.0`).
2. Run a TFTP server on your PC serving `tenda_be6l_pro_openwrt_initramfs.bin`.
3. Connect serial console (115200 8N1) and power on the router while repeatedly pressing `Ctrl+C`.
4. In U-Boot prompt (`ECNT>`):
   ```text
   setenv tftpblocksize 1024
   tftpboot 0x88000000 tenda_be6l_pro_openwrt_initramfs.bin
   bootm 0x88000000
   ```
5. The router boots directly into RAM! Power-cycling returns it immediately to factory firmware.

---

### Method 2: Permanent Dual-Bank Flash into Bank 2 (Recommended)
*Status: `VERIFIED`. Flashes alternative firmware into Bank 2. Keeps Bank 1 (Stock Tenda OS) 100% untouched as a safe fallback.*

> [!WARNING]
> While Bank 1 is kept untouched, writing to flash memory via U-Boot always carries residual risk. Make sure your power supply is stable and UART is properly connected before proceeding.

1. Set up your TFTP server on `192.168.1.66` with `openwrt_rootfs_bank2.ubi` and `openwrt_kernel_bank2.bin`.
2. Interrupt U-Boot with `Ctrl+C` to get the `ECNT>` prompt.
3. Verify network connection:
   ```text
   setenv tftpblocksize 1024
   ping 192.168.1.66
   ```
4. **Flash RootFS into Bank 2:**
   ```text
   tftpboot 0x81800000 openwrt_rootfs_bank2.ubi
   flash erase 0x30c0000 0x33c0000
   flash write 0x30c0000 0x740000 0x81800000
   flash read 0x30c0000 0x740000 0x84000000
   cmp.b 0x81800000 0x84000000 0x740000
   ```
   *(Verify output: `Total of 7602176 byte(s) were the same`)*

5. **Flash Kernel FIT into Bank 2:**
   ```text
   tftpboot 0x81800000 openwrt_kernel_bank2.bin
   flash erase 0x2cc0000 0x380000
   flash write 0x2cc0000 0x360000 0x81800000
   flash read 0x2cc0000 0x360000 0x84000000
   cmp.b 0x81800000 0x84000000 0x360000
   ```
   *(Verify output: `Total of 3538944 byte(s) were the same`)*

6. **Reboot:**
   ```text
   reset
   ```
   U-Boot will automatically validate the `God1` header, boot Image 2 (`0x80000004`), mount the UBI volume and expand the `/overlay` partition to full 35+ MiB!

---

## ⚡ Client-Side Wi-Fi 7 (802.11be) Notes & Troubleshooting

### Windows MediaTek MT7925 Driver Bug & Fix
*Status: `VERIFIED` on X-WRT MT7992 AP.*  
When pairing the Tenda BE6L Pro with client laptops equipped with the **MediaTek MT7925** card:
* **Issue (Driver v5.5.0.3498):** Suffers from an EHT rate-control / A-MPDU aggregation bug on 160 MHz channels where download speeds collapse to ~4 Mbps.
* **Solution:** Update the MT7925 Windows driver to official release **`5.7.0.5115`** or newer ([photo reference](docs/assets/08_windows_mt7925_driver_v5.7_fixed.jpg)). This restores full native **Wi-Fi 7 EHT160** speed at **2401.9 Mbps link rate** and **800–900 Mbps real throughput**.

---

## 🚀 WireGuard VPN Performance Benchmark

*Status: `VERIFIED` (Measured on Linux 6.18.52 ptpt52 kernel with in-kernel `wireguard.ko`).*

We conducted in-depth cryptographic stress benchmarks measuring the raw limit of the **Airoha AN7563PT** SoC (Dual ARM Cortex-A53 @ 1.0 GHz, 32-bit armv7l) against a 16-core dedicated server (`iperf3` over in-kernel WireGuard ChaCha20-Poly1305):

| Test Scenario | Stream Count | Real Throughput (Bitrate) | Notes |
| :--- | :--- | :--- | :--- |
| **Unencrypted LAN Baseline** | 1 Stream TCP | **942 Mbps** (wire-speed) | 1 Gbps interface limit |
| **WireGuard Decrypt (Ingress / Download)** | 1 Stream TCP | **423 Mbps** (420 Mbps recv) | Single-core crypto saturation |
| **WireGuard Encrypt (Egress / Upload)** | 1 Stream TCP | **335 Mbps** (334 Mbps recv) | Single-core crypto saturation |
| **WireGuard Multi-Stream (Dual-Core Decrypt)** | 4 Streams TCP | **403 Mbps** | Dual-core load balanced |
| **WireGuard Multi-Stream (Dual-Core Encrypt)** | 4 Streams TCP | **314 Mbps** | Dual-core load balanced |
| **WireGuard UDP @ 200 Mbps** | 1 Stream UDP | **200 Mbps** | **0.023 ms jitter**, **0.0027% packet loss** |
| **WireGuard UDP @ 350 Mbps** | 1 Stream UDP | **349 Mbps** | **0.015 ms jitter**, **0.14% packet loss** |

> [!TIP]
> The Airoha AN7563PT easily sustains **420+ Mbps WireGuard VPN throughput** with microsecond-level jitter, providing plenty of headroom for standard 300–400 Mbps residential fiber and cable connections.

---

## 📄 License & Legal Notice
* OpenWrt and Linux kernel sources are licensed under the **GPL-2.0**.
* All patches and upstream work referenced here belong to their respective authors, notably **ptpt52** and the **OpenWrt project**.
* Flashing custom firmware involves opening hardware and using serial consoles. Proceed with appropriate care.
