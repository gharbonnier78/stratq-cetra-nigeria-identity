# Nigeria Identity Ecosystem — Working Context Map

**Status:** Working hypothesis. Connections represent known or plausible operational relationships; they do not imply full database harmonisation, real-time synchronisation or common biometric processing.

```mermaid
flowchart TB
    PERSON[Citizen / Resident / Visitor]

    subgraph FOUNDATIONAL[Foundational identity and civil status]
        NPC[National Population Commission\nCivil registration]
        NIMC[NIMC\nNational Identity Database]
        NIN[NIN]
        NINAUTH[NINAuth / NIN verification]
        ABIS[(Biometric uniqueness / ABIS\nTopology to verify)]
    end

    subgraph FINANCE[Financial identity]
        CBN[Central Bank of Nigeria]
        NIBSS[NIBSS]
        BVN[BVN biometric identity]
        BANKS[Banks, fintechs, MMOs and PSPs]
    end

    subgraph TELCO[Telecommunications]
        NCC[NCC]
        MNO[Mobile network operators]
        SIM[SIM registration]
        TIRMS[TIRMS identity-risk events]
    end

    subgraph TRAVEL[Travel and mobility]
        NIS[Nigeria Immigration Service]
        PASSPORT[e-Passport]
        BORDER[Border controls]
        FRSC[FRSC]
        DL[Driver's licence / eNDL]
    end

    subgraph PUBLIC[Public services]
        INEC[INEC voter register]
        NHIA[NHIA and state health schemes]
        EDU[Education and examinations]
        SOCIAL[Social register and benefits]
        TAX[Tax systems]
        PENSION[Pension and employment]
    end

    subgraph CONTROL[Governance and control]
        NDPC[Nigeria Data Protection Commission]
        NITDA[NITDA / digital standards]
        CERT[ID-CERT and SOC]
        REDRESS[Complaints, courts and redress]
        PARTNERS[Partners, integrators and vendors]
    end

    PERSON --> NPC
    PERSON --> NIMC
    NPC -->|feeder evidence| NIMC
    NIMC --> NIN
    NIMC <--> ABIS
    NIN --> NINAUTH

    CBN --> NIBSS
    NIBSS --> BVN
    BANKS <--> BVN
    BANKS -->|NIN/BVN KYC| NINAUTH

    NCC --> MNO
    MNO --> SIM
    SIM -->|NIN verification| NINAUTH
    MNO <--> TIRMS

    NIS --> PASSPORT
    PASSPORT -->|NIN verification and data reuse| NINAUTH
    PASSPORT --> BORDER
    FRSC --> DL
    DL -->|NIN-linked search / verification| NINAUTH

    INEC -.->|relationship to verify| NINAUTH
    NHIA -->|NIN required in several programmes| NINAUTH
    EDU -.-> NINAUTH
    SOCIAL --> NINAUTH
    TAX -.-> NINAUTH
    PENSION -.-> NINAUTH

    NDPC -.-> FOUNDATIONAL
    NDPC -.-> FINANCE
    NDPC -.-> TELCO
    NDPC -.-> TRAVEL
    NDPC -.-> PUBLIC
    NITDA -.-> FOUNDATIONAL
    CERT -.-> NIMC
    REDRESS -.-> NIMC
    REDRESS -.-> FINANCE
    REDRESS -.-> PUBLIC
    PARTNERS -.-> FOUNDATIONAL
    PARTNERS -.-> FINANCE
    PARTNERS -.-> TELCO
    PARTNERS -.-> TRAVEL
```

## Interpretation rules

1. **An arrow is not proof of interoperability.** It identifies a relationship that needs legal, technical, operational and measurable evidence.
2. **NIN is not the whole sectoral decision.** A relying party may use NIN for identity while retaining authority over eligibility, entitlement, risk or credential issuance.
3. **Biometric matching boundaries remain open.** The map does not claim that all agencies use one matcher or gallery.
4. **Civil registration and foundational identity are related but distinct.**
5. **Citizen redress is cross-system.** Correcting one source does not prove that all downstream records are corrected.

## Next increments

- authoritative-source matrix by attribute;
- identifier crosswalk and lifecycle model;
- biometric gallery and matcher topology;
- interface and data-flow catalogue;
- institutional mandate and RACI model;
- trust-boundary and threat model;
- correction, revocation and death-notification sequences;
- relying-party authentication assurance model.
