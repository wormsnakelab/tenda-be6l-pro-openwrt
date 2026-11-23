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
