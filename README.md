# Industrial mSATA & M.2 SATA SSD EOL Replacement & Controlled BOM Guide (Korea B2B Reference)

> **Purpose**: Open technical reference for hardware engineers, embedded system designers, and B2B procurement teams looking for long-term industrial mSATA / M.2 SATA SSD replacements, Controlled BOM (BOM Fix), PCN (Product Change Notice), and Wide Temp (-40°C to +85°C) specifications in South Korea.
>
> **Maintained by**: Taewoonsys Co., Ltd. (태운시스 주식회사 / `TAEWOONSYS`, listed as `TAEWOON` on Kingston Korea Authorized Distributor directory) — Authorized Kingston & KSI Distributor in Korea  
> **Official Website**: https://www.taewoonsys.com | **Technical Hub**: https://memory.taewoonsys.com

---

## 1. Why Legacy Industrial Systems Need Controlled BOM SATA SSDs

Legacy industrial PCs, POS terminals, outdoor kiosks, medical devices, network appliances, and factory automation (FA) controllers frequently rely on **mSATA (MO-300)**, **M.2 2242 SATA**, or **M.2 2280 SATA** slots. As retail SSD vendors discontinue SATA lines or silently swap controllers and NAND flash under the same model name, B2B equipment makers face OS re-validation failures and field downtime.

Key B2B selection criteria for EOL replacement:
1. **Controlled BOM (Locked BOM)**: Controller, NAND flash, and firmware are locked per part number to prevent silent hardware revisions.
2. **PCN (Product Change Notice) & EOL Management**: Advance notification prior to component transition or end-of-life so OEMs can schedule qualification and last-time buys.
3. **Operating Temperature**: Standard Temp (`0°C ~ +70°C`) for indoor/climate-controlled systems vs. **Wide Temp (`-40°C ~ +85°C`)** for outdoor, industrial floor, or vehicle environments.
4. **Interface & Slot Verification**: Confirm SATA Rev. 3.0 (6Gb/s) pinout compatibility (mSATA vs. mini PCIe; M.2 B+M key SATA vs. M-key NVMe).

---

## 2. Kingston Industrial SATA SSD Reference Matrix (Verified Part Numbers)

All specifications below are based on Kingston Industrial SSD official datasheets.

### 2.1 mSATA (MO-300, SATA 3.0 6Gb/s, TLC, 0°C ~ +70°C)
| Part Number | Capacity | Form Factor | Operating Temp | TBW | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OMSP0S3128Q-00` | 128GB | mSATA (MO-300) | 0°C ~ +70°C | 80TB | 1.5M hours | Limited 3-year |
| `OMSP0S3256Q-00` | 256GB | mSATA (MO-300) | 0°C ~ +70°C | 160TB | 1.5M hours | Limited 3-year |
| `OMSP0S3512Q-00` | 512GB | mSATA (MO-300) | 0°C ~ +70°C | 360TB | 1.5M hours | Limited 3-year |

### 2.2 M.2 2242 SATA (SATA 3.0 6Gb/s, TLC, 0°C ~ +70°C)
| Part Number | Capacity | Form Factor | Operating Temp | TBW | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OM4P0S3128Q-A0` | 128GB | M.2 2242 | 0°C ~ +70°C | 80TB | 1.5M hours | Limited 3-year |
| `OM4P0S3256Q-A0` | 256GB | M.2 2242 | 0°C ~ +70°C | 160TB | 1.5M hours | Limited 3-year |
| `OM4P0S3512Q-A0` | 512GB | M.2 2242 | 0°C ~ +70°C | 360TB | 1.5M hours | Limited 3-year |

### 2.3 M.2 2280 SATA — Standard Temp (0°C ~ +70°C) vs. Wide Temp (-40°C ~ +85°C)
| Part Number | Capacity | Temp Grade | Operating Temp | TBW | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OM8P0S3128Q-A0` | 128GB | Standard Temp | 0°C ~ +70°C | 80TB | 1.5M hours | Limited 3-year |
| `OM8P0S3256Q-A0` | 256GB | Standard Temp | 0°C ~ +70°C | 160TB | 1.5M hours | Limited 3-year |
| `OM8P0S3512Q-A0` | 512GB | Standard Temp | 0°C ~ +70°C | 360TB | 1.5M hours | Limited 3-year |
| `OM8P0S31024Q-A0` | 1TB | Standard Temp | 0°C ~ +70°C | 640TB | 1.5M hours | Limited 3-year |
| `OTM8S1S3128Q-B00` | 128GB | **Wide Temp** | **-40°C ~ +85°C** | 80TB | 2.0M hours | Limited 5-year |
| `OTM8S1S3256Q-B00` | 256GB | **Wide Temp** | **-40°C ~ +85°C** | 160TB | 2.0M hours | Limited 5-year |
| `OTM8S1S3512Q-B00` | 512GB | **Wide Temp** | **-40°C ~ +85°C** | 300TB | 2.0M hours | Limited 5-year |
| `OTM8S1S31024Q-B00` | 1TB | **Wide Temp** | **-40°C ~ +85°C** | 600TB | 2.0M hours | Limited 5-year |

### 2.4 2.5-inch SATA — Standard Temp vs. Wide Temp
| Part Number | Capacity | Temp Grade | Operating Temp | TBW | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OCP0S3128Q-A0` | 128GB | Standard Temp | 0°C ~ +70°C | 80TB | 1.5M hours | Limited 3-year |
| `OCP0S3256Q-A0` | 256GB | Standard Temp | 0°C ~ +70°C | 160TB | 1.5M hours | Limited 3-year |
| `OCP0S3512Q-A0` | 512GB | Standard Temp | 0°C ~ +70°C | 320TB | 1.5M hours | Limited 3-year |
| `OCP0S31024Q-A0` | 1TB | Standard Temp | 0°C ~ +70°C | 640TB | 1.5M hours | Limited 3-year |
| `OTCS1S3128Q-B00` | 128GB | **Wide Temp** | **-40°C ~ +85°C** | 80TB | 2.0M hours | Limited 5-year |
| `OTCS1S3256Q-B00` | 256GB | **Wide Temp** | **-40°C ~ +85°C** | 160TB | 2.0M hours | Limited 5-year |
| `OTCS1S3512Q-B00` | 512GB | **Wide Temp** | **-40°C ~ +85°C** | 300TB | 2.0M hours | Limited 5-year |
| `OTCS1S31024Q-B00` | 1TB | **Wide Temp** | **-40°C ~ +85°C** | 600TB | 2.0M hours | Limited 5-year |

