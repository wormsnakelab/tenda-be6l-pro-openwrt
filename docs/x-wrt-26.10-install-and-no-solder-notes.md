# Tenda BE6L Pro (BE5100) → X-WRT / OpenWrt — install notes + a no-solder path

Notes from flashing **official X-WRT 26.10** onto a **Tenda BE6L Pro V1.0** (Airoha AN7563 / Wi-Fi 7) and running it as a bridged AP. Shared in case it saves someone the rabbit holes. Builds entirely on the community's prior work — see **Credits** at the end.

Two install methods: **A) serial UART** (fully proven) and **B) no-solder telnet→kexec** (works, with real caveats).

---

## 0. Device facts

| | |
|---|---|
| Model | Tenda BE6L Pro **V1.0** (sold as BE5100) |
| SoC | Airoha / EcoNet **AN7563** (Cortex-A53; reports `armv7l`) |
| Wi-Fi | MediaTek **MT7992** (802.11be) |
| Flash | 128 MiB **SPI-NAND**, 128 KiB erase blocks |
| Stock FW tested | `V16.03.60.57_cn` |
| Ports | 1× 2.5 G ("WAN") + 3× 1 G. Internal netdev names: `wan`, `lan2`, `lan3`, `lan4` (there is **no** `lan1`). |
| Bootloader | U-Boot `2014.04-rc1-svn1891`, prompt **`ECNT>`**, **115200 8N1**, dual-image **"God1"** header (`0x476f6431`) validation |
| Target | **X-WRT `26.10` (airoha/an7563, `tenda_be6l-pro`)** — the official `…-squashfs-sysupgrade.bin`. Verify its published SHA-256 before flashing. |

**UART pads** (order from the board edge): `GND  RX  TX  VCC` — VCC nearest the screw. **3.3 V logic, 115200 8N1.** Leave VCC disconnected if the board is powered from its own jack (GND/RX/TX only).

---

## 1. Why the stock web UI can't load X-WRT

Both stock upload paths enforce a **Tenda signature check** and reject third-party firmware:

1. **Stock OS updater** (`http://192.168.0.1`) — signed images only.
2. **U-Boot HTTP recovery page** (hold reset at power-on) — exists and works, but also **signed-only**, so it can restore **stock**, not flash X-WRT.

The verification is **symmetric AES** (OpenSSL "`Salted__`" style; a key string is baked into the bootloader), **not** RSA — and the web updater writes the **idle** bank (stock stays as a fallback). A signed-wrapper route is therefore *theoretically* possible (see Appendix) but unproven. As shipped, there is **no pure-browser path to X-WRT.**

---

## 2. The two real problems (and the fixes)

**① You can't `sysupgrade` from stock.** Stock isn't OpenWrt, so to write X-WRT you must first get **OpenWrt running in RAM** (an initramfs), then `sysupgrade`. Getting OpenWrt into RAM needs either **U-Boot `tftpboot`** (serial, Method A) or **`kexec`** from a stock root shell (no-solder, Method B).

**② The UBI layout mismatch boot-loop.** Official 26.10 defines `ubi` as **~89.5 MiB @ `0xb00000`** (it absorbs the old `kernel_bank2` + `CFM` regions), but the community RAM-boot initramfs (26.04-era) defines `ubi` as only **~33.75 MiB**. A plain `sysupgrade` leaves **stale data** in `0x2cc0000–0x6480000`; 26.10's big-UBI attach then trips on it →
`Kernel panic … VFS: unable to mount root` loop.

**Fix for ②** — erase the stale region, *then* sysupgrade:

```
# From U-Boot (Method A), ECNT> prompt:
flash erase 0x2cc0000 0x37c0000        # wipe old kernel_bank2 + CFM

# Equivalent from a RAM-booted OpenWrt (Method B), which DOES have mtd tools:
#   identify the partitions covering 0x2cc0000–0x6480000 in /proc/mtd,
#   ubidetach them, then flash_erase <dev> 0 0  before sysupgrade
```

If the overlay doesn't autoresize after first boot:

```
ubirmvol /dev/ubi0 -N rootfs_data
ubimkvol /dev/ubi0 -N rootfs_data -m    # -m = max size
reboot
```

---

## 3. Method A — Serial UART (proven)

1. USB-TTL to `GND RX TX VCC` (115200 8N1); `picocom -b 115200 /dev/ttyUSB0`.
2. Power on, spam **Ctrl-C** to catch `ECNT>`.
3. PC on `192.168.1.66/24`, run a TFTP server with the OpenWrt **initramfs**:
   ```
   setenv tftpblocksize 1024
   tftpboot 0x88000000 <initramfs-file>
   bootm 0x88000000
   ```
