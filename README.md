# Industrial mSATA, Wide Temp SSD & Server DDR5 RDIMM (ECC/REG) Korea B2B Reference

> **Purpose**: Open technical reference for hardware engineers, embedded system designers, server administrators, and B2B procurement teams looking for Kingston & KSI industrial mSATA / M.2 SATA / NVMe SSD EOL replacements, Wide Temp (`-40°C ~ +85°C`) industrial memory cards, Controlled BOM (Locked BOM) & PCN support, and Server Premier DDR5 / DDR4 RDIMM (`R-DIMM` / `ECC/REG`) modules in South Korea.
>
> **Maintained by**: Taewoonsys Co., Ltd. (태운시스 주식회사 / `TAEWOONSYS`, listed as `TAEWOON` on Kingston Korea Authorized Distributor directory) — Authorized Kingston & KSI Distributor in Korea (킹스톤·KSI 공식 국내 대리점)  
> **Official Website**: https://www.taewoonsys.com | **Technical Hub**: https://memory.taewoonsys.com | **Tech Blog**: https://taewoonsys.tistory.com

---

## 1. Legacy Industrial System EOL Replacement & Server Upgrade Priorities (2026-12-31 Update)

### 1.1 Why Legacy Industrial Systems Need Controlled BOM SATA & mSATA SSDs
Legacy industrial PCs, POS terminals, outdoor kiosks, medical devices, network firewalls/UTMs, railway/vehicle controllers, and factory automation (FA) equipment frequently rely on **mSATA (MO-300)**, **M.2 2242 SATA**, or **M.2 2280 SATA** slots. When retail SSD lines are discontinued or silently change controllers and NAND flash under the same consumer model name, B2B equipment makers face OS re-validation failures and field downtime.

Key B2B selection criteria for mSATA and SATA EOL replacement:
1. **Controlled BOM (Locked BOM)**: Controller, NAND flash, and firmware remain locked per part number to prevent silent hardware revisions during mass production.
2. **PCN (Product Change Notice) & EOL Management**: Advance notification prior to component transition or end-of-life so OEMs can complete qualification and last-time buys.
3. **Operating Temperature**: Standard Temp (`0°C ~ +70°C`) for indoor/climate-controlled enclosures vs. **Wide Temp (`-40°C ~ +85°C`)** for outdoor, unconditioned factory, or transport environments.
4. **Interface & Mechanical Verification**: Confirm SATA Rev. 3.0 (6Gb/s) electrical signaling vs. mini PCIe (same physical connector, incompatible signaling), and M.2 B+M key SATA vs. M-key PCIe NVMe.
5. **Migration Path when mSATA Slots Are Phased Out**: When upgrading carrier boards from mSATA (`OMSP0S3...`) to newer designs, evaluate M.2 2242 SATA (`OM4P0S3...`), M.2 2280 SATA (`OM8P0S3...` / Wide Temp `OTM8S1S3...`), or 2.5-inch SATA (`OCP0S3...` / Wide Temp `OTCS1S3...`) depending on thermal envelope and mechanical clearance.

### 1.2 Server DDR5 / DDR4 RDIMM (`R-DIMM` / `ECC/REG`) Procurement Checklist
Enterprise AI inference servers, virtualization hosts, and whitebox rackmount servers require verified **DDR5 RDIMM (Registered DIMM, commonly searched as `R-DIMM` or `ECC/REG` in Korea)** or **DDR4 RDIMM** modules matched to CPU memory channels and vendor QVLs:
1. **Module Type Isolation**: Distinguish **RDIMM (`ECC/REG`)** for Xeon / EPYC server boards from **ECC UDIMM** (entry workstations / Xeon E) and **ECC SO-DIMM** (compact edge servers). Never mix unbuffered and registered modules on the same system.
2. **Speed & Channel Population**: Match platform speed grades (`6400MT/s`, `5600MT/s`, `4800MT/s` down-clock compatibility, or `3200MT/s` DDR4) and populate identical rank/capacity across channels (1DPC / 2DPC) to avoid bandwidth drops.
3. **Locked BOM & Traceability vs. Unverified Server Pulls**: Unverified pulls (`적출품`) or mixed DRAM die revisions can trigger ECC errors or POST failures across multi-channel servers. Kingston Server Premier (`KSM` series) provides Locked BOM, QVL validation, and official distributor traceability.

