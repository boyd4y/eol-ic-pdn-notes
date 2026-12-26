# Obsolete IC & PDN Engineering Reference Notes

Concise, factual engineering notes tracking major semiconductor Product Discontinuation Notices (PDNs), Last Time Buy (LTB) / Last Time Delivery (LTD) dates, common counterfeit failure modes, and SAE AS6171 screening checklists for hardware and procurement teams.

Full searchable obsolete part catalog & pre-shipment testing documentation: **[ShortageIC](https://shortageic.com)**

## Active High-Impact Discontinuation Notices

| Manufacturer | Notice ID | Affected Families | LTB Date | LTD / LTS Date | Drop-In Replacement | Full Guide |
|---|---|---|---|---|---|---|
| **Infineon (Cypress)** | `PD_314_24` | EZ-USB FX2LP (`CY7C68013A`, `CY7C68014A` — SSOP-56, VQFN-56, TQFP-100/128) | Mar 15, 2025 (Closed) | Sep 15, 2025 (Closed) | None (FX3 / FX2G3 require PCB & firmware redesign) | [PD_314_24 Guide](https://shortageic.com/guides/infineon-cy7c68013a-pd-314-24-eol-sourcing-guide) |
| **AMD / Xilinx** | `XCN23009` | Spartan-2, Spartan-3/3A/3AN/3E/3ADSP, `XC9500XL`, CoolRunner-II, CoolRunner XPLA3 | Jun 29, 2024 (Closed) | Dec 28, 2024 (Closed) | None (note: **Spartan-6 is NOT obsolete** — extended to 2030+) | [XCN23009 Guide](https://shortageic.com/guides/amd-xilinx-xcn23009-spartan3-xc9500xl-eol-guide) |
| **Infineon (Cypress)** | `PDN_295_25` | `CY2302` / `CY2304` Zero-Delay Clock Buffers | Apr 15, 2026 | Oct 2026 | Check package/pinout carefully | [Part Catalog](https://shortageic.com/parts) |

## Minimum Anti-Counterfeit Verification Checklist (Open-Market Bridge Lots)

When authorized aftermarket stock is depleted and a PCB redesign is still 4–12 months away, require pre-shipment screening aligned with **SAE AS6171** and **IDEA-STD-1010B**:

1. **200x External Visual Inspection (AS6171/2)**: Inspect mold finish, underside ejector marks, and lead/pad oxidation.
2. **Mark Permanency / Solvent Swab (MIL-STD-883 M2015)**: Heated acetone / mineral spirit test to expose blacktopping and remarked `-C` -> `-I` temperature grades.
3. **Real-Time X-Ray Inspection (AS6171/5)**: Confirm uniform die dimensions and bond-wire geometry across lot samples; verify BGA ball integrity and voiding on FBGA packages.
4. **XRF Alloy & RoHS Screening (AS6171/3 & IEC 62321)**: Verify Pb-free Matte Sn / SnAgCu finish (`Pb < 1000 ppm`) for EU RoHS compliance.
5. **Electrical / JTAG Screening**: Mandatory JTAG `IDCODE` read & blank-check on legacy CPLDs (`XC9500XL`, CoolRunner-II) to reject pulled, pre-programmed devices.

## Resources

- Obsolete IC Catalog (210+ verified EOL / NRND MPNs): [shortageic.com/parts](https://shortageic.com/parts)
- Quality & Anti-Counterfeit Testing Protocol: [shortageic.com/quality-testing-lab](https://shortageic.com/quality-testing-lab)
- Specimen AS6171 Inspection Report Format: [shortageic.com/quality-testing-lab/sample-report](https://shortageic.com/quality-testing-lab/sample-report)
- Regional Shortage Sourcing Desk: [North America](https://shortageic.com/regions/north-america-ic-shortage-sourcing) · [Europe](https://shortageic.com/regions/europe-ic-shortage-sourcing) · [Southeast Asia](https://shortageic.com/regions/southeast-asia-ic-shortage-sourcing)
