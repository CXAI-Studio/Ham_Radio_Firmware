# 业余无线电固件归档 · Amateur Radio Firmware Archive

[English](README.md) | **简体中文**

![sites](https://img.shields.io/badge/official%20sites-10-blue) ![products](https://img.shields.io/badge/products-196-informational) ![files](https://img.shields.io/badge/files-445-informational) ![size](https://img.shields.io/badge/size-5.34%20GB-lightgrey) ![integrity](https://img.shields.io/badge/integrity-0%20corrupted-brightgreen)

> 从 7 家业余无线电厂商的**官方站点**抓取的电台固件、固件升级说明书与配套编程/烧录软件。 共 **10 个站点目录、196 个产品文件夹、445 个文件（约 5.34 GB）**。 每个产品一个独立文件夹，文件夹名即官方产品名；凡厂商同时运营「本国站 / 全球站」的， **两站分别保存、互不合并**。

* * *

## 目录

-   [数据总览](#%E6%95%B0%E6%8D%AE%E6%80%BB%E8%A7%88)
-   [站点一览](#%E7%AB%99%E7%82%B9%E4%B8%80%E8%A7%88)
-   [目录结构](#%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)
-   [每个产品文件夹里有什么](#%E6%AF%8F%E4%B8%AA%E4%BA%A7%E5%93%81%E6%96%87%E4%BB%B6%E5%A4%B9%E9%87%8C%E6%9C%89%E4%BB%80%E4%B9%88)
-   [版本策略：日本站与国际站为什么分开](#%E7%89%88%E6%9C%AC%E7%AD%96%E7%95%A5%E6%97%A5%E6%9C%AC%E7%AB%99%E4%B8%8E%E5%9B%BD%E9%99%85%E7%AB%99%E4%B8%BA%E4%BB%80%E4%B9%88%E5%88%86%E5%BC%80)
-   [免责声明与版权](#%E5%85%8D%E8%B4%A3%E5%A3%B0%E6%98%8E%E4%B8%8E%E7%89%88%E6%9D%83)
-   [相关文件](#%E7%9B%B8%E5%85%B3%E6%96%87%E4%BB%B6)

* * *

## 数据总览

| 站点目录 | 厂商 / 站点性质 | 产品数 | 文件数 | 大小 |
| --- | --- | --- | --- | --- |
| `ICOM_Japan/` | ICOM 日本国内站 | 47 | 49 | 221.1 MB |
| `ICOM_International/` | ICOM 全球站（English） | 44 | 55 | 242.2 MB |
| `Yaesu_Japan/` | 八重洲無線 日本站 | 25 | 56 | 248.6 MB |
| `Yaesu_International/` | Yaesu 国际站 | 18 | 92 | 1032.0 MB |
| `Kenwood_Japan/` | ケンウッド 日本站 | 19 | 34 | 836.4 MB |
| `Kenwood_International/` | KENWOOD 全球站 | 17 | 36 | 833.4 MB |
| `FlexRadio/` | FlexRadio（美国，单一站点） | 5 | 15 | 1519.9 MB |
| `Lab599/` | Lab599（俄罗斯，单一站点） | 2 | 6 | 2.5 MB |
| `EXPERT_Electronics/` | Expert Electronics / SunSDR | 1 | 2 | 155.7 MB |
| `Elecraft_US/` | Elecraft（美国，单一站点） | 18 | 100 | 378.9 MB |
| **合计** | **10 个站点目录** | **196** | **445** | **5.34 GB** |

> 文件数不含各文件夹内的 `SOURCE.txt`；加上 196 份出处说明，磁盘上共 **641 个文件**。 逐产品的完整清单见 **[INDEX.zh-CN.md](INDEX.zh-CN.md)**。

按格式分布：

| 格式 | 数量 | 说明 |
| --- | --- | --- |
| `.zip` | 266 | 厂商固件包（多数内含刷写程序与说明） |
| `.pdf` | 75 | 固件升级说明书、发布说明 |
| `.exe` | 31 | 刷写/编程工具、Windows 版固件包 |
| `.hex` | 26 | Elecraft 裸固件镜像（Intel HEX） |
| `.rtf` | 14 | Elecraft 官方 release notes |
| `.gz` / `.tar` | 14 | Elecraft Linux 版 loader |
| `.msi` | 2 | FlexRadio SmartSDR 安装包 |
| `.bin` / `.fw` / `.txt` / `.sha256` | 17 | 镜像、Lab599 固件、校验文件等 |

## 站点一览

厂商区分「本国站 / 全球站」的，两站都抓、且**不合并**：

| 厂商 | 本国 / 日本站 | 国际 / 全球站 |
| --- | --- | --- |
| ICOM | `https://www.icom.co.jp/` （J 版固件） | `https://www.icomjapan.com/` （E 版固件）¹ |
| Yaesu | `https://www.yaesu.com/jp/` → `https://connect.yaesu.com/` | `https://yaesu.com/` |
| Kenwood | `https://www.kenwood.com/jp/` （J 版固件） | `https://www.kenwood.com/i/products/info/amateur/` （E 版固件） |
| FlexRadio | — | `https://www.flexradio.com/` （美国厂商，仅此一站） |
| Lab599 | — | `https://www.lab599.com/` （俄罗斯厂商，仅此一站） |
| EXPERT | — | `https://eesdr.com/` （Expert Electronics，俄/英双语同站） |
| Elecraft | — | `https://elecraft.com/` + `https://ftp.elecraft.com/` （美国厂商，仅此一站） |

¹ `www.icom.co.jp/world/` 会 302 跳转到 `www.icomjapan.com`，因此后者就是 ICOM 的官方全球站。

## 目录结构

```
.
├── ICOM_Japan/<产品名>/
├── ICOM_International/<产品名>/
├── Yaesu_Japan/<产品名>/
├── Yaesu_International/<产品名>/
├── Kenwood_Japan/<产品名>/
├── Kenwood_International/<产品名>/
├── FlexRadio/<发行包名>/
├── Lab599/<产品名>/
├── EXPERT_Electronics/<发行包名>/
├── Elecraft_US/<产品名>/
├── README.md                # 英文说明（主文件）
├── README.zh-CN.md          # 中文说明（本文件）
├── INDEX.md / INDEX.zh-CN.md # 逐产品完整清单（英文 / 中文）
├── LICENSE
├── .gitattributes           # Git LFS 规则.
```

产品文件夹名使用官方名称，其中路径非法字符（`/`）替换为 `_`，例如：

-   `IC-7100/IC-7100M/IC-7100S` → `IC-7100_IC-7100M_IC-7100S`
-   `TS-590SG/DG/VG` → `TS-590SG_DG_VG`
-   Yaesu `FTM-400XD/XDHFTM-400D/DH` → `FTM-400XD_XDHFTM-400D_DH`

## 每个产品文件夹里有什么

| 类别 | 内容示例 |
| --- | --- |
| **固件** | ICOM `705J140.zip`（内含 `705J140.dat`）、Yaesu `FT-991A_MAIN_V0207.zip`、Kenwood `TS-890_V107.zip`、Elecraft `fmcu0302.hex`、Lab599 `mtrx1.31.02.fw`、FlexRadio `SmartSDR_v4.3.19_x64.msi` |
| **固件升级说明书** | Yaesu `*Firmware*Ver_Up*Manual*.pdf`、`*Updating*Instruction*`；Elecraft `*fwnotes.rtf`；Lab599 `*-Changelog-EN.txt`；Kenwood 更新页正文 |
| **编程 / 烧录软件** | ICOM `CS-*`、`*FirmUtil*`；Yaesu `ADMS-*`、`PCC-*`、`PEC-9000`、`PCTOOL`；Kenwood `ARCP-*`（控制）、`MCP-*`（记忆编程）；Elecraft `*_Utility_Setup_*.exe`（loader）；Lab599 `Lab599-TRX-Firmware-Update-*.zip` |
| **`SOURCE.txt`** | 官方页面 URL、版本、日期，以及**页面上全文抓取的更新内容与刷机步骤** |

`SOURCE.txt` 是一等公民：ICOM 与 Expert Electronics 的固件包内不含任何说明文档， 刷机流程只存在于网页上，因此这些文件夹的可用信息全部依赖该文件。

## 版本策略：日本站与国际站为什么分开

同一型号在两个站点提供的固件**通常是不同的**，所以未做任何合并或去重：

| 型号 | 日本站 | 国际站 |
| --- | --- | --- |
| ICOM IC-705 | `705J140.zip` | `705E140.zip` |
| Kenwood TS-590SG | `TS-590G_V107J.zip` | `TS-590G_V107E.zip` |
| Yaesu FT-991A | MAIN + DSP + TFW + PCTOOL | MAIN + DSP + TFW |

两站提供的**机型集合**也不一致。例如 Kenwood 日本站：

-   TS-2000 只提供 `ARCP-2000` 控制软件，无主固件包；
-   TM-V71 只提供 `MCP-2A`，无主固件；
-   TH-K20/K40 只提供 `MCP-5A`；

而这几款在国际站另有主固件包。反过来，国际站部分机型（如 TH-D74）固件已下架。

## 免责声明与版权

-   所有固件、软件、文档的**版权归各厂商所有**（ICOM / JVCKENWOOD / Yaesu Musen / FlexRadio Systems / Lab599 / Expert Electronics / Elecraft）。本仓库不做任何权利主张，仅用于**固件保存、修复老设备与版本追溯**。
-   固件**刷写有风险**（变砖、失去保修、违反当地无线电法规）。请先阅读厂商说明并自行确认机型、 地区版本与频率法规；因使用本存档造成的任何后果由使用者自负。
-   若厂商或权利人认为本仓库中的任何内容不宜公开，请提 issue，会立即移除。
-   采集脚本与说明文字的授权见 [LICENSE](LICENSE)（MIT，仅覆盖 `README.md`、`README.zh-CN.md`、 `INDEX.md`、`INDEX.zh-CN.md`；产品文件夹内的固件与文档不受该许可证约束）。

## 相关文件

-   **[INDEX.zh-CN.md](INDEX.zh-CN.md)** — 逐产品完整清单（10 个站点、196 行，含每个产品的文件数与该站官方入口）
-   **[.gitattributes](.gitattributes)** — Git LFS 规则（大二进制走 LFS）
-   **[LICENSE](LICENSE)** — 脚本 MIT；固件版权归厂商