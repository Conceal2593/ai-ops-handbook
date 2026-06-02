# EU Rep / GPSR Compliance Screening — Worked Example

> This document is a **sanitized reference example** — an abstracted version of a real compliance screening report. Product details, brand, and client identifiers have been genericized; the regulatory analysis and report structure are preserved verbatim because they illustrate the playbook.
>
> Use this as a template for your own EU Responsible Person + GPSR compliance screenings.

**Prepared by:** AcmeOps
**Date:** YYYY-MM-DD
**Reference:** CO-YYYYMMDD-NNN
**Client:** Client A
**Service:** GPSR Compliance & EU Responsible Person

---

## 1. Products Reviewed

| # | Product Family | SKU | Category |
|---|---|---|---|
| 1 | Textile household product — adult variant (embroidered) | ADULT-EMB-SERIES | Adult |
| 2 | Textile household product — adult variant (plain) | ADULT-STD-SERIES | Adult |
| 3 | Textile household product — infant variant (embroidered) | BABY-EMB-SERIES | Baby |
| 4 | Textile household product — infant variant (plain) | BABY-STD-SERIES | Baby |
| 5 | Same as #3 + attached plush toy decoration | BABY-PLUSH-EMB | Baby + plush attachment |
| 6 | Same as #4 + attached plush toy decoration | BABY-PLUSH-DEC | Baby + plush attachment |

**Materials (all products):** natural-fiber exterior (silk/linen/satin), polyester fill, metal hardware. Handmade. Products 5–6 have attached plush toy elements.

**Sales channels:** e-commerce platform + own storefront
**Target markets:** 18 EU member states (DE, FR, IT, ES, NL, BE, AT, PT, IE, DK, FI, SE, CZ, HU, LV, LT, GR, BG)

---

## 2. Findings

### 2.1 Products 1–4: No CE Marking Required

Adult and infant variants **without plush attachments** are functional household items. They are not covered by the Toy Safety Directive (2009/48/EC) and do not require CE marking.

However, products 3–4 are marketed for infant use and must comply with enhanced safety requirements under GPSR (see §3 below).

### 2.2 Products 5–6: Potential Toy Classification — CE Marking Likely Required

Products 5–6 include attached plush toy decorations. Under EU Toy Safety Directive 2009/48/EC, Article 2:

> "Products designed or intended, whether or not exclusively, for use in play by children under 14 years of age."

EU guidance further clarifies:

> "The product does not have to be exclusively intended for playing purposes in order for it to be considered as a toy. For example, a key-ring with a teddy bear attached to it is considered as a toy."

**A textile household item with an attached plush toy follows the same logic.** Products 5–6 are at high risk of being classified as toys by EU market surveillance authorities, which would require:

- Full EN 71 toy safety testing (EN 71-1 mechanical/physical, EN 71-2 flammability, EN 71-3 migration of elements)
- CE marking
- EU Declaration of Conformity under the Toy Safety Directive
- Stricter chemical limits (see §3.2)

**Recommendation:** we strongly advise conducting a formal toy classification assessment for products 5–6 **before** placing them on the EU market. Alternatively, the client may consider removing the plush toy attachment, in which case they reclassify as products 3–4.

### 2.3 Children's Product Risk Assessment Required (Products 3–6)

Under GPSR Article 6(1)(e), product safety assessment must consider "categories of consumers using the product, in particular by assessing the risk for vulnerable consumers such as children."

For products 3–6, a documented risk assessment must address:

| Hazard | What to Assess |
|---|---|
| Small parts | Detachable decorative elements |
| Strangulation | Cord/ribbon lengths exceeding 22 cm |
| Sharp edges | Metal hardware tips and edges |
| Choking | Small decorative elements that could detach |

This risk assessment must be documented in the client's technical file.

---

## 3. Applicable EU Regulations & Required Actions

### 3.1 GPSR — General Product Safety Regulation (EU 2023/988)

| Requirement | Status | Action Required |
|---|---|---|
| EU Responsible Person (Art. 16) | ✅ In progress | Appointment formalized via tripartite agreement |
| Technical documentation (Art. 9) | ⚠️ Incomplete | Complete technical file: per-SKU product descriptions, risk assessment, applicable standards list, manufacturer details |
| Product labelling (Art. 9(6)) | ❌ Gap | Update labels to include: EU Rep name & address, batch/serial number, manufacturer contact, multilingual safety instructions |
| Traceability | ❌ Gap | Add batch number or production date code to all products |
| Declaration of Conformity | 🔄 Pending | AcmeOps issues after all gaps are resolved |

