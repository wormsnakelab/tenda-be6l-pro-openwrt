> [!WARNING]
> **Archivní verze (Upozornění na errata - 29. listopadu 2026):**
> Toto je neupravený historický archiv původní dokumentace verze v1.0 ze dne 27. listopadu 2026.
> **Známé nepřesnosti v tomto dokumentu:**
> 1. Dokumentace nepřesně označovala publikované binárky jako "čisté OpenWrt", ačkoliv binární soubory v `releases/` vycházejí z distribuce **X-WRT** (vývojářský fork `@ptpt52` s modulem `kmod-natflow` a X-WRT brandingem).
> 2. Bylo nevhodně použito tvrzení o "nezničitelnosti / unbrickable"; ačkoliv zápis do Banky 2 ponechává tovární Banku 1 jako záchranu, práce s flash pamětí vždy nese zbytkové riziko a vyžaduje UART.
> 3. Aktuální a opravená technická dokumentace se nachází v hlavním [README.md](../../README.md) a [README_CZ.md](../../README_CZ.md).

---

# Tenda BE6L Pro V1.0 – OpenWrt Wi-Fi 7 (802.11be) Dual-Bank Vydání (CZ)

Kompletní, otestovaný a bezpečný návod na instalaci a předpřipravené binárky **OpenWrt** pro Wi-Fi 7 router **Tenda BE6L Pro V1.0** (Airoha AN7563PT + MediaTek MT7992).

---

## ⚠️ Spolupráce s AI, transparentnost a prohlášení o možných chybách

> [!CAUTION]
> **Důležité upozornění ohledně zapojení AI a možných chyb:**
> 
> 1. **Kdo jsem:** Nejsem profesionální vývojář embedded Linuxu ani programátor nízkoúrovňového kódu. Jsem nadšený majitel hardwaru, správce domácího labu a fanda otevřeného softwaru.
> 2. **Vývoj řízený s pomocí AI:** Veškerá analýza hardwaru, reverzní inženýrství U-Bootu, automatizační Python skripty, úpravy Device Tree a testování v tomto projektu vznikly a byly řízeny v aktivní spolupráci s **Google DeepMind Antigravity AI**.
> 3. **AI i lidé mohou chybovat:** Jazykové modely umělé inteligence i lidé **mohou vygenerovat chyby, přehlédnout okrajové stavy nebo způsobit neočekávané chování**. Přestože každý krok, skript i obraz v tomto repozitáři byl opakovaně otestován a ověřen na reálném fyzickém kusu Tenda BE6L Pro V1.0, **veškeré postupy, skripty a soubory používáte výhradně na vlastní nebezpečí**.
> 4. **Zřeknutí se záruky (AS IS):** Veškeré materiály jsou poskytovány **„TAK, JAK JSOU“, BEZ JAKÉKOLIV ZÁRUKY**. Otevírání šasi routeru, manipulace se sériovou linkou a zápis do flash paměti nesou riziko poškození hardwaru. Před jakýmkoliv zásahem vždy důsledně proveďte zálohu tovární flash paměti (zejména oddílů Factory a ART s kalibrací Wi-Fi).

---

## 🙏 Poděkování a autorství

