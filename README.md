# Tenda BE6L Pro V1.0 – OpenWrt Research & Testing Lab

Hardware analysis, bootloader documentation, stock Device Tree, and RAM-boot instructions for porting **OpenWrt** to the **Tenda BE6L Pro V1.0** Wi-Fi 7 router (Airoha AN7563PT).

---

## ⚠️ Disclaimer & Project Scope
> [!NOTE]
> I am not an embedded Linux kernel developer — I am an enthusiastic hardware owner and homelab user working with the assistance of **DeepMind Antigravity AI**.
> 
> My goal is to provide high-quality hardware telemetry, decompiled stock Device Trees, bootlogs, and an automated testing workbench to assist the **OpenWrt** and **X-WRT** developer communities in bringing official support to this hardware.
> 
> All tests documented here are conducted **without warranty**. Community developers wishing to test experimental patches on real hardware are welcome to open an Issue or Discussion.

---

## 🛠️ Hardware Specifications

| Component | Specification |
| :--- | :--- |
| **Model** | Tenda BE6L Pro V1.0 |
| **SoC** | Airoha / MediaTek **AN7563PT** (Dual-Core ARMv7 / Cortex-A53 running in 32-bit mode) |
| **RAM** | **512 MiB DDR3-1866** (Winbond / Nanya) |
| **Storage** | **128 MiB SPI NAND Flash** (Winbond W25N01G, ID: `0xef, 0xaa 0x21`) |
| **Wi-Fi** | **Wi-Fi 7 (802.11be)** – MediaTek / Airoha chipset (BE3600 / BE6500 class) |
| **Ethernet** | 1× 2.5 Gbps (WAN/LAN) + 3× 1 Gbps (LAN) via internal integrated Airoha Gigabit Switch |
| **Power** | 12V DC / 1.5A |

---

## 🔌 Serial Console (UART)

The board provides easily accessible UART test pads on the PCB:

* **Baud rate:** `115200`
* **Data bits:** `8`
* **Parity:** `None`
* **Stop bits:** `1`
* **Flow control:** `None`
* **Voltage level:** `3.3V TTL`

### Interrupting Autoboot
The bootloader gives a 2-second countdown:
```text
Hit ctrl+c to stop autoboot:  2     0
```
Sending continuous `Ctrl+C` (`\x03`) immediately drops into the vendor U-Boot prompt:
```text
ECNT>
```

---

## 📷 Hardware Gallery & UART Pinout

High-resolution hardware photos (fully sanitized, with EXIF metadata stripped and serial numbers obscured) are available in [`docs/assets/`](docs/assets/):

1. **Chassis & Antenna Layout ([`docs/assets/01_tenda_be6l_pro_chassis_antennas.jpg`](docs/assets/01_tenda_be6l_pro_chassis_antennas.jpg)):** Underside view showing the large aluminum heatsink and 5 internal antenna feeds (3× 5GHz + 2× 2.4GHz). QR codes and serials are blurred.
2. **PCB Overview ([`docs/assets/02_tenda_be6l_pro_pcb_overview.jpg`](docs/assets/02_tenda_be6l_pro_pcb_overview.jpg)):** Top-side view showing the 4 RJ45 jacks (1× 2.5G + 3× 1G), power regulation circuitry, and primary RF shielding.
3. **UART Pinout Silkscreen ([`docs/assets/03_tenda_be6l_pro_uart_pinout.jpg`](docs/assets/03_tenda_be6l_pro_uart_pinout.jpg)):** Clear silkscreen labeling along the board edge: `GND | RX | TX | VCC`.
4. **UART Soldered Header ([`docs/assets/04_tenda_be6l_pro_uart_soldered.jpg`](docs/assets/04_tenda_be6l_pro_uart_soldered.jpg)):**
   * **Green wire:** `TX` (Router TX ➔ USB-UART RX)
   * **Yellow wire:** `RX` (Router RX ➔ USB-UART TX)
   * **Black wire:** `GND` (Common ground)
   * `VCC` pad left unconnected to avoid voltage backfeed.
5. **Silicon & Chips Under RF Shields ([`docs/assets/05_tenda_be6l_pro_chips_detail.jpg`](docs/assets/05_tenda_be6l_pro_chips_detail.jpg)):**
   * **MediaTek MT7991AV** + **MediaTek MT7976CN:** Wi-Fi 7 baseband and RF frontend subsystem.
   * **Winbond W25N01G (position U10):** 128 MiB SPI NAND flash memory.
   * **Airoha AN7563PT:** Main SoC under center thermal shield.

---

## ⚡ Client-Side Wi-Fi 7 (802.11be) Notes & Troubleshooting