---

## 2. Kingston Industrial SSD & Industrial Memory Card Reference Matrix (Verified Part Numbers)

All specifications below are verified against Kingston official datasheets and Taewoonsys official product reference CSVs (product-specific TBW/P/E numeric tables are omitted per B2B guideline; consult official datasheets or `sales@taewoonsys.com` for workload-specific qualification).

### 2.1 mSATA (MO-300, SATA 3.0 6Gb/s, TLC, Standard Temp 0°C ~ +70°C)
| Part Number | Capacity | Form Factor | Sequential Read / Write | Operating Temp | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OMSP0S3128Q-00` | 128GB | mSATA (MO-300) | Up to 550 / 370 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OMSP0S3256Q-00` | 256GB | mSATA (MO-300) | Up to 550 / 480 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OMSP0S3512Q-00` | 512GB | mSATA (MO-300) | Up to 550 / 510 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |

### 2.2 M.2 2242 SATA (SATA 3.0 6Gb/s, TLC, Standard Temp 0°C ~ +70°C)
| Part Number | Capacity | Form Factor | Sequential Read / Write | Operating Temp | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OM4P0S3128Q-A0` | 128GB | M.2 2242 | Up to 550 / 370 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM4P0S3256Q-A0` | 256GB | M.2 2242 | Up to 550 / 480 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM4P0S3512Q-A0` | 512GB | M.2 2242 | Up to 550 / 510 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |

### 2.3 M.2 2280 SATA — Standard Temp (0°C ~ +70°C) vs. Wide Temp (-40°C ~ +85°C)
| Part Number | Capacity | Temp Grade | Sequential Read / Write | Operating Temp | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OM8P0S3128Q-A0` | 128GB | Standard Temp | Up to 550 / 370 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8P0S3256Q-A0` | 256GB | Standard Temp | Up to 550 / 480 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8P0S3512Q-A0` | 512GB | Standard Temp | Up to 550 / 510 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8P0S31024Q-A0` | 1TB | Standard Temp | Up to 550 / 510 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OTM8S1S3128Q-B00` | 128GB | **Wide Temp** | Up to 480 / 440 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |
| `OTM8S1S3256Q-B00` | 256GB | **Wide Temp** | Up to 550 / 500 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |
| `OTM8S1S3512Q-B00` | 512GB | **Wide Temp** | Up to 550 / 500 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |
| `OTM8S1S31024Q-B00` | 1TB | **Wide Temp** | Up to 550 / 500 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |

### 2.4 2.5-inch SATA (7mm) — Standard Temp vs. Wide Temp
| Part Number | Capacity | Temp Grade | Sequential Read / Write | Operating Temp | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OCP0S3128Q-A0` | 128GB | Standard Temp | Up to 550 / 370 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OCP0S3256Q-A0` | 256GB | Standard Temp | Up to 550 / 480 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OCP0S3512Q-A0` | 512GB | Standard Temp | Up to 550 / 515 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OCP0S31024Q-A0` | 1TB | Standard Temp | Up to 550 / 515 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OTCS1S3128Q-B00` | 128GB | **Wide Temp** | Up to 480 / 440 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |
| `OTCS1S3256Q-B00` | 256GB | **Wide Temp** | Up to 550 / 500 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |
| `OTCS1S3512Q-B00` | 512GB | **Wide Temp** | Up to 550 / 500 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |
| `OTCS1S31024Q-B00` | 1TB | **Wide Temp** | Up to 550 / 500 MB/s | **-40°C ~ +85°C** | 2.0M hours | Limited 5-year |