> [!IMPORTANT]
> **Obrovský dík a uznání patří vývojáři [@ptpt52](https://github.com/ptpt52) (hlavnímu autorovi projektu [X-WRT](https://github.com/x-wrt/x-wrt))!**
> 
> Veškerou podporu čipové sady Airoha AN7563, ovladačů pro Wi-Fi 7 MediaTek MT7992/MT7996 a počáteční integraci do OpenWrt vyvinul a publikoval **ptpt52** ve svých repozitářích:
> * [ptpt52/openwrt (airoha-master větev)](https://github.com/ptpt52/openwrt)
> * [x-wrt/x-wrt](https://github.com/x-wrt/x-wrt)
> 
> Tento repozitář přímo navazuje na skvělou práci **ptpt52**. Náš přínos pro komunitu spočívá v:
> 1. **Bezpečné Dual-Bank metodě:** Způsob instalace do **Banky 2**, přičemž původní tovární firmware v **Bance 1** zůstává 100% nedotčen jako trvalá záchranná brzda (router je prakticky nezničitelný).
> 2. **Reverzním inženýrství hlavičky `God1`:** Příprava FIT obrazů s A/B bootflagem pro nativní start z U-Bootu.
> 3. **Rozšíření úložiště:** Využití Banky 3 pro zvětšení oddílu `/overlay` na **35+ MiB volného místa** pro balíčky `opkg`/`apk`.
> 4. **Hotových binárkách pro komunitu:** Vše sestaveno s webovým rozhraním LuCI, akcelerací `kmod-natflow` a plným 160MHz Wi-Fi 7.

---

## 🚀 Parametry sestavení

* **Verze OpenWrt:** OpenWrt SNAPSHOT (jádro Linux 6.18.52).
* **Webové rozhraní:** LuCI předinstalováno (`http://192.168.1.1`).
* **Wi-Fi 7 (802.11be / EHT):**
  * 2.4 GHz: EHT20, 2×2 MIMO
  * 5 GHz: **EHT160 (160 MHz)**, 2×2 MIMO, podpora WPA3-SAE i WPA2-PSK.
* **Porty:** 1× 2.5 Gbps (WAN/LAN1) + 3× 1 Gbps (LAN1–LAN3).
* **Akcelerace:** `kmod-natflow` fast-path routing.
* **Úložiště:** 6,8 MB SquashFS ROM + **33,7 MB volného zapisovatelného UBIFS overlay**.

---

## 📖 Návod k instalaci

### Metoda 1: Bezpečný test v RAM (bez zápisu do flash)
1. Nastavte IP síťové karty PC na `192.168.1.66` (maska `255.255.255.0`).
2. Spusťte TFTP server na PC se souborem `tenda_be6l_pro_openwrt_initramfs.bin`.
3. Připojte UART (115200 8N1: GND, TX, RX) a při zapnutí držte `Ctrl+C`.
4. V konzoli U-Bootu (`ECNT>`):
   ```text
   setenv tftpblocksize 1024
   tftpboot 0x88000000 tenda_be6l_pro_openwrt_initramfs.bin
   bootm 0x88000000
   ```
5. Systém nabootuje do RAM. Po vypnutí napájení se router vrátí do továrního stavu.

---

### Metoda 2: Trvalý zápis do Banky 2 (Doporučeno – nezničí tovární zálohu!)
1. Připravte soubory `openwrt_rootfs_bank2.ubi` a `openwrt_kernel_bank2.bin` do kořene TFTP serveru na `192.168.1.66`.
2. Zastavte bootloader přes UART klávesami `Ctrl+C` na promptu `ECNT>`.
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

6. **Restart do nového OpenWrt:**
   ```text
   reset
   ```

---

### Metoda 3: Aktualizace z existujícího OpenWrt / X-WRT (Sysupgrade)
V LuCI webovém rozhraní v menu `Systém` ➔ `Zálohování / Flashování firmwaru` vyberte soubor `tenda_be6l_pro_openwrt_sysupgrade.bin` a potvrďte.

---

## 🚀 Výkonnostní benchmark WireGuard VPN

Provedli jsme podrobný kryptografický zátěžový benchmark měřící reálný strop SoC **Airoha AN7563PT** (Dual ARM Cortex-A53 @ 1.0 GHz, 32-bit armv7l) proti 16-jádrovému serveru v Proxmoxu (`iperf3` přes in-kernel WireGuard ChaCha20-Poly1305):

| Testovací scénář | Počet streamů | Reálná propustnost (Bitrate) | Poznámka |
| :--- | :--- | :--- | :--- |
| **Nešifrovaný LAN Baseline** | 1 Stream TCP | **942 Mbps** (drátové maximum) | Limit 1 Gbps rozhraní |
| **WireGuard Dešifrování (Ingress / Download)** | 1 Stream TCP | **423 Mbps** (420 Mbps přijato) | Saturace krypto jádra |
| **WireGuard Šifrování (Egress / Upload)** | 1 Stream TCP | **335 Mbps** (334 Mbps přijato) | Saturace krypto jádra |
| **WireGuard Multi-Stream (Dual-Core Decrypt)** | 4 Streamy TCP | **403 Mbps** | Rozloženo na obě jádra |
| **WireGuard Multi-Stream (Dual-Core Encrypt)** | 4 Streamy TCP | **314 Mbps** | Rozloženo na obě jádra |
| **WireGuard UDP @ 200 Mbps** | 1 Stream UDP | **200 Mbps** | **0,023 ms jitter**, **0,0027% ztráta paketů** |
| **WireGuard UDP @ 350 Mbps** | 1 Stream UDP | **349 Mbps** | **0,015 ms jitter**, **0,14% ztráta paketů** |

> [!TIP]
> Procesor Airoha AN7563PT bez zaváhání dosahuje **přes 420 Mbps šifrované propustnosti WireGuard** s mikrosekundovým jitterem, což s velkou rezervou pokrývá potřeby běžných 300–400 Mbps domácích i firemních optických linek.

---

## 📄 Licence
Tento projekt i samotný OpenWrt podléhají licenci **GPL-2.0**.