### Windows MediaTek MT7925 Driver Bug & Fix
When pairing the Tenda BE6L Pro (MediaTek MT7992/MT7990 Wi-Fi 7 AP) with client laptops equipped with the **MediaTek Wi-Fi 7 MT7925** card on AMD Ryzen platforms ([`docs/assets/06_windows_client_device_manager.jpg`](docs/assets/06_windows_client_device_manager.jpg)):

* **Issue (Driver v5.5.0.3498):**
  * Early Windows drivers (e.g., version `5.5.0.3498`, see [`docs/assets/07_windows_mt7925_driver_v5.5_buggy.jpg`](docs/assets/07_windows_mt7925_driver_v5.5_buggy.jpg)) suffer from an EHT rate-control / A-MPDU aggregation bug on 160MHz channels.
  * In Wi-Fi 7 mode (`EHT160`), download throughput severely degrades to **~4 Mbps** because the AP's rate controller throttles downlink to a safety baseline of **6.0 Mbit/s** due to dropped/unacknowledged EHT frames.
  * Switching the AP radio to Wi-Fi 6 (`HE160`) immediately restored speeds to **DL 800+ Mbps / UL 900+ Mbps**, isolating the bug to the client's EHT handling.
* **Solution (Driver v5.7.0.5115+):**
  * Updating the MT7925 Windows driver to official release **`5.7.0.5115`** ([`docs/assets/08_windows_mt7925_driver_v5.7_fixed.jpg`](docs/assets/08_windows_mt7925_driver_v5.7_fixed.jpg)) completely resolves the issue.
  * In full native **Wi-Fi 7 EHT160** mode, connection speed is perfectly symmetric at **1921.5 – 2401.9 Mbps**, delivering real Speedtest benchmarks of **DL 800 Mbps / UL 900 Mbps**.

---

## 🗄️ Flash Memory & Partition Layout

The factory firmware defines the following MTD partition structure:

```text
EN7512-SPI_NAND:
  0x00000000 - 0x00080000 : 512k(bootloader) [ro]
  0x00080000 - 0x00100000 : 512k(u-boot-env) [ro]
  0x00100000 - 0x00500000 : 4096k(Factory) [Calibration / RF data]
  0x00500000 - 0x02cc0000 : 40704k(KernelFS1) [ro]
  0x00900000 - 0x02cc0000 : 36608k(RootFS1) [ro, SquashFS]
  0x02cc0000 - 0x05480000 : 40704k(KernelFS2) [ro]
  0x030c0000 - 0x05480000 : 36608k(RootFS2) [ro, SquashFS]
  0x05480000 - 0x05c80000 : 8192k(CFM) [UBI configuration]
  0x05c80000 - 0x06480000 : 8192k(CFM_BACKUP)
  0x06480000 - 0x06880000 : 4096k(CFG)
  0x06880000 - 0x06c80000 : 4096k(MISC2)
  0x06c80000 - 0x07000000 : 3584k(art) [Atheros / Airoha Radio Test / EEPROM]
```

### Dual-Bank (Dual-Boot) Architecture
The vendor U-Boot natively supports A/B dual partition switching via the `bootflag` command:
* `bootflag read` – displays current active boot bank (`bootflag==0` for Bank 1 / Master).
* `bootflag swap` – safely swaps the active boot bank between Bank 1 (Master) and Bank 2 (Slave).
* This allows keeping the original stock Tenda firmware intact in **Bank 1** while flashing and testing OpenWrt / X-WRT in **Bank 2**.

---

## 🧪 Safe Testing Workflow: Pure RAM Boot (Zero Flash Writes)

Because the router has **512 MiB of RAM**, complete test images (kernel + DTS + initramfs / BusyBox) can be booted directly over Ethernet via TFTP **without touching or writing a single byte to the NAND flash**.

### Procedure:
1. Configure host TFTP server on `192.168.1.66`.
2. Connect Ethernet cable to router LAN port (router defaults to `192.168.1.1` in U-Boot).
3. In U-Boot prompt `ECNT>`:
   ```text
   tftpboot 0x81800000 test_ram_image.itb
   bootm 0x81800000
   ```
4. The system boots entirely in RAM. Power-cycling the router returns it immediately to its stock state.

---

## 📂 Repository Contents

* `dts/an7563-tenda-be6l-pro.dts`: Decompiled, clean Device Tree source extracted directly from the stock kernel FIT image (`vmlinux.itb`).
* `u-boot/uboot_env_anonymized.txt`: Complete U-Boot environment variables dump (sanitized).
* `logs/`: Hardware initialization logs from stock boot.

---

## 🤝 Testing Assistance for Developers

If you are developing patches or an official subtarget for the **Airoha AN7563** in OpenWrt:
* I have an automated workbench with serial console logging and remote power-cycling.
* I am happy to load your compiled FIT images / initramfs kernels into RAM, capture the full boot log, and report hardware probing results.
