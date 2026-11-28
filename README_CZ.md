# Tenda BE6L Pro V1.0 – Výzkum Dual-Bank firmwaru: Port X-WRT a experimentální OpenWrt (CZ)

[![Výchozí firmware](https://img.shields.io/badge/Z%C3%A1kladn%C3%AD%20firmware-X--WRT%20(Linux%206.18.52)-blue.svg)](https://github.com/x-wrt/x-wrt)
[![Stav čistého OpenWrt](https://img.shields.io/badge/%C4%8Cist%C3%A9%20OpenWrt-Ve%20v%C3%BDvoji%20%2F%20Experiment%C3%A1ln%C3%AD-yellow.svg)](#1-technick%C3%A1-realita-firmwaru-a-stav-projektu)
[![Wi-Fi 7 EHT160](https://img.shields.io/badge/Wi--Fi%207-802.11be%20EHT160-success.svg)](#)
[![Rychlost sítě](https://img.shields.io/badge/S%C3%AD%C5%A5-2.5%20Gbps%20WAN%20%2B%201%20Gbps%20LAN-orange.svg)](#)
[![Hlavní autor portu](https://img.shields.io/badge/Autor%20portu%20SoC-%40ptpt52-brightgreen.svg)](https://github.com/ptpt52)
[![Licence](https://img.shields.io/badge/Licence-GPL--2.0-green.svg)](LICENSE)

> 🇬🇧 **English version:** For the primary English documentation and full technical specifications, please visit [README.md](README.md).

Komplexní technická dokumentace, zapojení UART, paměťová mapa a ověřené flashovací postupy pro Wi-Fi 7 router **Tenda BE6L Pro V1.0** (Airoha AN7563PT + MediaTek MT7992).

---

## 📢 Technické upřesnění a stav projektu (Errata – 29. listopadu 2026)

> [!IMPORTANT]
> **Zpráva z technického auditu – X-WRT vs. čisté upstream OpenWrt:**  
> V původní dokumentaci verze v1.0 (zveřejněné 27. listopadu 2026) bylo zjednodušeně použito označení *OpenWrt* pro celý běžící systém. Na základě důkladného technického auditu uvádíme skutečný stav věcí:
> 
> 1. **Co je fyzicky ověřeno a funkční (`VERIFIED`):**  
>    Předpřipravené binární soubory v adresáři [`releases/`](releases/) vycházejí z vývojářského forku vývojáře **[@ptpt52](https://github.com/ptpt52)** (**[X-WRT](https://github.com/x-wrt/x-wrt)** / `ptpt52/openwrt`, větev `airoha-master`). Tento build obsahuje branding X-WRT v LuCI, proprietární jaderný akcelerátor `kmod-natflow` a specifické síťové hooky. **Tento firmware je fyzicky otestován, ověřen a na routeru Tenda BE6L Pro spolehlivě funguje.**
> 2. **Co je v experimentální fázi (`EXPERIMENTAL`):**  
>    Čisté sestavení OpenWrt (bez modulu `natflow`, s čistým OpenWrt vzhledem a STP bridgem) bylo experimentálně zkompilováno na našem testovacím stroji VM 140 a ověřeno v izolovaném laboratorním sandboxu. Vyžaduje však další dlouhodobé testování stability, než se stane výchozím vydáním.
> 3. **Co NENÍ v oficiálním upstreamu (`NOT MERGED`):**  
>    V oficiálním upstream repozitáři `openwrt/openwrt` (master) dosud podpora pro Tenda BE6L Pro začleněna není.
> 4. **Žádné flashování není doslova „nezničitelné / unbrickable“:**  
>    Ačkoliv naše Dual-Bank metoda chrání tovární Banku 1 (která zůstává 100% netknutá jako záchrana), jakýkoliv zápis do flash paměti nese zbytkové riziko a při poškození bootloaderu vyžaduje fyzické připojení přes UART.
> 
> *Původní neupravená dokumentace v1.0 byla pro zachování plné historické transparentnosti archivována v souboru [docs/archive/README_v1.0_2026-11-27_CZ.md](docs/archive/README_v1.0_2026-11-27_CZ.md).*

---

## 🚦 Matice ověření subsystémů a funkcí

| Subsystém / Funkce | Testováno na firmwaru | Stav | Technická poznámka |
|---|---|---|---|
| **U-Boot A/B Bootloader (`God1`)** | Tovární U-Boot 2014.04-rc1 | `VERIFIED` | Validace 16-bajtové hlavičky `God1` s flagem `0x80000004` funguje na 100 %. |
| **Dual-Bank NAND rozdělení** | Winbond W25N01G (128 MB) | `VERIFIED` | Banka 2 (`0x2cc0000`) + Banka 3 overlay rozšíření (`33,7 MiB volno`) ověřeno. |
| **X-WRT systém v Bance 2** | `ptpt52/openwrt` (Linux 6.18.52) | `VERIFIED` | Spolehlivý boot, LuCI WebGUI, `kmod-natflow` akcelerace aktivní. |
| **Čisté OpenWrt v Bance 2** | Lokální sestavení VM 140 (bez natflow) | `EXPERIMENTAL` | Naběhlo v testovacím sandboxu; probíhá dlouhodobé testování. |
| **Wi-Fi 7 (MT7992) 5 GHz EHT160** | X-WRT (ptpt52 ovladač) | `VERIFIED` | Šířka kanálu 160 MHz aktivní, linková rychlost 2401,9 Mb/s po aktualizaci klienta. |
| **Wi-Fi 7 (MT7992) 2.4 GHz EHT20/40** | X-WRT (ptpt52 ovladač) | `VERIFIED` | Stabilní asociace pro IoT zařízení i moderní klienty. |
| **2.5G Port (Airoha EN8811HN)** | X-WRT & Linux 6.18.52 | `VERIFIED` | Plná linková rychlost 2,5 Gbps proti páteřnímu switchi. |
| **Transparentní Dumb AP (Bridge)** | Čistý OpenWrt build | `PARTIALLY VERIFIED`| Vyžaduje `option stp '1'` a vypnutí natflow hooku, aby nevznikala L2 broadcastová smyčka. |
| **WireGuard VPN v jádře** | Linux 6.18.52 (`wireguard.ko`) | `VERIFIED` | Reálná propustnost 423 Mbps decrypt / 335 Mbps encrypt proti 16-jádrovému serveru. |

---

## ⚠️ Spolupráce s AI a prohlášení o odpovědnosti

> [!CAUTION]
> 1. **Kdo jsem:** Nejsem profesionální vývojář embedded Linuxu. Jsem nadšený majitel hardwaru a správce domácího homelabu.
> 2. **Vývoj řízený s pomocí AI:** Veškerá analýza hardwaru, reverzní inženýrství U-Bootu, automatizační Python skripty, úpravy Device Tree a testování v tomto projektu vznikly a byly řízeny v aktivní spolupráci s **Google DeepMind Antigravity AI**.
> 3. **Možnost chyb:** Jazykové modely i lidé mohou vygenerovat chyby. Přestože každý krok byl otestován na reálném kusu Tenda BE6L Pro V1.0, **veškeré postupy používáte výhradně na vlastní nebezpečí**.
> 4. **Záruka (AS IS):** Veškeré materiály jsou poskytovány **„TAK, JAK JSOU“, BEZ JAKÉKOLIV ZÁRUKY**. Před jakýmkoliv zásahem vždy zálohujte tovární flash paměť.

---

## 🙏 Poděkování autorovi

> [!IMPORTANT]
> **Obrovský dík a uznání patří vývojáři [@ptpt52](https://github.com/ptpt52) (hlavnímu autorovi projektu [X-WRT](https://github.com/x-wrt/x-wrt))!**  
> Veškerou podporu SoC Airoha AN7563, ovladačů pro Wi-Fi 7 MediaTek MT7992/MT7996 a počáteční integraci vyvinul a publikoval **ptpt52** ve svých repozitářích:
> * [ptpt52/openwrt (větev airoha-master)](https://github.com/ptpt52/openwrt)
> * [x-wrt/x-wrt](https://github.com/x-wrt/x-wrt)

---

## 🛠️ Hardwarové parametry routeru

Ověřeno přímo z telemetrie fyzického zařízení (`hw_analysis/`):

| Parametr | Ověřená hodnota | Důkaz / Zdroj |
|---|---|---|
| **Model** | Tenda BE6L Pro V1.0 | Výrobní štítek |
| **Procesor (SoC)** | Airoha / EcoNet **AN7563PT** (Dual-Core, 1,0 GHz) | `dmesg`, Device Tree |
| **Architektura CPU** | **ARM Cortex-A53** (`0xd03`) v **32-bitovém režimu (ARMv7l / AArch32)** | `hw_analysis/cpuinfo.txt` |
| **Operační paměť (RAM)** | **512 MiB DDR3-1866** (Winbond / Nanya) | `hw_analysis/meminfo.txt` |
| **Úložiště (SPI-NAND)** | **128 MiB SPI NAND Flash** (Winbond W25N01G, ID: `0xef, 0xaa, 0x21`) | U-Boot & Linux MTD |
| **Wi-Fi 7 subsystém** | MediaTek **MT7992** (PCI ID `14c3:7992`, ovladač `mt7996`) | `hw_analysis/pci_tree.txt` |
| **Antény** | 5× interní PCB antény (3T3R 5GHz EHT160 + 2T2R 2.4GHz EHT20/40) | Vizuální rozborka |
| **Sítě** | 1× 2.5 Gbps (Airoha EN8811HN PHY) + 3× 1 Gbps (MediaTek MT7530 switch) | `hw_analysis/airoha_eth.txt` |
| **Konzole (UART)** | 3.3V TTL, 115200 8N1 (prompt: `ECNT>`) | `docs/assets/03_...pinout.jpg` |
| **Napájení** | 12V DC / 1.5A | Napájecí adaptér |

---

## 🔌 Zapojení sériové konzole (UART)

```text
Hrana desky:  [ GND | RX | TX | VCC ]
```

* **Rychlost:** `115200 8N1` (3.3V TTL logická úroveň, 5V nepoužívat!).
* **Zapojení k převodníku:** `GND ➔ GND`, `TX ➔ RX`, `RX ➔ TX`. `VCC` **nezapojovat!**

---

## 📥 Přehled binárních souborů ke stažení

Soubory jsou k dispozici ve složce [`releases/`](releases/):

| Název souboru | Velikost | SHA256 součet | Výchozí distribuce | Reálný stav |
|---|---|---|---|---|
| **`openwrt_kernel_bank2.bin`** | 3,4 MB | `0998dc8634a6876d3ef4aa00a0f72e8a24b7d23f6fa84353b80dbd0346e80849` | `ptpt52/openwrt` (Linux 6.18.52) | `VERIFIED` |
| **`openwrt_rootfs_bank2.ubi`** | 7,3 MB | `98ee72ed9bf17a741c8ec3dcad876537d62c3ec37a2ef00de1f0bdeba80310c0` | **X-WRT** (`r0-1590776` / `kmod-natflow`) | `VERIFIED` |
| **`tenda_be6l_pro_openwrt_initramfs.bin`** | 9,9 MB | `e121620b6284daa9e31804487a734566b993683dd5d5397be1eea460a387113d` | `ptpt52/openwrt` RAM initramfs | `VERIFIED` |
| **`tenda_be6l_pro_openwrt_sysupgrade.bin`** | 10,1 MB | `72fcdd1854b10313e9b48c5fe8838c3dfabe6d2446721efb63ca4ceb878c0e72` | X-WRT / OpenWrt sysupgrade | `PARTIALLY VERIFIED` |

---

## 📖 Instalační postupy

### Metoda 1: Bezpečný test v RAM (bez zápisu do flash)
*Stav: `VERIFIED`. Spustí systém v paměti RAM bez jakéhokoliv zápisu do flash paměti.*

1. Nastavte IP síťové karty PC na `192.168.1.66` (maska `255.255.255.0`).
2. Spusťte TFTP server na PC se souborem `tenda_be6l_pro_openwrt_initramfs.bin`.
3. Připojte UART (115200 8N1) a při zapnutí držte `Ctrl+C`.
4. V konzoli U-Bootu (`ECNT>`):
   ```text
   setenv tftpblocksize 1024
   tftpboot 0x88000000 tenda_be6l_pro_openwrt_initramfs.bin
   bootm 0x88000000
   ```

---

### Metoda 2: Trvalý zápis do Banky 2 (Doporučeno)
*Stav: `VERIFIED`. Zapíše firmware do Banky 2. Tovární systém Tenda v Bance 1 zůstává 100% netknut jako záchranná brzda.*

> [!WARNING]
> Ačkoliv Banka 1 zůstává nedotčena, práce s pamětí v U-Bootu nese riziko lidské chyby. Vždy dodržte přesné adresy a mějte připojený UART.

1. Připravte soubory `openwrt_rootfs_bank2.ubi` a `openwrt_kernel_bank2.bin` na TFTP server (`192.168.1.66`).
2. Přerušte start U-Bootu klávesami `Ctrl+C` na prompt `ECNT>`.
3. Ověřte síťové spojení:
   ```text
   setenv tftpblocksize 1024
   ping 192.168.1.66
   ```
4. **Zápis RootFS do Banky 2:**
   ```text
   tftpboot 0x81800000 openwrt_rootfs_bank2.ubi
   flash erase 0x30c0000 0x33c0000
   flash write 0x30c0000 0x740000 0x81800000
   flash read 0x30c0000 0x740000 0x84000000
   cmp.b 0x81800000 0x84000000 0x740000
   ```
   *(Ověřte shodu: `Total of 7602176 byte(s) were the same`)*

5. **Zápis Jádra FIT do Banky 2:**
   ```text
   tftpboot 0x81800000 openwrt_kernel_bank2.bin
   flash erase 0x2cc0000 0x380000
   flash write 0x2cc0000 0x360000 0x81800000
   flash read 0x2cc0000 0x360000 0x84000000
   cmp.b 0x81800000 0x84000000 0x360000
   ```
   *(Ověřte shodu: `Total of 3538944 byte(s) were the same`)*

6. **Restart:**
   ```text
   reset
   ```
   U-Boot automaticky ověří `God1` hlavičku, nabootuje Image 2 (`0x80000004`), Linux připojí UBI a rozšíří `/overlay` na plných 35+ MiB!

---

## 🚀 Výkonnostní benchmark WireGuard VPN

*Stav: `VERIFIED` (Měřeno na jádře Linux 6.18.52 ptpt52 s in-kernel modulem `wireguard.ko`).*

Kryptografický zátěžový test procesoru **Airoha AN7563PT** (Dual ARM Cortex-A53 @ 1,0 GHz, 32-bit armv7l) proti 16-jádrovému serveru (`iperf3` přes in-kernel WireGuard ChaCha20-Poly1305):

| Testovací scénář | Počet streamů | Reálná propustnost | Poznámka |
| :--- | :--- | :--- | :--- |
| **Nešifrovaný LAN Baseline** | 1 Stream TCP | **942 Mbps** | Limit 1 Gbps rozhraní |
| **WireGuard Dešifrování (Download)** | 1 Stream TCP | **423 Mbps** (420 Mbps přijato) | Saturace jádra |
| **WireGuard Šifrování (Upload)** | 1 Stream TCP | **335 Mbps** (334 Mbps přijato) | Saturace jádra |
| **WireGuard Multi-Stream (Dual-Core)** | 4 Streamy TCP | **403 Mbps** | Rozloženo na obě jádra |
| **WireGuard UDP @ 200 Mbps** | 1 Stream UDP | **200 Mbps** | **0,023 ms jitter**, **0,0027% ztráta paketů** |
| **WireGuard UDP @ 350 Mbps** | 1 Stream UDP | **349 Mbps** | **0,015 ms jitter**, **0,14% ztráta paketů** |

---

## 📄 Licence a právní ujednání
* OpenWrt a Linuxové jádro jsou licencovány pod **GPL-2.0**.
* Veškeré zdrojové kódy a záplaty patří příslušným autorům, zejména **ptpt52** a projektu **OpenWrt**.