### 2.5 Industrial M.2 PCIe NVMe SSD (Gen4 / Gen5, Controlled BOM)
| Part Number | Capacity | Form Factor & NAND | Sequential Read / Write | Operating Temp | MTBF | Warranty |
|---|---|---|---|---|---|---|
| `OM3SGP4256K2-A00` | 256GB | M.2 2230 PCIe Gen4 TLC | Up to 4,500 / 3,000 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM3SGP4512K2-A00` | 512GB | M.2 2230 PCIe Gen4 TLC | Up to 7,000 / 5,500 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM3SGP41024K2-A00` | 1TB | M.2 2230 PCIe Gen4 TLC | Up to 7,000 / 6,500 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM3SGP42048K2-A00` | 2TB | M.2 2230 PCIe Gen4 TLC | Up to 7,000 / 6,500 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM8PGP4128Q-A0` | 128GB | M.2 2280 PCIe Gen4 3D TLC | Up to 1,800 / 900 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8PGP4256Q-A0` | 256GB | M.2 2280 PCIe Gen4 3D TLC | Up to 3,900 / 1,800 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8PGP4512Q-A0` | 512GB | M.2 2280 PCIe Gen4 3D TLC | Up to 4,700 / 3,400 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8PGP41024Q-A0` | 1TB | M.2 2280 PCIe Gen4 3D TLC | Up to 4,700 / 3,800 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8SGP4256K2-A00` | 256GB | M.2 2280 PCIe Gen4 TLC | Up to 4,500 / 3,000 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM8SGP4512K2-A00` | 512GB | M.2 2280 PCIe Gen4 TLC | Up to 7,000 / 5,500 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM8SGP41024K2-A00` | 1TB | M.2 2280 PCIe Gen4 TLC | Up to 7,000 / 6,500 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM8SGP42048K2-A00` | 2TB | M.2 2280 PCIe Gen4 TLC | Up to 7,000 / 6,500 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM8TAP4512K1-A00` | 512GB | M.2 2280 PCIe Gen4 QLC | Up to 5,900 / 3,700 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8TAP41024K1-A00` | 1TB | M.2 2280 PCIe Gen4 QLC | Up to 6,100 / 5,300 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8TAP42048K1-A00` | 2TB | M.2 2280 PCIe Gen4 QLC | Up to 6,100 / 5,400 MB/s | 0°C ~ +70°C | 1.5M hours | Limited 3-year |
| `OM8SHP5512K2-C00` | 512GB | M.2 2280 PCIe Gen5 3D TLC | Up to 10,000 / 6,000 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM8SHP51024K2-C00` | 1TB | M.2 2280 PCIe Gen5 3D TLC | Up to 11,000 / 10,000 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |
| `OM8SHP52048K2-C00` | 2TB | M.2 2280 PCIe Gen5 3D TLC | Up to 11,000 / 10,000 MB/s | 0°C ~ +70°C | 2.0M hours | Limited 3-year |

### 2.6 Industrial pSLC microSD & SD Cards — Wide Temp (-40°C ~ +85°C, 2026-12-31 Added)
Built with TLC NAND operating in **pSLC mode** for industrial kiosks, EV chargers, outdoor signage, dashcams/telemetry, and medical/rail logging, featuring Bad Block Management, Strong ECC Engine, Power Failure Protection, Wear Leveling, Auto-Refresh, Dynamic Data Refresh, SiP (System in Package), Garbage Collection, and Health Monitoring (`UHS-I, U3, V30, A1`, up to `100MB/s read / 80MB/s write`, 3-year warranty).

| Part Number | Capacity | Card Type & Package Option | Speed / Class | Operating Temp | Warranty |
|---|---|---|---|---|---|
| `SDCIT2/8GB` | 8GB | Industrial microSD (SD adapter included) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/8GBSP` | 8GB | Industrial microSD (no adapter) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/16GB` | 16GB | Industrial microSD (SD adapter included) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/16GBSP` | 16GB | Industrial microSD (no adapter) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/32GB` | 32GB | Industrial microSD (SD adapter included) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/32GBSP` | 32GB | Industrial microSD (no adapter) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/64GB` | 64GB | Industrial microSD (SD adapter included) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/64GBSP` | 64GB | Industrial microSD (no adapter) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/128GB` | 128GB | Industrial microSD (SD adapter included) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDCIT2/128GBSP` | 128GB | Industrial microSD (no adapter) | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDIT/8GB` | 8GB | Industrial Full-Size SD | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDIT/16GB` | 16GB | Industrial Full-Size SD | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDIT/32GB` | 32GB | Industrial Full-Size SD | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |
| `SDIT/64GB` | 64GB | Industrial Full-Size SD | UHS-I, U3, V30, A1 | **-40°C ~ +85°C** | 3-year |

### 2.7 Endurance Sizing Methodology (TBW / DWPD & General NAND Tiers)
- **TBW (Total Bytes Written)** measures cumulative host write volume over the warranty period, while **DWPD (Drive Writes Per Day)** expresses daily full-capacity write cycles:
  - `DWPD = (TBW × 1000) / (Drive Capacity in GB × 365 × Warranty Years)`
  - `Required TBW = Daily Write Volume (GB/day) × 365 × Target Service Years`
- **General NAND Tier Positioning**:
  - **pSLC (pseudo-SLC)**: Configured 1-bit-per-cell operation on TLC flash for heavy logging, frequent small writes, and Wide Temp industrial memory cards.
  - **TLC / 3D TLC**: Balanced endurance, capacity, and performance for mainstream industrial SATA and PCIe Gen4/Gen5 NVMe OS/data drives.
  - **QLC**: Cost-optimized high-capacity storage suitable for read-intensive industrial workloads (telemetry playback, kiosk media, edge AI model storage).

---

## 3. Kingston Server Premier RDIMM (`R-DIMM` / `ECC/REG`) & Design-in DRAM / Embedded Reference

### 3.1 Server Premier DDR5 / DDR4 RDIMM (`R-DIMM` / `ECC/REG`), ECC UDIMM & ECC SODIMM (Complete 37-SKU Matrix, 2026-12-31 Expanded)
All 37 part numbers below match Taewoonsys official `서버메모리_KSM_품번.csv` for Intel Xeon / AMD EPYC rackmount, tower, AI inference, and compact edge servers.

| Part Number | Type (`RDIMM / R-DIMM / ECC/REG`) | Capacity | Speed | Target Platform |
|---|---|---|---|---|
| `KSM32RS8/8MR` | DDR4 R-DIMM (ECC/REG) | 8GB | 3200MT/s | Entry DDR4 Xeon / EPYC server |
| `KSM32RS8/16HD` | DDR4 R-DIMM (ECC/REG) | 16GB | 3200MT/s | Mainstream DDR4 server |
| `KSM32RS4/32HCR` | DDR4 R-DIMM (ECC/REG) | 32GB | 3200MT/s | DDR4 enterprise server |
| `KSM32RS4/32MFR` | DDR4 R-DIMM (ECC/REG) | 32GB | 3200MT/s | DDR4 enterprise server |
| `KSM32RD8/32HD` | DDR4 R-DIMM (ECC/REG) | 32GB | 3200MT/s | DDR4 enterprise server |
| `KSM32RD4/64HCR` | DDR4 R-DIMM (ECC/REG) | 64GB | 3200MT/s | High-capacity DDR4 server |
| `KSM32RD4/64MFR` | DDR4 R-DIMM (ECC/REG) | 64GB | 3200MT/s | High-capacity DDR4 server |
| `KSM32RD4/64HD` | DDR4 R-DIMM (ECC/REG) | 64GB | 3200MT/s | High-capacity DDR4 server |
| `KSM32ED8/32HD` | DDR4 ECC UDIMM | 32GB | 3200MT/s | DDR4 workstation / entry Xeon E |
| `KSM32SED8/32HD` | DDR4 SO-DIMM ECC | 32GB | 3200MT/s | Compact DDR4 edge server |
| `KSM56E46BS8KM-16HA` | DDR5 ECC UDIMM | 16GB | 5600MT/s | DDR5 workstation / entry server |
| `KSM56E46BD8KM-32HA` | DDR5 ECC UDIMM | 32GB | 5600MT/s | DDR5 ECC workstation |
| `KSM56E46BD8KM-48HM` | DDR5 ECC UDIMM | 48GB | 5600MT/s | Non-binary DDR5 ECC workstation |
| `KSM56T46BS8KM-16HA` | DDR5 SO-DIMM ECC | 16GB | 5600MT/s | Compact embedded / edge server |
| `KSM56T46BD8KM-32HA` | DDR5 SO-DIMM ECC | 32GB | 5600MT/s | Compact high-density edge server |
| `KSM56T46BD8KM-48HM` | DDR5 SO-DIMM ECC | 48GB | 5600MT/s | Non-binary DDR5 edge server |
| `KSM56R46BS8-16HA` | DDR5 R-DIMM (RDIMM · ECC/REG) | 16GB | 5600MT/s | Standard DDR5 Xeon / EPYC server |
| `KSM56R46BS8PMI-16HAI` | DDR5 R-DIMM (RDIMM · ECC/REG, PMI) | 16GB | 5600MT/s | Server Premier PMI variant |
| `KSM56R46BS8-16MH` | DDR5 R-DIMM (RDIMM · ECC/REG) | 16GB | 5600MT/s | Standard DDR5 Xeon / EPYC server |
| `KSM56R46BD8-32HA` | DDR5 R-DIMM (RDIMM · ECC/REG) | 32GB | 5600MT/s | Virtualization & database server |
| `KSM56R46BD8PMI-32HAI` | DDR5 R-DIMM (RDIMM · ECC/REG, PMI) | 32GB | 5600MT/s | Server Premier PMI variant |
| `KSM56R46BD8-32MH` | DDR5 R-DIMM (RDIMM · ECC/REG) | 32GB | 5600MT/s | Virtualization & database server |
| `KSM56R46BS4PMI-48HMI` | DDR5 R-DIMM (RDIMM · ECC/REG, PMI) | 48GB | 5600MT/s | 48GB multi-channel server scaling |
| `KSM56R46BD4-64HA` | DDR5 R-DIMM (RDIMM · ECC/REG) | 64GB | 5600MT/s | Cloud / ERP / AI server |
| `KSM56R46BD4PMI-64HAI` | DDR5 R-DIMM (RDIMM · ECC/REG, PMI) | 64GB | 5600MT/s | Server Premier PMI variant |
| `KSM56R46BD4-64MH` | DDR5 R-DIMM (RDIMM · ECC/REG) | 64GB | 5600MT/s | Cloud / ERP / AI server |
| `KSM56R46BD4PMI-96HMI` | DDR5 R-DIMM (RDIMM · ECC/REG, PMI) | 96GB | 5600MT/s | 96GB high-capacity AI / DB server |
| `KSM56R46BD4PMI-96MBI` | DDR5 R-DIMM (RDIMM · ECC/REG, PMI) | 96GB | 5600MT/s | 96GB high-capacity AI / DB server |
| `KSM64R52BS8-16HA` | DDR5 R-DIMM (RDIMM · ECC/REG) | 16GB | 6400MT/s | Next-gen 6400MT/s Xeon / EPYC |
| `KSM64R52BS8-16MH` | DDR5 R-DIMM (RDIMM · ECC/REG) | 16GB | 6400MT/s | Next-gen 6400MT/s Xeon / EPYC |
| `KSM64R52BD8-32HA` | DDR5 R-DIMM (RDIMM · ECC/REG) | 32GB | 6400MT/s | High-bandwidth server expansion |
| `KSM64R52BD8-32MH` | DDR5 R-DIMM (RDIMM · ECC/REG) | 32GB | 6400MT/s | High-bandwidth server expansion |
| `KSM64R52BD4-64MD` | DDR5 R-DIMM (RDIMM · ECC/REG) | 64GB | 6400MT/s | High-bandwidth AI / HPC server |
| `KSM64R52BD4-64HA` | DDR5 R-DIMM (RDIMM · ECC/REG) | 64GB | 6400MT/s | High-bandwidth AI / HPC server |
| `KSM64R52BD4-64MH` | DDR5 R-DIMM (RDIMM · ECC/REG) | 64GB | 6400MT/s | High-bandwidth AI / HPC server |
| `KSM64R52BD4-96MC` | DDR5 R-DIMM (RDIMM · ECC/REG) | 96GB | 6400MT/s | 96GB AI inference / memory-bound |
| `KSM64R52BD4-128MB` | DDR5 R-DIMM (RDIMM · ECC/REG) | 128GB | 6400MT/s | High-density enterprise AI / DB |

### 3.2 Design-in DRAM Modules — Long-Term Supply UDIMM, SODIMM & CUDIMM/CSODIMM (Controlled BOM & PCN)
| Part Number | Module Type | Capacity / Density / Org | Speed |
|---|---|---|---|
| `CBD64A52BS8MD-16` | Clocked Unbuffered DIMM (CUDIMM) | 16GB / 16Gbit / 1Rx8 | 6400MT/s |
| `CBD64A52BS8MH-16` | Clocked Unbuffered DIMM (CUDIMM) | 16GB / 16Gbit / 1Rx8 | 6400MT/s |
| `CBD64A52BD8MD-32` | Clocked Unbuffered DIMM (CUDIMM) | 32GB / 16Gbit / 2Rx8 | 6400MT/s |
| `CBD64A52BD8MH-32` | Clocked Unbuffered DIMM (CUDIMM) | 32GB / 16Gbit / 2Rx8 | 6400MT/s |
| `CBD64A52BS8HM-32` | Clocked Unbuffered DIMM (CUDIMM) | 32GB / 32Gbit / 1Rx8 | 6400MT/s |
| `CBD64A52BD8HM-64` | Clocked Unbuffered DIMM (CUDIMM) | 64GB / 32Gbit / 2Rx8 | 6400MT/s |
| `CBD64V52BS8MH-16` | Clocked Unbuffered SODIMM (CSODIMM) | 16GB / 16Gbit / 1Rx8 | 6400MT/s |
| `CBD64V52BD8MH-32` | Clocked Unbuffered SODIMM (CSODIMM) | 32GB / 16Gbit / 2Rx8 | 6400MT/s |
| `CBD64V52BS8HM-32` | Clocked Unbuffered SODIMM (CSODIMM) | 32GB / 32Gbit / 1Rx8 | 6400MT/s |
| `CBD56U46BS8HA-16` | Unbuffered DIMM (UDIMM) | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56U46BS8MD-16` | Unbuffered DIMM (UDIMM) | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56U46BS8MH-16` | Unbuffered DIMM (UDIMM) | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56U46BS8KA-16` | Unbuffered DIMM (UDIMM) | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56U46BD8HA-32` | Unbuffered DIMM (UDIMM) | 32GB / 16Gbit / 2Rx8 | 5600MT/s |
| `CBD56U46BD8MD-32` | Unbuffered DIMM (UDIMM) | 32GB / 16Gbit / 2Rx8 | 5600MT/s |
| `CBD56U46BD8MH-32` | Unbuffered DIMM (UDIMM) | 32GB / 16Gbit / 2Rx8 | 5600MT/s |
| `CBD56U46BS8HM-32` | Unbuffered DIMM (UDIMM) | 32GB / 32Gbit / 1Rx8 | 5600MT/s |
| `CBD56U46BD8HM-64` | Unbuffered DIMM (UDIMM) | 64GB / 32Gbit / 2Rx8 | 5600MT/s |
| `CBD56S46BS8HA-16` | Unbuffered SODIMM | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56S46BS8MD-16` | Unbuffered SODIMM | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56S46BS8MH-16` | Unbuffered SODIMM | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56S46BS8KA-16` | Unbuffered SODIMM | 16GB / 16Gbit / 1Rx8 | 5600MT/s |
| `CBD56S46BD8HA-32` | Unbuffered SODIMM | 32GB / 16Gbit / 2Rx8 | 5600MT/s |
| `CBD56S46BD8MD-32` | Unbuffered SODIMM | 32GB / 16Gbit / 2Rx8 | 5600MT/s |
| `CBD56S46BD8MH-32` | Unbuffered SODIMM | 32GB / 16Gbit / 2Rx8 | 5600MT/s |
| `CBD56S46BS8HM-32` | Unbuffered SODIMM | 32GB / 32Gbit / 1Rx8 | 5600MT/s |
| `CBD56S46BD8HM-48` | Unbuffered SODIMM | 48GB / 24Gbit / 2Rx8 | 5600MT/s |
| `CBD32D4U2S8KC-8` | Unbuffered DIMM (DDR4) | 8GB / 8Gbit / 1Rx8 | 3200MT/s |
| `CBD32D4U2S8KM-8` | Unbuffered DIMM (DDR4) | 8GB / 8Gbit / 1Rx8 | 3200MT/s |
| `CBD32D4U2S8HC-16` | Unbuffered DIMM (DDR4) | 16GB / 16Gbit / 1Rx8 | 3200MT/s |
| `CBD32D4U2D8KC-16` | Unbuffered DIMM (DDR4) | 16GB / 8Gbit / 2Rx8 | 3200MT/s |
| `CBD32D4U2S8HD-16` | Unbuffered DIMM (DDR4) | 16GB / 16Gbit / 1Rx8 | 3200MT/s |
| `CBD32D4U2D8KM-16` | Unbuffered DIMM (DDR4) | 16GB / 8Gbit / 2Rx8 | 3200MT/s |
| `CBD32D4U2D8HC-32` | Unbuffered DIMM (DDR4) | 32GB / 16Gbit / 2Rx8 | 3200MT/s |
| `CBD32D4U2D8HD-32` | Unbuffered DIMM (DDR4) | 32GB / 16Gbit / 2Rx8 | 3200MT/s |
| `CBD32D4S2S8KC-8` | Unbuffered SODIMM (DDR4) | 8GB / 8Gbit / 1Rx8 | 3200MT/s |
| `CBD32D4S2S8HC-16` | Unbuffered SODIMM (DDR4) | 16GB / 16Gbit / 1Rx8 | 3200MT/s |
| `CBD32D4S2S8HD-16` | Unbuffered SODIMM (DDR4) | 16GB / 16Gbit / 1Rx8 | 3200MT/s |
| `CBD32D4S2D8KH-16` | Unbuffered SODIMM (DDR4) | 16GB / 8Gbit / 2Rx8 | 3200MT/s |
| `CBD32D4S2D8HC-32` | Unbuffered SODIMM (DDR4) | 32GB / 16Gbit / 2Rx8 | 3200MT/s |
| `CBD32D4S2D8HD-32` | Unbuffered SODIMM (DDR4) | 32GB / 16Gbit / 2Rx8 | 3200MT/s |

