# STRAT-Q & CETRA for the Nigeria National Identity Ecosystem

Evidence-driven governance, risk intelligence and decision assurance for Nigeria's national identity ecosystem.

## Purpose

This repository develops a system-of-systems implementation of:

- **STRAT-Q**: a decision, risk and evidence governance framework;
- **CETRA**: **Claim → Evidence Contract → Train → Review → Adapt**, an iterative process for turning uncertain claims into governed, traceable and revisable knowledge.

The objective is not to describe a single identity product. It is to model how Nigeria's identity authorities, sectoral identifiers, biometric systems, public services, private relying parties, regulations, technologies and operational processes interact.

## Why Nigeria requires an ecosystem model

Nigeria's identity landscape is built around a foundational identity layer led by the National Identity Management Commission (NIMC) and the National Identification Number (NIN), but it also includes major sectoral identity systems and registers such as civil registration, banking and BVN, SIM registration, passports, driver's licences, electoral registration, health, education, social protection, tax, employment and pensions.

The main engineering question is therefore not only **whether NIN exists**, but whether the ecosystem can establish, reuse and contest identity safely across institutional boundaries.

## Current verified baseline

As of 2026-07-21:

1. The official NIMC policy page exposes the **NIMC Act No. 23 of 2007** and a **2024 draft reform text**. The 2024 draft is legislative-development evidence, not enacted law.
2. The Presidency announced that a **NIMC Act 2026** was signed on 2026-06-26 and described its policy direction. The final enacted or gazetted text has not yet been captured in this repository; therefore, the press release cannot be used for clause-level legal analysis.
3. At the launch of the **NINAuth** mobile authentication application on 2025-10-30, the Presidency reported 126,717,316 enrolled individuals and approximately 1.3 million verification hits per day.
4. The World Bank's Nigeria Digital Identification for Development project was approved with an IDA credit equivalent to USD 115 million. World Bank reporting indicates that enrolment grew from 36.9 million in 2020 to about 111.4 million by November 2024.
5. The **BVN** remains the banking-sector biometric identifier. CBN rules require NIN and/or BVN according to account tier and require electronic retrieval of identity information from NIBSS BVN or NIMC NIN databases during onboarding.
6. Nigerian passport workflows perform NIN verification and reuse NIMC-held personal data before biometric passport enrolment.
7. Nigeria's health-insurance enrolment processes require NIN in several programmes.
8. The **Nigeria Data Protection Act 2023** and the Nigeria Data Protection Commission provide the general personal-data protection and redress framework.
9. The Nigeria ID4D programme continued identity-security procurements in 2026, including ID-CERT and Security Operations Centre capabilities.

These statements are the initial evidence baseline, not a declaration that the ecosystem is fully harmonised, accurate, inclusive or operationally mature.

## Questions the repository must answer

- What is the authoritative source of truth for each identity attribute and lifecycle event?
- How are NIN, BVN and sectoral identifiers linked, reconciled, corrected and revoked?
- Which systems perform deduplication, biometric matching, identity proofing and authentication?
- Which organisations own the data, make the decision, bear the risk and handle citizen redress?
- What evidence proves interoperability beyond a policy claim or API connection?
- How are false matches, false rejections, duplicate identities, demographic gaps and data-quality defects governed?
- How are changes propagated across connected systems without creating inconsistent identity states?
- Where do institutional mandates overlap or compete?
- What dependencies create national-scale concentration, cyber-security, sovereignty or vendor-lock-in risk?
- Which use cases create public value, and which may create exclusion, surveillance or disproportionate processing risk?

## Planned repository structure

```text
.
├── README.md
├── docs/
│   ├── research/
│   ├── architecture/
│   ├── governance/
│   ├── use-cases/
│   ├── risks/
│   └── decisions/
├── data/
├── schemas/
├── src/
├── tests/
├── paper/
├── presentations/
└── .github/workflows/
```

## Evidence discipline

Every consequential statement should be represented as a governed object linking its evidence contract, supporting and contradicting sources, assumptions, confidence, affected systems, risks, controls, validation evidence and review history.

The repository distinguishes:

- **Verified fact**: directly supported by an authoritative or primary source;
- **Corroborated fact**: supported by multiple independent credible sources;
- **Reported claim**: attributed but not yet independently verified;
- **Working hypothesis**: useful for modelling but explicitly unconfirmed;
- **Unknown**: evidence is absent, inaccessible, contradictory or obsolete.

## Important open investigations

The following must not yet be treated as established facts:

- the final clause-level content and gazetted status of the NIMC Act 2026;
- the degree to which the 2024 draft was retained, amended or removed in the final 2026 Act;
- the exact production architecture and migration scope associated with MOSIP;
- the current ABIS/AFIS and multimodal biometric vendor topology;
- the exact mapping of biometric data replicated or referenced across NIMC, NIBSS, NCC, NIS, FRSC, INEC and other agencies;
- current identity coverage, uniqueness, authentication success and exclusion metrics by state, sex, age, disability, displacement status and connectivity regime;
- the effective citizen-correction and redress path across interconnected systems.

## Status

**Phase 0 — Evidence baseline and ecosystem discovery.**

The next repository increments will turn this baseline into a traceable institutional map, information-flow architecture, legal-control matrix, use-case catalogue, risk register and executable STRAT-Q/CETRA demonstrator.
