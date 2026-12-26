# PDN Deep Dive: AMD / Xilinx `XCN23009` (Spartan-2/3, XC9500XL, CoolRunner-II)

## Official Discontinuation Summary

- **Notice Reference**: AMD / Xilinx Product Discontinuation Notice `XCN23009` (Rev v1.1, Jan 29, 2024)
- **Discontinued Families**:
  - **FPGAs**: Spartan-2, Spartan-3, Spartan-3A, Spartan-3AN, Spartan-3E, Spartan-3A DSP
  - **CPLDs**: `XC9500XL` (`XC9536XL`, `XC9572XL`, `XC95144XL`, `XC95288XL`), CoolRunner-II (`XC2C...`), CoolRunner XPLA3
- **Last Time Buy (LTB)**: June 29, 2024 (**Closed**)
- **Last Time Ship (LTS)**: December 28, 2024 (**Closed**)
- **Official Drop-In Replacement**: **None** across any `XCN23009` device family.

> **Critical Clarification — Spartan-6 Is NOT Discontinued:**
> `XCN23009` does **not** include Spartan-6. AMD formally extended Spartan-6 lifecycle support through at least **2030+** and 7-Series FPGAs through **2035+**. Verify part families before acting on urgency claims.

---

## Why Legacy Xilinx CPLDs & FPGAs Carry the Highest Counterfeit Risk

ERAI and independent test labs consistently classify legacy Xilinx programmable logic as a **Critical-tier counterfeit target**:

1. **Pre-Programmed / Read-Locked CPLD Pulls**: Desoldered `XC9572XL`, `XC95144XL`, and `XC2C64A` devices are cleaned, re-tinned, and blacktopped. Even if they pass casual visual inspection, they fail in-circuit programming on your SMT line because internal non-volatile flash is already programmed or write/read-protected.
2. **Gate-Density & Temperature Up-Marking**: Lower-density Spartan-2/3 dies (e.g., 50K-gate) or commercial `-C` devices remarked as higher-value 200K-gate or industrial `-I` parts.
3. **Re-Balled FBGA Packages**: Legacy FBGA-320/456/484/676 Spartan-3 FPGAs stripped from scrap telecom/industrial boards and re-balled—often mixing SnPb solder balls into RoHS builds or leaving severe solder-ball voids.

---

## Mandatory Pre-Shipment Screening Protocol

- **200x EVI + Heated Acetone Swab (AS6171/2 & MIL-STD-883 M2015)**: Reject blacktopped tops, mismatched underside mold codes, and inconsistent laser fonts.
- **Real-Time X-Ray Inspection (AS6171/5)**:
  - Verify internal silicon die dimensions match the exact gate density (catches density up-marking immediately).
  - Inspect 100% of FBGA solder balls for missing balls, bridging, and internal voids.
- **XRF Alloy Analysis (AS6171/3 & IEC 62321)**: Confirm Pb-free SAC305 balls or Matte Sn QFP leads (rejects SnPb re-balled pulls).
- **JTAG `IDCODE` Read & Blank-Check (Non-Negotiable for CPLDs / Spartan-3AN)**: Confirms both genuine silicon identity and unprogrammed factory blank state before shipment.
- **Coplanarity Verification**: Mandatory `< 0.08 mm` lead coplanarity check on fine-pitch `PQFP-208` and `TQFP-144` trays.

---

*Full decision matrix & individual OPN specs: [AMD/Xilinx XCN23009 Guide](https://shortageic.com/guides/amd-xilinx-xcn23009-spartan3-xc9500xl-eol-guide) · [XC9572XL-10VQG44I](https://shortageic.com/parts/amd-xilinx/xc9572xl-10vqg44i) · [XC3S200A-4VQG100I](https://shortageic.com/parts/amd-xilinx/xc3s200a-4vqg100i)*