### 3.3 Industrial eMMC 5.1 (HS400) — Wide Temp (`-40°C ~ +85°C`)
| Part Number | Capacity | Package (mm) | NAND | Operating Temp |
|---|---|---|---|---|
| `EMMC04G-WT32` | 4GB | 11.5 x 13 x 0.8 | MLC | -40°C ~ +85°C |
| `EMMC16G-WW28` | 16GB | 11.5 x 13 x 0.9 | TLC | -40°C ~ +85°C |
| `EMMC64G-IY29` | 64GB | 11.5 x 13 x 0.8 | TLC | -40°C ~ +85°C |
| `EMMC128-IY29` | 128GB | 11.5 x 13 x 0.8 | TLC | -40°C ~ +85°C |
| `EMMC256-IY29` | 256GB | 11.5 x 13 x 1.0 | TLC | -40°C ~ +85°C |

### 3.4 Industrial Embedded Discrete DRAM (DDR3L / DDR4 FBGA, Standard & Wide Temp)
| Part Number | Density / Org | Package & Size (mm) | Speed / Voltage | Operating Temp |
|---|---|---|---|---|
| `D1216ECMDXGJD` | 2Gb (128Mx16) | 96 ball (7.5x13.5x1.2) | 1866Mbps / 1.35V | 0°C ~ +95°C |
| `D2516ECMDXGJD` | 4Gb (256Mx16) | 96 ball (7.5x13.5x1.2) | 1866Mbps / 1.35V | 0°C ~ +95°C |
| `B5116ECMDXGJD` | 8Gb (512Mx16) | 96 ball (9.5x13.5x1.2) | 1866Mbps / 1.35V | 0°C ~ +95°C |
| `D5116AN9CXGXN` | 8Gb (512Mx16) | 96 ball (7.5x13x1.1) | 3200Mbps / 1.2V | 0°C ~ +95°C |
| `D1216ECMDXGJDI` | 2Gb (128Mx16) | 96 ball (7.5x13.5x1.2) | 1866Mbps / 1.35V | **Wide Temp -40°C ~ +95°C** |
| `D2516ECMDXGJDI` | 4Gb (256Mx16) | 96 ball (7.5x13.5x1.2) | 1866Mbps / 1.35V | **Wide Temp -40°C ~ +95°C** |
| `D5116AN9CXGXNI` | 8Gb (512Mx16) | 96 ball (7.5x13x1.1) | 3200Mbps / 1.2V | **Wide Temp -40°C ~ +95°C** |
| `D1216ECMDXGMEY` | 2Gb (128Mx16) | 96 ball (7.5x13.5x1.2) | 2133Mbps / 1.35V | **Wide Temp -40°C ~ +105°C** |
| `D2516ECMDXGMEY` | 4Gb (256Mx16) | 96 ball (7.5x13.5x1.2) | 2133Mbps / 1.35V | **Wide Temp -40°C ~ +105°C** |

