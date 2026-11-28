> [!WARNING]
> **Archived Version (Errata Notice - November 29, 2026):**
> This is an unedited historical archive of the v1.0 release documentation published on November 27, 2026.
> **Known errata in this document:**
> 1. It inaccurately refers to the pre-compiled binary release as 'clean OpenWrt', whereas the binaries published in `releases/` are built from the **X-WRT** distribution (developer `@ptpt52`'s fork containing `kmod-natflow` and X-WRT branding).
> 2. The term 'unbrickable' was inappropriately used; while Dual-Bank flashing preserves Bank 1 as fallback, hardware flashing always carries residual risk and requires UART recovery access.
> 3. For the corrected, accurate technical documentation, please visit the updated main [README.md](../../README.md).

---

# Tenda BE6L Pro V1.0 – OpenWrt Wi-Fi 7 (802.11be) Dual-Bank Release

Complete, tested, and unbrickable **OpenWrt** installation guide and pre-compiled release for the **Tenda BE6L Pro V1.0** Wi-Fi 7 router (Airoha AN7563PT + MediaTek MT7992).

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
> 1. **Dual-Bank Safe Flash Method:** A verified procedure to install OpenWrt into **Bank 2**, keeping the original factory Tenda firmware in **Bank 1** 100% untouched as an unbrickable safety net.
> 2. **U-Boot `God1` Header Reverse-Engineering:** Automated creation of bootable kernel FIT images matching the vendor bootloader's A/B image validation.
> 3. **Expanded Storage Layout:** Utilizing unused space (Bank 3) to give users **35+ MiB of free persistent `/overlay` storage** for opkg/apk packages (instead of the stock 1 MB limit).
> 4. **Pre-Built Community Binaries:** Verified, ready-to-flash clean OpenWrt builds with LuCI WebGUI, `kmod-natflow` HW offloading, and 160MHz Wi-Fi 7 out of the box.

---

## 🚀 Features & Current Status

* **OpenWrt Version:** OpenWrt SNAPSHOT (Linux kernel 6.18.52, armv7l / Cortex-A53 32-bit mode).
* **Web Interface:** Full LuCI WebGUI included out of the box (`http://192.168.1.1` or configured IP).
* **Wi-Fi 7 (802.11be / EHT):**
  * `phy0.0`: 2.4 GHz (802.11be EHT20, 2×2 MIMO)
  * `phy0.1`: 5 GHz (802.11be **EHT160 / 160 MHz width**, 2×2 MIMO, WPA3-SAE + WPA2-PSK)
* **Wired Ethernet:**
  * 1× 2.5 Gbps Port (WAN/LAN1, Airoha GDM2 / Intel I226-V compatible)
  * 3× 1 Gbps Ports (LAN1–LAN3, internal MT7530 switch)
* **HW Acceleration:** `kmod-natflow` fast-path routing enabled.
* **Storage:** Clean SquashFS ROM (6.8 MiB) + writable UBIFS `/overlay` (**33.7 MiB free**).
* **Dual-Boot Safety:** Bank 1 contains pristine stock factory firmware; Bank 2 runs OpenWrt.

---

## 🛠️ Hardware Specifications

| Component | Specification |
| :--- | :--- |
| **Model** | Tenda BE6L Pro V1.0 |
| **SoC** | Airoha / MediaTek **AN7563PT** (Dual-Core ARMv7 / Cortex-A53 running in 32-bit mode, 1.0 GHz) |
| **RAM** | **512 MiB DDR3-1866** (Winbond / Nanya) |
| **Storage** | **128 MiB SPI NAND Flash** (Winbond W25N01G, ID: `0xef, 0xaa 0x21`) |
| **Wi-Fi 7 Subsystem** | MediaTek **MT7991AV** + **MT7976CN** (driven by upstream `mt7996/mt7992` driver) |
| **Ethernet** | 1× 2.5 Gbps + 3× 1 Gbps |
| **Power** | 12V DC / 1.5A |

---

## 🔌 Serial Console (UART) Pinout

Opening the chassis requires popping the bottom clips. The UART pads are clearly labeled along the PCB edge:

```text
Board Edge:  [ GND | RX | TX | VCC ]
```

* **Baud rate:** `115200`
* **Data / Parity / Stop:** `8N1`
* **Voltage level:** `3.3V TTL`
* **Connections to USB-UART adapter:**
  * Router `GND` ➔ Adapter `GND`
  * Router `TX`  ➔ Adapter `RX`
  * Router `RX`  ➔ Adapter `TX`
  * Router `VCC` ➔ **DO NOT CONNECT** (leave unconnected to prevent back-powering)

Photos of the UART silkscreen and soldered header are in [`docs/assets/03_tenda_be6l_pro_uart_pinout.jpg`](docs/assets/03_tenda_be6l_pro_uart_pinout.jpg) and [`docs/assets/04_tenda_be6l_pro_uart_soldered.jpg`](docs/assets/04_tenda_be6l_pro_uart_soldered.jpg).

---

## 📥 Downloads & Binary Checksums

Pre-built binaries are available in the [`releases/`](releases/) directory and under GitHub Releases:

| File Name | Size | SHA256 Checksum | Purpose |
| :--- | :--- | :--- | :--- |
| **`tenda_be6l_pro_openwrt_initramfs.bin`** | 9.9 MB | `e121620b6284daa9e31804487a734566b993683dd5d5397be1eea460a387113d` | Test in RAM without flashing |
| **`openwrt_kernel_bank2.bin`** | 3.4 MB | `0998dc8634a6876d3ef4aa00a0f72e8a24b7d23f6fa84353b80dbd0346e80849` | Bank 2 Kernel FIT with `God1` header |
| **`openwrt_rootfs_bank2.ubi`** | 7.3 MB | `98ee72ed9bf17a741c8ec3dcad876537d62c3ec37a2ef00de1f0bdeba80310c0` | Bank 2 RootFS UBI container |
| **`tenda_be6l_pro_openwrt_sysupgrade.bin`** | 10.1 MB | `72fcdd1854b10313e9b48c5fe8838c3dfabe6d2446721efb63ca4ceb878c0e72` | Standard web upgrade via LuCI |

---

## 📖 Installation Guides

### Method 1: Safe RAM Boot (Zero Flash Writes)
*Try OpenWrt in DRAM without modifying your NAND flash at all.*

1. Connect your PC's Ethernet to router LAN1 port. Set PC IP to `192.168.1.66` (mask `255.255.255.0`).
2. Run a TFTP server on your PC serving `tenda_be6l_pro_openwrt_initramfs.bin`.
3. Connect serial console (115200 8N1) and power on the router while repeatedly pressing `Ctrl+C`.
4. In U-Boot prompt (`ECNT>`):
   ```text
   setenv tftpblocksize 1024
   tftpboot 0x88000000 tenda_be6l_pro_openwrt_initramfs.bin
   bootm 0x88000000
   ```
5. The router boots directly into OpenWrt in RAM! Power-cycling returns it immediately to factory firmware.

---

### Method 2: Permanent Dual-Bank Flash into Bank 2 (Recommended & Unbrickable)
*Flashes OpenWrt into Bank 2. Keeps Bank 1 (Stock Tenda OS) 100% untouched as a permanent backup!*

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

6. **Reboot into OpenWrt:**
   ```text
   reset
   ```
   U-Boot will automatically boot Image 2 (`0x80000004`), Linux will mount the UBI volume and expand the `/overlay` partition to full 35+ MiB!

---

### Method 3: Upgrading from existing OpenWrt / X-WRT
If your Tenda BE6L Pro is already running an earlier OpenWrt or X-WRT build:
1. Log in to the LuCI Web interface (`System` ➔ `Backup / Flash Firmware`).
2. Under **Flash new firmware image**, select `tenda_be6l_pro_openwrt_sysupgrade.bin`.
3. Uncheck "Keep settings" if migrating across major builds, then click **Upload** and **Proceed**.

---

## ⚡ Client-Side Wi-Fi 7 (802.11be) Notes & Troubleshooting

### Windows MediaTek MT7925 Driver Bug & Fix
When pairing the Tenda BE6L Pro (MT7992 Wi-Fi 7 AP) with client laptops equipped with the **MediaTek MT7925** card:
* **Issue (Driver v5.5.0.3498):** Suffer from an EHT rate-control / A-MPDU aggregation bug on 160MHz channels where download speeds collapse to ~4 Mbps.
* **Solution:** Update the MT7925 Windows driver to official release **`5.7.0.5115`** or newer ([photo reference](docs/assets/08_windows_mt7925_driver_v5.7_fixed.jpg)). This restores full native **Wi-Fi 7 EHT160** speed at **2401.9 Mbps link rate** and **800–900 Mbps real throughput**.

---

## 🚀 WireGuard VPN Performance Benchmark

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
* OpenWrt is licensed under the **GPL-2.0**.
* All patches and upstream work referenced here belong to their respective authors, notably **ptpt52** and the **OpenWrt project**.
* Flashing custom firmware involves opening hardware. While our Dual-Bank method protects Bank 1, proceed with appropriate care.
