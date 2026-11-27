# Amateur Radio Firmware Archive

**English** | [简体中文](README.zh-CN.md)

![sites](https://img.shields.io/badge/official%20sites-10-blue) ![products](https://img.shields.io/badge/products-196-informational) ![files](https://img.shields.io/badge/files-445-informational) ![size](https://img.shields.io/badge/size-5.34%20GB-lightgrey) ![integrity](https://img.shields.io/badge/integrity-0%20corrupted-brightgreen)

> Radio firmware, firmware-update manuals and matching programmer/flasher software pulled from the **official websites** of seven amateur-radio manufacturers. **10 site directories · 196 product folders · 445 files (about 5.34 GB).** One folder per product, named after the official product name. Where a vendor runs both a domestic and an international site, **both are archived separately and never merged**.

* * *

## Contents

-   [At a glance](#at-a-glance)
-   [The sites](#the-sites)
-   [Repository layout](#repository-layout)
-   [What is inside a product folder](#what-is-inside-a-product-folder)
-   [Two sites, two firmwares](#two-sites-two-firmwares)
-   [Disclaimer and copyright](#disclaimer-and-copyright)
-   [Related files](#related-files)

* * *

## At a glance

| Directory | Vendor / site | Products | Files | Size |
| --- | --- | --- | --- | --- |
| `ICOM_Japan/` | ICOM domestic (Japan) | 47 | 49 | 221.1 MB |
| `ICOM_International/` | ICOM global (English) | 44 | 55 | 242.2 MB |
| `Yaesu_Japan/` | Yaesu Musen (Japan) | 25 | 56 | 248.6 MB |
| `Yaesu_International/` | Yaesu international | 18 | 92 | 1032.0 MB |
| `Kenwood_Japan/` | JVCKENWOOD (Japan) | 19 | 34 | 836.4 MB |
| `Kenwood_International/` | KENWOOD global | 17 | 36 | 833.4 MB |
| `FlexRadio/` | FlexRadio Systems (US, single site) | 5 | 15 | 1519.9 MB |
| `Lab599/` | Lab599 (Russia, single site) | 2 | 6 | 2.5 MB |
| `EXPERT_Electronics/` | Expert Electronics / SunSDR | 1 | 2 | 155.7 MB |
| `Elecraft_US/` | Elecraft (US, single site) | 18 | 100 | 378.9 MB |
| **Total** | **10 site directories** | **196** | **445** | **5.34 GB** |

> File counts exclude the `SOURCE.txt` in each folder. Including the 196 provenance notes the tree holds **641 files**. The per-product listing is in **[INDEX.md](INDEX.md)**.

By file type:

| Type | Count | Notes |
| --- | --- | --- |
| `.zip` | 266 | Vendor firmware packages (most bundle the flasher and instructions) |
| `.pdf` | 75 | Firmware update manuals, release notes |
| `.exe` | 31 | Flashing/programming tools, Windows firmware packages |
| `.hex` | 26 | Elecraft raw firmware images (Intel HEX) |
| `.rtf` | 14 | Elecraft official release notes |
| `.gz` / `.tar` | 14 | Elecraft Linux loaders |
| `.msi` | 2 | FlexRadio SmartSDR installers |
| `.bin` / `.fw` / `.txt` / `.sha256` | 17 | Images, Lab599 firmware, checksums |

## The sites

Where a vendor separates a domestic site from a global one, both were harvested and kept apart:

| Vendor | Domestic / Japan site | International / global site |
| --- | --- | --- |
| ICOM | `https://www.icom.co.jp/` (J firmware) | `https://www.icomjapan.com/` (E firmware)¹ |
| Yaesu | `https://www.yaesu.com/jp/` → `https://connect.yaesu.com/` | `https://yaesu.com/` |
| Kenwood | `https://www.kenwood.com/jp/` (J firmware) | `https://www.kenwood.com/i/products/info/amateur/` (E firmware) |
| FlexRadio | — | `https://www.flexradio.com/` (US vendor, single site) |
| Lab599 | — | `https://www.lab599.com/` (Russian vendor, single site) |
| EXPERT | — | `https://eesdr.com/` (Expert Electronics, RU/EN on one site) |
| Elecraft | — | `https://elecraft.com/` + `https://ftp.elecraft.com/` (US vendor, single site) |

¹ `www.icom.co.jp/world/` 302-redirects to `www.icomjapan.com`, which is therefore ICOM’s official global site.

## Repository layout

```
.
├── ICOM_Japan/<product>/
├── ICOM_International/<product>/
├── Yaesu_Japan/<product>/
├── Yaesu_International/<product>/
├── Kenwood_Japan/<product>/
├── Kenwood_International/<product>/
├── FlexRadio/<package>/
├── Lab599/<product>/
├── EXPERT_Electronics/<package>/
├── Elecraft_US/<product>/
├── README.md                 # English (main)
├── README.zh-CN.md           # Chinese
├── INDEX.md / INDEX.zh-CN.md # full per-product inventory (EN / ZH)
├── LICENSE
├── .gitattributes            # Git LFS rules
```

Folder names use the official product name, with the path-illegal `/` replaced by `_`:

-   `IC-7100/IC-7100M/IC-7100S` → `IC-7100_IC-7100M_IC-7100S`
-   `TS-590SG/DG/VG` → `TS-590SG_DG_VG`
-   Yaesu `FTM-400XD/XDHFTM-400D/DH` → `FTM-400XD_XDHFTM-400D_DH`

## What is inside a product folder

| Category | Examples |
| --- | --- |
| **Firmware** | ICOM `705J140.zip` (containing `705J140.dat`), Yaesu `FT-991A_MAIN_V0207.zip`, Kenwood `TS-890_V107.zip`, Elecraft `fmcu0302.hex`, Lab599 `mtrx1.31.02.fw`, FlexRadio `SmartSDR_v4.3.19_x64.msi` |
| **Update manuals** | Yaesu `*Firmware*Ver_Up*Manual*.pdf`, `*Updating*Instruction*`; Elecraft `*fwnotes.rtf`; Lab599 `*-Changelog-EN.txt`; Kenwood update-page text |
| **Programmer / flasher** | ICOM `CS-*`, `*FirmUtil*`; Yaesu `ADMS-*`, `PCC-*`, `PEC-9000`, `PCTOOL`; Kenwood `ARCP-*` (control), `MCP-*` (memory programming); Elecraft `*_Utility_Setup_*.exe` (loaders); Lab599 `Lab599-TRX-Firmware-Update-*.zip` |
| **`SOURCE.txt`** | Official page URL, version, date, and the **full page text of the update notes and flashing steps** |

`SOURCE.txt` is a first-class citizen: ICOM and Expert Electronics ship no documentation inside their packages at all — the flashing procedure lives only on the web page, so these folders would be useless without it.

## Two sites, two firmwares

The same model usually gets **different** firmware on the two sites, so nothing was merged or de-duplicated:

| Model | Japan site | International site |
| --- | --- | --- |
| ICOM IC-705 | `705J140.zip` | `705E140.zip` |
| Kenwood TS-590SG | `TS-590G_V107J.zip` | `TS-590G_V107E.zip` |
| Yaesu FT-991A | MAIN + DSP + TFW + PCTOOL | MAIN + DSP + TFW |

The **model sets** differ too. On Kenwood’s Japan site, for example:

-   TS-2000 gets only the `ARCP-2000` control software, no main firmware;
-   TM-V71 gets only `MCP-2A`, no main firmware;
-   TH-K20/K40 get only `MCP-5A`;

while the international site does publish main firmware for those models. Conversely, some international downloads are gone — TH-D74’s firmware is the example.

## Disclaimer and copyright

-   All firmware, software and documents remain **copyright of their vendors** (ICOM / JVCKENWOOD / Yaesu Musen / FlexRadio Systems / Lab599 / Expert Electronics / Elecraft). This repository claims no rights over them and exists for **preservation, repair of legacy equipment and version tracing** only.
-   **Flashing is risky** (bricking, voided warranty, breaches of local radio regulations). Read the vendor instructions and confirm the model, region and frequency rules yourself; any consequence of using this archive is your own.
-   If a vendor or rights holder objects to anything here, open an issue and it will be removed.
-   Licensing of the scripts and prose is in [LICENSE](LICENSE) (MIT, covering only`README.md`, `README.zh-CN.md`, `INDEX.md` and `INDEX.zh-CN.md`; the firmware and documents inside the product folders are not covered).
## Related files

-   **[INDEX.md](INDEX.md)** — full per-product inventory (10 sites, 196 rows, with file counts and each site’s official entry point)
-   **[.gitattributes](.gitattributes)** — Git LFS rules for large binaries
-   **[LICENSE](LICENSE)** — MIT for the scripts; firmware stays with the vendors