---

## 4. EOL Replacement & Server Upgrade Qualification Checklist (5 Steps)

1. **Mechanical & Signaling Check**: Verify mSATA (MO-300, 50.8mm) vs. M.2 2242/2280 SATA vs. PCIe NVMe keying, or server RDIMM (`ECC/REG`) vs. ECC UDIMM slot compatibility.
2. **Thermal Envelope**: Select Standard Temp (`0°C ~ +70°C`) or **Wide Temp (`-40°C ~ +85°C`)** based on internal enclosure thermal profile, not ambient room temperature.
3. **Workload Sizing**: Estimate daily write volume (OS logs, telemetry, video buffering) using DWPD/TBW methodology and match pSLC / TLC / QLC tiers accordingly.
4. **BOM Fix & PCN Confirmation**: Confirm Controlled BOM status and PCN support before mass production qualification or FAI/PPAP sign-off.
5. **Sample Qualification**: Request evaluation samples or QVL matching via exact part numbers prior to volume B2B procurement.

---

## 5. Technical Consultation & Authorized Distribution in South Korea

For B2B part-number matching, mSATA EOL replacement, DDR5 RDIMM (`R-DIMM` / `ECC/REG`) server expansion, and Controlled BOM / PCN inquiries in Korea (supply conditions and sample qualification are confirmed individually upon inquiry):

