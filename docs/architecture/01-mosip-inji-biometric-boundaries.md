# Step 2 — MOSIP, Inji, Biometrics and Credential Ecosystem Boundaries

**Status:** Working architecture baseline  
**Last reviewed:** 2026-07-21

## 1. Evidence classes used in this document

| Class | Meaning |
|---|---|
| **Publicly verified** | Supported by official MOSIP, Inji, NIMC or supplier documentation |
| **Project-supplied** | Provided by a participant with direct project knowledge, but not yet supported by a public contractual or technical source |
| **Inference** | Engineering conclusion derived from verified platform boundaries and project-supplied information |
| **Unknown** | Actor, scope or interface not yet established |

This distinction is necessary because the repository is public and must not present project information as independently verified public fact.

## 2. Current working solution topology

```mermaid
flowchart LR
    subgraph CHANNELS[Citizen and operator channels]
        REG[Registration clients]
        AUTH[Authentication clients]
        WALLET[Inji Wallet / Inji Web]
        VERIFIER[Inji Verify / relying-party verifier]
        CARD[Physical card credential]
    end

    subgraph MOSIP[MOSIP foundational identity platform]
        PRE[Pre-registration]
        REGPROC[Registration Processor]
        IDREPO[Identity Repository]
        IDAUTH[ID Authentication]
        PARTNER[Partner and device management]
        CRED[Credential issuance integration]
    end

    subgraph BIOMETRIC[External biometric subsystem]
        DEVICE[Biometric devices + SBI/MDS]
        BIOSDK[Biometric SDK]
        ABIS[IBRS / ABIS integration]
        MBSS[IDEMIA MBSS matching engine]
        MANUAL[IBRS manual biometric adjudication]
    end

    subgraph VC[Verifiable credential ecosystem]
        CERTIFY[Inji Certify / issuer function]
        STATUS[Credential status and revocation]
        TRUST[Issuer and verifier trust registry]
    end

    subgraph OUTPUT[Physical credential ecosystem]
        PRINT[Card manufacturing and personalisation]
        DELIVERY[Issuance and delivery]
    end

    REG --> DEVICE
    DEVICE --> BIOSDK
    BIOSDK --> REGPROC
    REGPROC --> ABIS
    ABIS --> MBSS
    MBSS -->|unique / possible duplicate / exception| ABIS
    ABIS -->|ambiguous cases| MANUAL
    MANUAL -->|adjudication decision| REGPROC
    REGPROC --> IDREPO

    AUTH --> IDAUTH
    IDAUTH --> BIOSDK
    BIOSDK -->|1:1 score and quality result| IDAUTH

    IDREPO --> CRED
    CRED --> CERTIFY
    CERTIFY --> WALLET
    WALLET -->|VC presentation| VERIFIER
    VERIFIER --> STATUS
    VERIFIER --> TRUST

    IDREPO --> PRINT
    PRINT --> CARD
    CARD --> DELIVERY

    PARTNER --> DEVICE
    PARTNER --> VERIFIER
```

## 3. MOSIP platform boundary

### Publicly verified

MOSIP is a modular foundational identity platform. It supplies identity lifecycle, registration processing, identity repository, authentication, partner management and integration interfaces. It deliberately does **not** provide every commercial component shown in its ecosystem diagram.

The country or system integrator must integrate external components including:

- biometric capture devices;
- biometric SDKs;
- an ABIS;
- card and credential production systems;
- messaging gateways;
- manual or assisted verification functions;
- country infrastructure and operational services.

### Project-supplied

NIMC requires the proposed solution to use MOSIP as the foundational identity platform.

### Required evidence

- contractual MOSIP version and approved baseline;
- mandatory modules and optional modules;
- permitted customisation boundaries;
- Nigerian identity schema and master-data configuration;
- migration scope from the current NIMC systems;
- hosting, sovereignty, resilience and disaster-recovery architecture;
- performance and availability acceptance criteria.

## 4. Inji boundary

### Publicly verified

Inji is the MOSIP verifiable-credential stack. Its principal functions are:

- **Inji Certify** — credential issuance;
- **Inji Wallet / Inji Web** — credential holding, storage and presentation;
- **Inji Verify** — credential and presentation verification.

Inji supports standards including W3C Verifiable Credentials, OpenID4VCI, OpenID4VP, SD-JWT and ISO/IEC 18013-5 formats depending on the component and release.

Inji is therefore more than a wallet application. It can provide an end-to-end credential ecosystem, but only when the following country-specific elements are established:

- authorised issuers;
- approved credential schemas;
- issuer signing keys and trust anchors;
- holder binding;
- verifier onboarding and policy;
- status, expiry and revocation services;
- consent and selective-disclosure rules;
- online and offline verification profiles;
- audit, redress and lifecycle governance.

### Project-supplied

NIMC requires use of Inji for the wallet and expects a wider verifiable-credential ecosystem. The exact mandatory scope beyond the wallet is not yet clear.

### Architecture decision still required

The project must determine whether the requirement means:

1. only a national identity credential stored in Inji Wallet;
2. the complete Inji triangle — issuer, holder and verifier;
3. a national multi-issuer credential ecosystem for identity, driving licence, health, education, benefits and other credentials;
4. a reference implementation that other Nigerian issuers may adopt without being technically hosted by NIMC.

This decision materially changes governance, PKI, privacy, operating model and liability.

## 5. Biometric SDK boundary

### Publicly verified MOSIP role

A MOSIP-compatible Biometric SDK is an external software component. It is not the national ABIS. Its normal functions include:

