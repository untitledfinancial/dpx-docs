---
title: Regulatory Positioning
description: How DPX maps to EU MiCA, SFDR, CSRD, UK FCA/PRA and US GENIUS Act and OCC frameworks, and what DPX does and does not hold (no licence, authorisation or certification) — for institutional holders and counterparties.
---

DPX was designed to meet institutional regulatory requirements across all three major markets. This page summarises the relevant frameworks and DPX's position under each.

---

## European Union

### MiCA — Markets in Crypto-Assets Regulation

MiCA sets authorisation rules for issuers of e-money tokens (EMTs) and asset-referenced tokens (ARTs), and for crypto-asset service providers (CASPs). Its stablecoin titles have applied since 30 June 2024 and the rest since 30 December 2024.

The DPX settlement router settles in stablecoins that other firms issue, such as USDC and EURC, which Circle issues in the EU as e-money tokens under MiCA. DPX does not issue those tokens, hold their reserves or redeem them: redemption is between a holder and the token's issuer. DPX does not hold customer funds, because the payer signs each settlement from their own wallet.

DPX is in **beta** and holds no MiCA authorisation. Whether any part of DPX's service needs CASP authorisation in the EU is a question for EU counsel, and DPX does not claim an exemption. Compliance screening results from the DPX oracles, including the `micaCompliant` field, are automated checks mapped to a framework; they are not a certification, a licence, an authorisation or a legal opinion.

For EU institutions beginning regulatory due diligence, apply via the [beta access page](/beta) to request the current compliance roadmap documentation.

---

### SFDR — Sustainable Finance Disclosure Regulation

EU fund managers with **Article 8** (ESG-promoting) or **Article 9** (ESG-objective) fund designations are required under SFDR Regulatory Technical Standards to:
- Source and disclose **Principal Adverse Impact (PAI)** indicators
- Report sustainability-related information on an ongoing basis
- Align investment processes with stated ESG objectives

DPX's ESG Oracle directly produces the data required for PAI disclosure. The oracle draws from 8 institutional sources across Environmental, Social, and Governance dimensions — including UN SDG human rights and gender equity metrics — and outputs structured data compatible with major LP reporting platforms.

For Article 8 and Article 9 fund managers, the oracle feed eliminates manual PAI data sourcing. All four TCFD pillars are output in machine-readable format.

---

### CSRD — Corporate Sustainability Reporting Directive

CSRD requires **double materiality reporting** — covering both the financial impact of ESG risks on the company *and* the company's impact on the environment and society. Reporting is aligned with ESRS (European Sustainability Reporting Standards).

Large EU companies are subject to CSRD from FY2024 (phased by company size through FY2026). DPX's ESG data output covers both ESRS environmental and social dimensions, including the social sub-indicators most commonly flagged in double materiality gap analyses: human rights, labour rights, gender pay equity, and health.

---

### PSD2 / PSD3 and SEPA Instant

EU payment institutions operating under PSD2 and the updated PSD3 open finance framework face:
- SEPA Instant mandatory adoption (EU Regulation 2024/886 — deadline passed January 2025)
- Cross-border payment cost reduction obligations under G20 roadmap targets
- Enhanced transaction record-keeping under PSD2 Article 94

DPX provides a programmable settlement layer with full on-chain audit trail, designed for compliance with EU payment institution record-keeping requirements. Cross-border settlement costs are reduced measurably from the 6.3% global average toward the G20 target of below 3% by 2027.

---

## United Kingdom

### FCA Regulatory Framework

DPX's architecture is compatible with the FCA's approach to digital asset settlement under the **Financial Services and Markets Act 2023** and FCA Innovation Pathways.

For UK-regulated entities, the FCA Innovation Pathways provides a structured regulatory entry route. FCA-authorised payment institutions and e-money institutions should take their own advice on whether and how they can use DPX settlement infrastructure within the existing regulatory perimeter. DPX is not FCA authorised.

**FCA PSR 2023** — The Payment Systems Regulator's 2023 review sets specific cross-border payment cost reduction targets aligned with UK G20 commitments. UK payment institutions are subject to FCA monitoring on cross-border pricing. DPX settlement directly addresses the PSR cost trajectory.

---

### Bank of England — Stablecoin Rules Under Revision (May 2026)