4. OpenWrt now runs **in RAM** (default `192.168.15.1`, `admin`/`admin`). SSH in.
5. Copy the **official 26.10 sysupgrade** to `/tmp`.
6. Apply the **② erase fix** (easiest from U-Boot before step 4), then `sysupgrade -n /tmp/<official-26.10>.bin`.
7. Recreate `rootfs_data` if the overlay is tiny (§2).

---

## 4. Method B — No-solder (telnet → kexec RAM-boot)

Uses YangZJ781's single-file telnet RAM-boot (see Credits): a pre-auth path on the stock web service enables `telnetd` (documented for stock ROMs **before `.67`**); its payload stages ptpt52's X-WRT initramfs and **`kexec`s into it over Ethernet** — no U-Boot, no serial, nothing written (reboot = back to stock). You land in X-WRT in RAM at `http://192.168.15.1` (`admin`/`admin`), then apply the **② erase fix** from there and `sysupgrade -n` the official 26.10.

**Two catches (know these before you start):**

- **Wi-Fi is off in the kexec image — by design.** The radios are disabled because **`mt7996e` crashes on init after a `kexec`**. So it comes up *wired-only*: fine as a vehicle to run `sysupgrade`, but it looks like a broken install if you don't expect it.
- **It's a 26.04-based initramfs**, so flashing **26.10** from it hits the **② UBI boot-loop**. Do the flash-erase first; doing it blind in RAM with no console is where it gets risky — a bad erase means **recovery via U-Boot/serial anyway**. That round-trip risk is why some of us finished on serial.

**Operational gotcha:** if you drive this from a Linux box cabled into a **LAN** port and run a DHCP client on that NIC, it pulls a lease from the device's own DHCP and installs a **default route that beats your real gateway** — you lose the rest of your network. Give that NIC a **static** IP (or a `/32` host route) instead.

**Also:** stock has **no flash-writing tools** (`nandwrite`/`flash_erase`/`fw_setenv` absent), so you can't `dd` firmware from a stock shell — the kexec into OpenWrt's RAM environment is what gives you those tools.

---

## 5. Running it as a dumb (bridged) AP

X-WRT boots as a router; to bridge it onto an existing LAN: set `network.lan` to a static management IP/gateway on your LAN, add all ports to the `br-lan` device, delete the `wan`/`wan6` interfaces, set `dhcp.lan.ignore=1` (+ disable dhcpv4/dhcpv6/ra), and disable+stop `firewall`, `dnsmasq`, `odhcpd`. Set the radios' `country`, SSID, `encryption=psk2` and key, and enable the `wifinet*` interfaces.

**One warning worth the bold:** a dumb AP **bridges every plugged-in port into one L2 segment.** If your upstream router hands out *separate* networks on separate physical ports, plugging **two of them** into the AP welds those networks together → **broadcast storm** that can take down the whole LAN. (This is fine on stock *router* firmware, which routes/NATs and keeps them apart — so the same two cables that worked before will storm once it's a bridge.) **Give the AP exactly one uplink, on one segment.** Keep STP on as a backstop. Don't dual-home a host to the AP (Wi-Fi + a cable) either.

If you run a second AP with the same SSID for roaming, put the two on **non-overlapping fixed channels** (e.g. 2.4 GHz 1 vs 6; 5 GHz 36 vs 100) and, for mixed-vendor setups, leave **802.11r off** — plain same-SSID roaming is the robust choice.

---

## 6. Credits

This is a thin write-up on top of the people who actually did the hard reverse-engineering:

- **ptpt52** — upstream X-WRT and the airoha/an7563 target / images.
- **`github.com/wormsnakelab/tenda-be6l-pro-openwrt`** — dual-bank "God1" flash method, partition layout, and the serial flashing steps this follows.
- **`github.com/YangZJ781/Tenda-BE6L-Pro-Telnet-only-ramboot`** — the telnet-enable + `kexec` RAM-boot (Method B), including its own note that Wi-Fi is disabled post-kexec.
- The **OpenWrt forum** BE6L Pro / AN7563 threads, where the device support was worked out.

---

## 7. Appendix — the signature scheme (for anyone chasing a true no-solder flash)

Verification is **symmetric AES-128-CBC**, OpenSSL `enc` style (`Salted__` magic; `aes_init_key`/`cbc128data` in the bootloader), with the password baked into the firmware — **no** RSA/asymmetric signing. The web updater writes the **idle** bank, so stock stays a fallback and recovery mode is reproducible.

**Implication:** in principle you could re-pack X-WRT into Tenda's "allinone" container, encrypt it with that key, and upload via the web/recovery page — a genuinely solder-free flash with **Wi-Fi intact** (unlike the kexec route). The container format still needs reverse-engineering; cracking it would make this device no-solder with zero caveats.