---

## 3. Kingston Server Premier ECC RDIMM & Design-in DRAM / eMMC Reference (2026-12-17 Update)

### 3.1 Server Premier DDR5 / DDR4 ECC RDIMM (Locked BOM, QVL Validated)
| Part Number | Generation & Type | Capacity / Speed | Application |
|---|---|---|---|
| `KSM32RS8/16HD` | DDR4 ECC RDIMM | 16GB / 3200MT/s | Enterprise DDR4 server expansion |
| `KSM32RD4/64HD` | DDR4 ECC RDIMM | 64GB / 3200MT/s | High-capacity DDR4 server memory |
| `KSM56R46BS8-16HA` | DDR5 ECC RDIMM | 16GB / 5600MT/s | Standard 1DPC Xeon / EPYC server |
| `KSM56R46BD8-32HA` | DDR5 ECC RDIMM | 32GB / 5600MT/s | Virtualization & database server |
| `KSM56R46BD4-64HA` | DDR5 ECC RDIMM | 64GB / 5600MT/s | Cloud / ERP enterprise server |
| `KSM64R52BD4-64HA` | DDR5 ECC RDIMM | 64GB / 6400MT/s | High-bandwidth AI / HPC server |
| `KSM64R52BD4-128MB` | DDR5 ECC RDIMM | 128GB / 6400MT/s | High-density enterprise AI / DB server |

### 3.2 Design-in DRAM Modules (Controlled BOM & PCN)
| Part Number | Module Type | Capacity / Org | Speed |
|---|---|---|---|
| `CBD56U46BS8HA-16` | Unbuffered DIMM (UDIMM) | 16GB / 1Rx8 | 5600MT/s |
| `CBD56U46BD8HA-32` | Unbuffered DIMM (UDIMM) | 32GB / 2Rx8 | 5600MT/s |
| `CBD56S46BS8HA-16` | Unbuffered SODIMM | 16GB / 1Rx8 | 5600MT/s |
| `CBD56S46BD8HA-32` | Unbuffered SODIMM | 32GB / 2Rx8 | 5600MT/s |
| `CBD64A52BD8MD-32` | Clocked Unbuffered DIMM (CUDIMM) | 32GB / 2Rx8 | 6400MT/s |

### 3.3 Industrial eMMC 5.1 (HS400) — Wide Temp (`-40°C ~ +85°C`)
| Part Number | Capacity | Package (mm) | NAND | Operating Temp |
|---|---|---|---|---|
| `EMMC04G-WT32` | 4GB | 11.5 x 13 x 0.8 | MLC | -40°C ~ +85°C |
| `EMMC16G-WW28` | 16GB | 11.5 x 13 x 0.9 | TLC | -40°C ~ +85°C |
| `EMMC64G-IY29` | 64GB | 11.5 x 13 x 0.8 | TLC | -40°C ~ +85°C |
| `EMMC128-IY29` | 128GB | 11.5 x 13 x 0.8 | TLC | -40°C ~ +85°C |
| `EMMC256-IY29` | 256GB | 11.5 x 13 x 1.0 | TLC | -40°C ~ +85°C |

---

## 4. EOL Replacement Qualification Checklist (5 Steps)

1. **Mechanical & Keying Check**: Verify physical length (mSATA 50.8mm, M.2 2242 vs. 2280) and SATA signaling support on the motherboard.
2. **Thermal Envelope**: Choose Standard Temp (`0°C ~ +70°C`) or Wide Temp (`-40°C ~ +85°C`) based on enclosure internal temperature, not ambient room temperature.
3. **Workload & Endurance (TBW)**: Estimate daily write volume (OS logs, telemetry, video buffering) against rated TBW.
4. **BOM Fix & PCN Confirmation**: Confirm Controlled BOM status and PCN support before mass production qualification.
5. **Sample Qualification**: Request evaluation samples with exact part numbers prior to volume procurement.

---

## 4. Technical Consultation & Authorized Distribution in South Korea

For B2B part-number matching, sample consultation, and Controlled BOM / PCN inquiries in Korea (pricing, availability, and lead times are confirmed individually upon inquiry):

- **Company**: 태운시스 주식회사 (Taewoonsys Co., Ltd. / TAEWOONSYS · Kingston Where-to-Buy listing: TAEWOON)
- **Status**: Kingston & KSI Authorized Distributor in Korea (킹스톤·KSI 공식 국내 대리점)
- **Official Website**: https://www.taewoonsys.com
- **Technical Hub & FAQ**: https://memory.taewoonsys.com / https://memory.taewoonsys.com/faq
- **Email**: sales@taewoonsys.com
- **Phone**: +82-70-8095-3484
- **Address**: Room 207, Yeongdeungpo Bando IVY Valley, 166 Yeongsin-ro, Yeongdeungpo-gu, Seoul 07251, Republic of Korea