The Bank of England's proposed stablecoin restrictions — published late 2025 — are currently being revised following significant industry pushback. BofE Deputy Governor Sarah Breeden confirmed in May 2026 that the central bank is actively reconsidering both core elements of the proposal:

**Ownership caps (under revision):**
The proposed temporary limits — £20,000 per individual and £10 million per business per stablecoin — are being reconsidered. The BofE has acknowledged the limits are "cumbersome operationally for a temporary measure" and is open to alternative approaches to achieve its systemic risk objectives.

**Reserve deposit requirement (under revision):**
The proposed requirement for systemic stablecoin issuers to hold ≥40% of backing assets on deposit at the Bank of England (earning no interest) is also under review. The BofE is assessing whether the 40% floor is "overly conservative."

**What this means for DPX:**

| Aspect | Current position |
|---|---|
| UK institutional settlement | DPX is non-custodial — ownership caps apply to stablecoin *holders*, not to settlement infrastructure |
| USDC issuer health | Relaxed reserve requirements reduce GBP stablecoin issuer reserve costs. The DPX Stability Oracle tracks this via the UK 3-month interbank rate (IR3TIB01GBM156N) — BoE rule softening lowers this signal, improving the macro-stress composite for GBP corridors. |
| Enterprise treasury clients | Softening of ownership caps directly expands the addressable UK corporate treasury market |

The BofE consultation remains open. This page will be updated as the revised framework is published. Institutional clients should engage their FCA compliance team for firm-specific guidance during this transitional period.

---

### UK TCFD — Mandatory Reporting

**FCA PS21/24** made TCFD reporting mandatory for:
- UK-listed companies (premium and standard segment) — from 2022
- Large AUM asset managers and FCA-regulated life insurers — from 2022–2023 (phased)
- UK-regulated pension schemes — from 2022

DPX's ESG Oracle outputs all four TCFD pillars — **Governance, Strategy, Risk Management, Metrics & Targets** — in machine-readable format. This eliminates the manual data sourcing step that currently drives compliance costs for most affected institutions.

---

### PRA and Basel III Capital Treatment

Under the **Basel Committee's prudential standard for cryptoasset exposures**, banks classify each cryptoasset exposure into groups for capital purposes. How and when the standard applies depends on the bank's own supervisor (confirm the current UK and US position with your regulator):

| Group | Treatment | Criteria |
|---|---|---|
| **Group 1b** | Existing capital rules, plus an add-on for infrastructure risk | Stablecoin that meets the classification conditions, including a redemption-risk assessment and a regulated, supervised issuer |
| **Group 2b** | 1,250% risk weight | All other cryptoassets |

Group classification is decided by each bank and its supervisor. **DPX does not determine, and does not claim, Group 1b treatment for DPX, USDC, EURC or any other asset.** Your risk team should assess each settlement asset against the Basel classification conditions and your supervisor's rules.

---

## United States

### GENIUS Act — Payment Stablecoins

The GENIUS Act (Public Law 119-27, signed 18 July 2025) applies from **18 January 2027**. It allows only permitted payment stablecoin issuers, approved by a federal regulator or under a certified state regime, to issue payment stablecoins in the US, and it sets reserve, redemption and reporting rules for those issuers. The OCC (October 2026) and the FDIC (December 2026) have issued final rules for the issuers they supervise.

From 18 July 2028, digital asset service providers may not offer or sell to people in the US a payment stablecoin that a permitted issuer did not issue, subject to the Act's rules for foreign issuers. Treasury has proposed rules on foreign-issued stablecoins that may apply from 18 January 2027.

| Point | DPX's position |
|---|---|
| Issuing payment stablecoins | The DPX settlement router does not issue payment stablecoins. It settles in stablecoins issued by others, such as USDC. |
| Permitted issuer status | DPX is not a permitted payment stablecoin issuer. |
| Which stablecoins are permitted | DPX responses do not state that any stablecoin is a permitted payment stablecoin. Check an issuer's approval with its regulator. |
| Service provider rules | Whether DPX is a digital asset service provider under the Act is a question for US counsel. The Act excludes some software and protocol activity; DPX does not claim an exclusion. |
| `geniusCompliant` field | Reports DPX's automated Verification of Payee check. It is not a GENIUS Act determination. |