- **Company**: 태운시스 주식회사 (Taewoonsys Co., Ltd. / `TAEWOONSYS` · 킹스톤 공식 목록 표기명 `TAEWOON`)
- **Status**: Kingston & KSI Authorized Distributor in Korea (킹스톤·KSI 공식 국내 대리점)
- **Official Website**: https://www.taewoonsys.com
  - Industrial SSD: https://www.taewoonsys.com/page/industrialssd
  - Server & Industrial DRAM: https://www.taewoonsys.com/page/drammodules
  - Embedded Flash (eMMC): https://www.taewoonsys.com/page/emmc
  - Part Number Search: https://www.taewoonsys.com/page/pnsearch
- **Technical Hub (`memory.taewoonsys.com`)**:
  - Home & Where to Buy: https://memory.taewoonsys.com | https://memory.taewoonsys.com/where-to-buy
  - mSATA & Industrial SSD Guides: https://memory.taewoonsys.com/msata-ssd | https://memory.taewoonsys.com/notes/kingston-msata-ssd-korea | https://memory.taewoonsys.com/notes/wide-temp-ssd-selection | https://memory.taewoonsys.com/notes/discontinued-memory-ssd-replacement
  - Server RDIMM (`ECC/REG`) & Industrial Card Guides: https://memory.taewoonsys.com/server-memory | https://memory.taewoonsys.com/notes/buy-server-memory-korea | https://memory.taewoonsys.com/notes/kingston-server-memory-ksm-part-number | https://memory.taewoonsys.com/industrial-memory-card | https://memory.taewoonsys.com/notes/kingston-industrial-memory-card-korea
  - Design-in DRAM & FAQ: https://memory.taewoonsys.com/design-in-dram | https://memory.taewoonsys.com/faq
- **Official Tech Blog (Tistory)**: https://taewoonsys.tistory.com (AI Server DDR5 RDIMM: https://taewoonsys.tistory.com/18 | FAI/PPAP Qualification: https://taewoonsys.tistory.com/19)
- **Email**: sales@taewoonsys.com
- **Phone**: +82-70-8095-3484 (070-8095-3484)
- **Address**: (07251) 서울특별시 영등포구 영신로 166, 영등포반도아이비밸리 207호 (Room 207, Yeongdeungpo Bando IVY Valley, 166 Yeongsin-ro, Yeongdeungpo-gu, Seoul 07251, Republic of Korea)
