# 72-Hour Engineering & Procurement PDN Response Playbook

When a Product Discontinuation Notice (PDN) lands in a hardware engineer's or buyer's inbox—or worse, when a contract manufacturer reports zero distributor stock months *after* LTB has already closed—structured triage prevents both line-down stoppages and counterfeit exposure.

---

## Phase 1 (Hours 0–12): Verify the Exact Scope of the PDN

Do not react to a family-level headline. Verify four exact fields from the official manufacturer PDF:

1. **Exact OPN Suffix Match**: Many PDNs only retire one package (e.g., leaded SnPb or PDIP), one temperature grade (`-C` vs. `-I`), or one tape-and-reel option while leaving another suffix active.
2. **Root Cause (Fab Exit vs. Package Consolidation)**:
   - *Wafer fab exit* (e.g., SkyWater exit in Infineon `PD_314_24`): the entire die family is gone forever once LTD closes.
   - *Assembly/package phaseout*: the same die may still be produced in a newer QFN/BGA package.
3. **Hard Dates**: Record both **LTB** (order cutoff) and **LTD/LTS** (final shipment cutoff). Note that authorized distributors often impose an internal LTB cutoff **2–4 weeks earlier** than the OEM's published date.
4. **Drop-In vs. Non-Drop-In Replacement**: Manufacturers frequently list a "suggested replacement" that requires different supply rails, pinouts, or firmware (e.g., FX2LP -> FX3, or Stellaris LM3S -> Tiva TM4C). Treat marketing "migrates to" tables skeptically until an electrical engineer checks the pinout and errata.

---

## Phase 2 (Hours 12–36): Calculate Your True Bridge Horizon

Before committing to either a redesign or a lifetime buy, compute:

```text
Bridge_Demand = Monthly_Run_Rate × (Redesign_Months + Qualification_Months + 3_Month_Buffer) + 5Yr_Service_Spares
```

Typical real-world redesign + qualification timelines:
- **Commercial industrial board (simple logic / buffer)**: 2–4 months
- **FPGA / CPLD / MCU migration (new toolchain + firmware + EMC)**: 6–12 months
- **Medical (IEC 60601 / FDA), Automotive (AEC-Q100 / PPAP), or Aerospace**: 12–24+ months and $100k–$500k+ NRE

---

## Phase 3 (Hours 36–72): Select the Right Sourcing Path

| Path | Best Fit | Lead Time | Key Risk to Control |
|---|---|---|---|
| **1. Authorized LTB / Licensed Aftermarket** (e.g., Rochester Electronics) | Pre-LTB window or regulated defense/medical/aerospace lines | 4–26 weeks (or immediate if licensed stock exists) | Exact temp/package OPN depletion once post-LTD reserves tighten |
| **2. Board Redesign to Active Silicon** | Products with 3+ years of remaining commercial revenue | 4–12+ months | Cannot stop an immediate line-down event |
| **3. Certified Open-Market Bridge Stock** | Line-down recovery, service spares, or 6–24 month bridge during redesign | 24–72 hours sourcing + independent lab test | **Counterfeits, recycled pulls, and commercial-to-industrial remarking** — mitigated only by SAE AS6171 testing |
| **4. Die/Wafer Banking** | Ultra-long lifecycle (>10 years) high-margin equipment | Months to negotiate | Nitrogen storage cost & assembly partner qualification |

---

## Phase 4: Guardrails When Sourcing Post-LTD Open-Market Stock

If Path 3 is required to keep production moving:
1. **Never rely solely on a broker's self-issued Certificate of Conformance (CoC).** A CoC without traceable factory pack labels or independent lab test data provides zero physical protection.
2. **Require lot-level pre-shipment testing** scaled to risk tier (see [SAE AS6171 Checklist](as6171-counterfeit-screening-checklist.md)).
3. **Lock down Date Code & MSL requirements in the PO**: Specify acceptable date code window, MSL dry-pack / bake requirements, and lead-finish RoHS/SnPb compliance upfront.

---

*Related live guides on [ShortageIC](https://shortageic.com): [Infineon PD_314_24 Guide](https://shortageic.com/guides/infineon-cy7c68013a-pd-314-24-eol-sourcing-guide) · [AMD/Xilinx XCN23009 Guide](https://shortageic.com/guides/amd-xilinx-xcn23009-spartan3-xc9500xl-eol-guide) · [Quality Testing Lab](https://shortageic.com/quality-testing-lab)*