---

### OCC Interpretive Letters

The OCC issued Interpretive Letter #1174 in January 2021, addressing national banks' authority to hold reserve assets for stablecoin issuers and to use stablecoins and independent node verification networks for payment activities, and later letters on bank crypto-asset activities. These letters concern the banks' own authority.

Whether a particular bank may use DPX depends on that bank's own legal, compliance and risk assessment. DPX provides no legal opinion and has no regulatory clearance of its own.

---

### Circle National Trust — OCC Trust Bank Charter (July 2026)

On July 10, 2026, Circle received final OCC approval to establish Circle National Trust, a national trust bank providing federally-regulated custody for digital assets. The charter is custody-focused — it does not permit deposit-taking or lending — and is designed to eventually bring management of the USDC Reserve under direct OCC oversight.

This does not change USDC's token contract, redemption mechanics, or the Circle Mint on-ramp DPX settles through today.

**What this means for DPX:**

| Aspect | Current position |
|---|---|
| USDC reserve custody | Moving toward direct federal (OCC) oversight — reduces counterparty/custody risk on DPX's primary settlement asset |
| DPX settlement mechanics | Unchanged — same USDC/EURC contracts, same Circle Mint on-ramp |
| Institutional risk assessment | Strengthens the counterparty-risk case for institutions evaluating DPX's USDC-denominated settlement rail |

---

### Basel III — US Implementation

US implementation of the Basel Committee's cryptoasset standard is decided by the US banking agencies, and the implementation status should be confirmed with them. DPX makes no claim about the Basel group classification of any asset.

---

## Cross-Market: ESG Reporting Alignment

DPX's ESG data output is aligned with the reporting frameworks most commonly required across all three markets:

| Framework | Market | DPX Coverage |
|---|---|---|
| TCFD four pillars | UK (mandatory), EU (SFDR RTS), US (voluntary / SEC pending) | ✅ All four pillars, machine-readable |
| SFDR PAI indicators | EU (mandatory for Art. 8/9 funds) | ✅ E, S, G dimensions via 8 institutional sources |
| CSRD / ESRS | EU (mandatory for large companies) | ✅ E and S dimensions, including human rights and gender equity |
| UN PRI | Global (5,000+ signatories) | ✅ ESG data feed compatible with PRI reporting workflows |
| GRI Standards | Global | ✅ Social and governance indicators aligned with GRI 400 series |

---

## Continuous Compliance Monitoring

DPX operates a continuous regulatory intelligence system that monitors major regulatory bodies across all relevant jurisdictions on a daily basis. Covered sources include FATF, FCA, SEC, ECB, BIS/CPMI, FSB, and OFAC.

Each update is classified by relevance to DPX — stablecoin regulation, VASP/FATF Travel Rule developments, AML/KYC requirements, sanctions designations, MiCA technical standards, ESG disclosure rules, and cross-border payment policy. High-severity regulatory changes trigger immediate internal review.

The system maintains a live compliance knowledge base tracking open and resolved gaps across all monitored regulatory areas. This ensures DPX's compliance posture adapts continuously as the regulatory landscape evolves, rather than relying on periodic manual reviews.

### Open Compliance Areas (current)

| Area | Status | Notes |
|---|---|---|
| FATF Travel Rule (Rec. 16) | Automated check live | Verification of Payee runs on every payment through the DPX Compliance Oracle with an on-chain attestation; this is a check, not a regulatory determination |
| MiCA and GENIUS Act status of DPX's service | Counsel review | No authorisation or approval held; DPX does not issue the stablecoins it settles |
| BofE stablecoin rules (UK) | Monitoring | Ownership caps and reserve requirements under active revision — May 2026 |
| OFAC SDN screening | Documented | Institutional integrators required to screen; architecture supports allowlist |
| SFDR PAI reporting format | Roadmap | Data exists; SFDR-formatted output in development |
| CBDC interoperability | Roadmap | Monitoring BIS Project Agorá, mBridge |

For institutional partners requiring a compliance briefing or current gap assessment, use the contact form on the [beta access page](/beta).

---

## Contact

For regulatory due diligence enquiries, legal opinion requests, or to arrange a compliance briefing for your institution's legal or risk team — use the contact form on the [beta access page](/beta).
