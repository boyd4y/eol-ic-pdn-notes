# Obsolete IC & Semiconductor PDN Engineering Reference

Practical, vendor-neutral engineering and supply-chain reference notes for navigating semiconductor **Product Discontinuation Notices (PDNs)**, **End-of-Life (EOL)** bridge sourcing, and **SAE AS6171 / IDEA-STD-1010B** anti-counterfeit verification.

Maintained alongside the searchable obsolete IC database & testing protocol at **[ShortageIC](https://shortageic.com)**.

---

## Repository Contents

| Document | What You Will Find |
|---|---|
| [PDN Response Playbook](docs/pdn-response-playbook.md) | 72-hour engineering & procurement workflow: parsing LTB/LTD dates, computing redesign bridge horizon vs. recertification NRE, and avoiding broker panic traps |
| [Deep Dive: Infineon `PD_314_24` (FX2LP)](docs/pdn-deep-dives/infineon-pd-314-24-fx2lp.md) | SkyWater foundry exit for `CY7C68013A` / `CY7C68014A`, why FX3/FX2G3 are not drop-in, remarking risks, and testing protocol |
| [Deep Dive: AMD / Xilinx `XCN23009`](docs/pdn-deep-dives/amd-xilinx-xcn23009.md) | Mass discontinuation of Spartan-2/3, `XC9500XL`, CoolRunner-II — why **Spartan-6 is NOT obsolete**, plus mandatory JTAG blank-check for CPLDs |
| [SAE AS6171 Counterfeit Screening Checklist](docs/as6171-counterfeit-screening-checklist.md) | Package-by-package verification matrix (QFP/SSOP, FBGA, QFN, CPLD/Flash, Automotive Power) and red flags in broker paperwork |
| [Verified PDN Watchlist (CSV)](data/verified-pdn-watchlist.csv) | Machine-readable CSV of 32 verified high-impact obsolete MPNs mapped to official OEM notices and risk tiers |

---

## Quick Glossary: PDN, PCN, LTB, LTD & NRND

| Term | Full Name | What It Actually Means for Your BOM |
|---|---|---|
| **PCN** | Product Change Notification | Fab site move, mold compound change, die shrink, or datasheet update. The part stays active, but regulated medical/automotive builds may need re-qualification. |
| **PDN** | Product Discontinuation Notice | Formal manufacturer End-of-Life (EOL) announcement specifying affected OPNs, Last Time Buy (LTB), and Last Time Delivery/Ship (LTD/LTS) deadlines. |
| **NRND** | Not Recommended for New Designs | Pre-EOL warning. Factory production still runs, but expect a formal PDN within 6–36 months; do not design into new boards. |
| **LTB** | Last Time Buy | Final calendar date to place non-cancelable, non-returnable (NCNR) orders with authorized distributors. Once passed, factory ordering closes. |
| **LTD / LTS** | Last Time Delivery / Last Time Ship | Final date the semiconductor manufacturer ships wafers/packaged units against LTB orders. After LTD, only authorized aftermarket (e.g., Rochester) and open-market stock remain. |

---

## Major Verified Semiconductor PDNs Tracked Here

| Manufacturer | Notice ID | Affected Product Families | LTB / LTD Status | Drop-In Replacement? | Technical Deep Dive |
|---|---|---|---|---|---|
| **Infineon (Cypress)** | `PD_314_24` | EZ-USB FX2LP (`CY7C68013A`, `CY7C68014A` — SSOP-56, VQFN-56, TQFP-100/128) | LTB Mar 15, 2025 · LTD Sep 15, 2025 (**Closed**) | **No** — FX3/FX2G3 require PCB & ARM firmware redesign | [Local Note](docs/pdn-deep-dives/infineon-pd-314-24-fx2lp.md) · [Web Guide](https://shortageic.com/guides/infineon-cy7c68013a-pd-314-24-eol-sourcing-guide) |
| **AMD / Xilinx** | `XCN23009` | Spartan-2, Spartan-3/3A/3AN/3E/3ADSP, `XC9500XL`, CoolRunner-II, CoolRunner XPLA3 | LTB Jun 29, 2024 · LTS Dec 28, 2024 (**Closed**) | **No** — legacy ISE parts have no pin-compatible successor | [Local Note](docs/pdn-deep-dives/amd-xilinx-xcn23009.md) · [Web Guide](https://shortageic.com/guides/amd-xilinx-xcn23009-spartan3-xc9500xl-eol-guide) |
| **Infineon (Cypress)** | `PDN_295_25` | `CY2302` / `CY2304` Zero-Delay Clock Buffers (SOIC-8) | LTB Apr 15, 2026 · LTD Oct 2026 | Verify skew/pinout carefully | [Part Specs](https://shortageic.com/parts/infineon/cy2302sxi-1) |
| **Analog Devices** | `PDN 24_0080` | Legacy SHARC DSPs (`ADSP-21065LKSZ-264`, `ADSP-21065LCWZ-240`) | Discontinued (foundry SRAM process exit) | **No** — requires DSP architecture migration | [Part Specs](https://shortageic.com/parts/analog-devices/adsp-21065lksz-264) |
| **Infineon Technologies** | `PD_205_23` | Automotive CAN Transceivers (`TLE6250G`, `TLE6250GV33`) | Discontinued | `TLE9350` family (requires EMC/ECU verification) | [Part Specs](https://shortageic.com/parts/infineon/tle6250g) |
| **Infineon (Cypress)** | `PCN115096` | Legacy PSoC 1 (`CY8C29466-24PXI`) | Obsolete | **No** | [Part Specs](https://shortageic.com/parts/infineon/cy8c29466-24pxi) |
| **Analog Devices** | `PDN 16_0050` | Legacy 16-bit Fixed-Point DSPs (`ADSP-2181BSTZ-133`) | Obsolete | **No** | [Part Specs](https://shortageic.com/parts/analog-devices/adsp-2181bstz-133) |
| **Texas Instruments** | `PCN 20140630000` | Stellaris Cortex-M3 Ethernet MCUs (`LM3S6965-IQC50-A2`) | Obsolete | **No** (Tiva TM4C requires board/firmware port) | [Part Specs](https://shortageic.com/parts/texas-instruments/lm3s6965-iqc50-a2) |

> **Important Lifecycle Clarification (Avoid Broker FUD):**
> **AMD / Xilinx Spartan-6 is NOT discontinued under `XCN23009`.** AMD officially extended Spartan-6 lifecycle support through at least **2030+** (and 7-Series through **2035+**). Always cross-check urgency claims directly against the official manufacturer notice ID before paying panic spot prices.

---

## Companion Resources

- Searchable 210+ Obsolete & NRND Part Catalog: [shortageic.com/parts](https://shortageic.com/parts)
- Accredited Anti-Counterfeit Testing Protocol (AS6171 / IDEA-STD-1010B): [shortageic.com/quality-testing-lab](https://shortageic.com/quality-testing-lab)
- Specimen 3-Page AS6171 Inspection Report (PDF): [shortageic.com/quality-testing-lab/sample-report](https://shortageic.com/quality-testing-lab/sample-report)
- Regional Shortage Sourcing Desks: [North America](https://shortageic.com/regions/north-america-ic-shortage-sourcing) · [Europe](https://shortageic.com/regions/europe-ic-shortage-sourcing) · [Southeast Asia](https://shortageic.com/regions/southeast-asia-ic-shortage-sourcing)