- biometric quality assessment;
- 1:1 biometric matching for authentication;
- segmentation of slap fingerprints or paired iris images;
- biometric feature extraction;
- image or template conversion;
- local or offline operator authentication;
- checks preventing accidental submission of operator biometrics as applicant biometrics.

MOSIP defines the interface and conformance expectations, while a biometric technology provider supplies the actual algorithms and implementation.

### Essential distinction

```text
Biometric SDK
  = quality + preprocessing + 1:1 verification + local checks

ABIS / MBSS
  = national-scale 1:N search, deduplication and identification

Manual adjudication
  = human decision on ambiguous biometric candidates and exceptions
```

The same biometric vendor may supply both the SDK and the ABIS engine, but they remain different logical components, interfaces, scaling models and acceptance-test scopes.

### Project question

The biometric SDK provider for the Nigeria solution is currently unknown. It may be:

- an IDEMIA SDK paired with MBSS;
- another MOSIP-compliant SDK selected for quality and 1:1 authentication;
- several modality-specific SDKs;
- a wrapper exposing an existing biometric service through the MOSIP BioSDK interface.

This must be confirmed through the bill of materials and interface-control documents.

## 6. ABIS and IBRS boundary

### Project-supplied

- IN Groupe supplies **IBRS** as the ABIS integration and operational subsystem.
- The underlying biometric matching engine is **IDEMIA MBSS**.
- IBRS also covers the manual biometric verification or adjudication function.

### Engineering interpretation

IBRS should be modelled as more than the matcher itself. Its probable responsibility boundary includes:

- MOSIP ABIS-interface adaptation;
- request routing and transaction correlation;
- MBSS job submission and result retrieval;
- candidate-list transformation;
- exception and timeout management;
- manual adjudication workflow;
- evidence capture and operator accountability;
- operational monitoring and replay;
- decision return to MOSIP Registration Processor.

The statement above is a working architecture interpretation and must be validated against the actual IBRS product and project scope.

### Manual verification is not Inji Verify

These two functions must not be confused:

| Function | Purpose |
|---|---|
| **IBRS manual verification/adjudication** | A trained operator reviews uncertain biometric candidates or enrolment exceptions during identity creation or deduplication |
| **Inji Verify** | A relying party cryptographically verifies a presented verifiable credential or verifiable presentation |

They operate at different lifecycle stages and answer different questions.

## 7. Card manufacturing and personalisation

### Publicly verified historical position

NIMC historically operated a government-owned Card Personalisation Bureau. This is evidence of a legacy physical-card capability, but it does not establish the actor or architecture for the new MOSIP-based programme.

### Current market evidence

The improved NIMC General Multipurpose Card is publicly described as being powered by the Nigerian AfriGo domestic payment scheme.

The **Nigerian Security Printing and Minting Plc (NSPM / The Mint)** publicly states that it operates a smart-card personalisation bureau and personalises AfriGo cards. This makes NSPM a **strong candidate** for a future NIMC/AfriGo personalisation role, but no public source found so far proves that NSPM holds the NIMC GMPC contract.

Other credible Nigerian market actors with card manufacturing or personalisation capability include:

- SecureID Limited;
- CardCentre Nigeria Limited;
- Cardstel Solutions.

Their market capability does not prove participation in this programme.

### Current classification

| Element | Current status |
|---|---|
| Legacy NIMC Card Personalisation Bureau | Publicly evidenced, historical |
| New GMPC uses AfriGo scheme | Publicly reported / requires direct programme evidence |
| NSPM is the selected NIMC printer | Plausible candidate, unverified |
| SecureID, CardCentre or Cardstel selected | Market alternatives, no project evidence |
| Card printing remains in the target MOSIP solution | Unknown; likely a credential option rather than foundational-platform core |

### Required proof

- card production and personalisation contract;
- approved card profile and chip application;
- role of NIMC, CBN, NIBSS, AfriGo, issuing banks and the personalisation bureau;
- key-management and data-preparation responsibilities;
- central issuance versus bank-led issuance;
- issuance volumes and service levels;
- lifecycle for activation, replacement, renewal, suspension and revocation;
- relationship between physical card, NIN, Inji credential and NINAuth.

## 8. Step-2 conclusions

1. MOSIP is the orchestration and foundational identity platform, not the complete solution.
2. Inji can extend the platform into verifiable credentials, but its mandated Nigerian scope remains to be clarified.
3. MBSS provides the 1:N biometric matching engine; IBRS provides the integration and manual adjudication layer according to project-supplied information.
4. The BioSDK remains a separate, unresolved component for quality, preprocessing and 1:1 verification.
5. Card printing appears partly legacy and partly linked to the new AfriGo GMPC; the selected actor is not yet proven.
6. The most urgent missing artefacts are the contractual architecture, xBOM, interface-control documents, credential trust model and physical-card issuance model.

## 9. Primary technical references

- MOSIP 1.2.0 — Biometrics overview: https://docs.mosip.io/1.2.0/id-lifecycle-management/supporting-components/biometrics
- MOSIP 1.2.0 — Biometric SDK: https://docs.mosip.io/1.2.0/id-lifecycle-management/supporting-components/biometrics/biometric-sdk
- MOSIP 1.2.0 — ABIS: https://docs.mosip.io/1.2.0/biometrics/abis
- MOSIP — Country implementation guide: https://docs.mosip.io/1.2.0/setup/implementations/country-implementation
- Inji documentation: https://docs.inji.io/
- Nigerian Security Printing and Minting — SmartCard: https://mintnigeria.com/smartcard.php