### 3.2 REACH — Chemical Compliance (EU Regulation 1907/2006)

Lab testing required:

| Annex XVII Entry | Substance | Limit | Applies To |
|---|---|---|---|
| Entry 43 | Azo dyes | 30 mg/kg | Textile components |
| Entry 27 | Nickel release | 0.5 μg/cm²/week | Metal hardware |
| — | Formaldehyde | 30 mg/kg (textile); 10 mg/kg (water-based) | Fabric components |

**Additional for products 5–6 (plush attachment):**

| Substance | Limit | Applies To |
|---|---|---|
| Phthalates | 0.1% by weight | Plastic/rubber in childcare articles |
| PAHs | Per REACH Annex XVII | Rubber/plastic components |

**Acceptable labs:** any ISO 17025-accredited laboratory. Test reports should be dated within 24 months.

### 3.3 EU Textile Regulation (1007/2011)

Fiber composition labelling required for products 1–4:

- Exterior fabric: specify composition (e.g. "100% Silk", "100% Linen")
- Filling: specify composition (e.g. "Polyester fiber filling")
- Labels must be in official languages of target EU member states

**Note:** if products 5–6 are classified as toys, they are exempt from textile labelling under Annex V, Item 22.

---

## 4. Action Checklist

### Priority 1 — Must resolve before market entry

| # | Action | Owner | Products |
|---|---|---|---|
| 1 | **Toy classification assessment** for products 5–6 (decide: test for EN 71 compliance, or remove plush attachment) | Client | 5–6 |
| 2 | **Children's safety risk assessment** — document hazard analysis | Client | 3–6 |
| 3 | **REACH chemical testing** — azo dyes, nickel, formaldehyde (+ phthalates/PAHs for 5–6) | Client | All |
| 4 | **Complete technical file** — product descriptions, risk assessment, standards list, manufacturer details | Client | All |

### Priority 2 — Parallel work

| # | Action | Owner | Products |
|---|---|---|---|
| 5 | **Update product labels** — EU Rep info, batch numbers, fibre composition, multilingual care/safety instructions | Client | All |
| 6 | **Sign tripartite agreement** — formalizes EU Rep appointment | All parties | — |

### Priority 3 — After gaps resolved

| # | Action | Owner | Products |
|---|---|---|---|
| 7 | **Compliance verification** — AcmeOps reviews technical file, test reports, label artwork | AcmeOps | All |
| 8 | **EU Rep address activation** — authorize for labels and market placement | AcmeOps | All |
| 9 | **Declaration of Conformity** — issued per product family | AcmeOps | All |

---

## 5. Timeline

| Phase | Duration | Milestone |
|---|---|---|
| Agreement signing | 1 week | Tripartite agreement executed |
| Compliance remediation | 4–8 weeks | Client completes actions 1–5 |
| Verification | 1 week | AcmeOps reviews documentation and labels |
| Activation | Upon verification | EU Rep address authorized for market use |

**Estimated total: 6–10 weeks from agreement signing.**

---

## 6. Important Notes

- **Do not print new labels yet.** Labels must be reviewed before production.
- **Do not use the EU Rep address on any product or listing** until AcmeOps confirms activation in writing.
- Products may continue to be sold in non-EU markets during this process.
- If the client removes the plush attachment from products 5–6, they reclassify to the same category as 3–4, significantly simplifying compliance.

---

*This report is based on EU regulations as of the preparation date. AcmeOps provides compliance guidance as a service coordinator; this report does not constitute legal advice. For formal legal opinions, consult a qualified EU regulatory attorney.*

*AcmeOps — example.com*

---

## Notes for Handbook Readers

This example is included because the **structure** is reusable for any EU Rep / GPSR screening:

1. **Products reviewed** — enumerate with category tags
2. **Findings** — per-product or per-category; flag regulatory ambiguity (§2.2's toy-classification question is the key judgment call in many screenings)
3. **Applicable regulations** — per-regulation, per-requirement, with status and action needed
4. **Action checklist** — bucketed by priority (P1/P2/P3), owner, product scope
5. **Timeline** — phases with durations and milestones
6. **Important notes** — things the client must NOT do before activation

The "priority-bucketed action checklist" pattern is the most valuable part — it converts regulatory analysis into a concrete client-facing plan.
