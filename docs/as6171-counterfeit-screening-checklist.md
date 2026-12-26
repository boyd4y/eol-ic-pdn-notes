# Practical SAE AS6171 & IDEA-STD-1010B Anti-Counterfeit Screening Checklist

When purchasing obsolete or allocation-constrained ICs outside franchised distribution, testing scope must match **package type**, **programmable memory presence**, and **end-product criticality**.

---

## Package-Specific Verification Matrix

| Component Type | Mandatory Baseline Tests | High-Value / Regulated Add-Ons | Primary Failure Modes Caught |
|---|---|---|---|
| **QFP / SSOP / SOIC** (e.g., `CY7C68013A`, `ADSP-21065L`, `TLE6250G`) | 200x EVI, Heated Acetone Swab, Real-Time X-Ray, XRF RoHS, Lead Coplanarity (`<0.08mm`) | Sample Decapsulation, Analog V-I Curve Trace, Solderability (J-STD-002) | Blacktopping, `-C` to `-I` remarking, bent/re-tinned leads, wrong die |
| **FBGA / PBGA FPGAs & DSPs** (e.g., Spartan-3 FBGA-484/676, SHARC PBGA) | 200x EVI, Heated Acetone Swab, High-Mag BGA X-Ray (die + ball voiding), XRF Ball Alloy, MSL-3 Bake Verification | Acoustic Microscopy (CSAM) for delamination, Sample Decapsulation | Re-balled scrap pulls, SnPb mixed into RoHS, density up-marking, popcorn cracking |
| **Non-Volatile CPLDs / Flash MCUs** (e.g., `XC9500XL`, CoolRunner-II, Spartan-3AN, `LM3S`) | All baseline tests **PLUS JTAG `IDCODE` Read & Blank-Check** | Functional / parametric bench test | Pulled chips with pre-programmed or locked internal flash |
| **QFN / DFN Packages** (e.g., `CY7C68013A-56LTXI`) | 200x EVI (underside thermal pad & perimeter pads), Acetone Swab, X-Ray, XRF, MSL-3 Dry-Pack Check | Solderability & Decapsulation | Oxidized bottom pads, pulled/re-tinned thermal slugs, moisture damage |

---

## Pass / Fail Acceptance Criteria Quick Reference

1. **External Visual Inspection (AS6171/2 & IDEA-STD-1010B)**:
   - Consistent package dimensions, uniform mold texture (no sanding marks across top surface), matching underside country-of-origin / mold cavity marks, clean non-oxidized leads/balls.
2. **Mark Permanency (MIL-STD-883 Method 2015 / AS6171/2)**:
   - Zero ink/coating transfer onto cotton swab during heated acetone / mineral-spirit rub; no ghost markings revealed underneath.
3. **Real-Time X-Ray (AS6171/5)**:
   - Identical die outline, die-attach pad geometry, and gold/copper bond-wire fanout across all sampled units; no broken bond wires or anomalous BGA voids.
4. **XRF Elemental Screening (AS6171/3 & IEC 62321)**:
   - RoHS parts must verify `Pb < 1000 ppm` across sampled leads/solder balls.
5. **Traceability & Packaging Check**:
   - Inspect MSL level label, Humidity Indicator Card (HIC), desiccant, and factory barcode consistency (lot code, date code, quantity, COO).

---

## Five Red Flags in Open-Market Paperwork

- Broker refuses third-party lab testing before final payment release.
- Photos show blurry top-only shots with **no underside mold mark photos** and **no reel/tray label photos**.
- Multiple different mold cavity textures or date codes mixed inside a single "factory sealed" tray.
- Price is 50–70% below prevailing post-LTD market rates on a high-demand industrial `-I` part.
- Broker claims a part is "active" or "obsolete" without being able to cite the manufacturer's official PCN/PDN ID.

---

*See our full lab workflow and download a 3-page specimen SAE AS6171 inspection report PDF at [shortageic.com/quality-testing-lab](https://shortageic.com/quality-testing-lab) and [shortageic.com/quality-testing-lab/sample-report](https://shortageic.com/quality-testing-lab/sample-report).*
