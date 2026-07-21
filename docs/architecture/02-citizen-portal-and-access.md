# Step 2A — Citizen Portal, Pre-Registration, Resident Services and Access Control

**Status:** Working project architecture baseline  
**Last reviewed:** 2026-07-21

## 1. Working project statement

The Nigerian citizen portal is expected to provide a unified national entry point for:

- enrolment initiation;
- pre-enrolment / MOSIP Pre-Registration;
- appointment selection and booking;
- resident self-services after NIN issuance;
- identity-data update and correction requests;
- status tracking and notifications;
- access to digital identity credentials and wallet journeys;
- redirection or integration with assisted-service channels where self-service is not possible.

This means the portal is not merely a presentation layer. It is a **channel orchestration and trust-boundary component** spanning identity issuance, identity management, authentication and credential services.

## 2. Authentication technologies: eSignet versus Keycloak

Two different authentication concerns must be kept separate.

### eSignet — citizen-facing federation

MOSIP Resident Services supports login through **eSignet using OpenID Connect (OIDC)**. eSignet acts as the citizen-facing identity provider and federation layer. Depending on the configured assurance policy, authentication may use identifiers such as UIN/NIN or VID, OTP and supported authentication factors.

For the Nigerian target, the working interpretation is:

```text
Citizen Portal / Resident Portal
        ↓ OIDC authorization flow
      eSignet
        ↓ identity authentication
MOSIP ID Authentication and configured authenticators
```

The exact Nigerian flows, factors, assurance levels, consent screens and recovery mechanisms remain to be confirmed.

### Keycloak — internal application/API access

MOSIP documentation also identifies **Keycloak** in the Resident Services architecture. Its role is technical authentication and authorisation for access to MOSIP internal services and APIs. It must not be confused with the citizen's national digital identity.

```text
Citizen identity federation  = eSignet + OIDC
Internal portal/API security = Keycloak roles, clients and tokens
```

A deployment may integrate or customise these layers, but their security responsibilities remain different.

## 3. Pre-enrolment boundary

MOSIP Pre-Registration allows a resident to:

- authenticate using an email address or mobile number in the generic reference implementation;
- enter demographic data according to the configured national identity schema;
- upload supporting documents where required;
- receive an Application ID (AID);
- select a registration centre and appointment;
- transfer the pre-registration package to the Registration Client for the scheduled enrolment.

### Nigerian design question

Pre-enrolment occurs before a NIN exists. Therefore, it cannot always rely on NIN-based eSignet authentication. The target portal must explicitly support at least two trust states:

```text
Prospective enrollee without NIN
  → email/mobile or assisted-channel account
  → low-assurance pre-registration session
  → AID and appointment
  → in-person evidence and biometric enrolment

Existing NIN holder
  → eSignet/OIDC authentication
  → higher-assurance resident-service session
  → identity services, updates and credentials
```

The portal must prevent a low-assurance pre-registration account from being mistaken for a proven national identity.

## 4. Resident Services boundary

MOSIP Resident Services provides self-service functions related to an issued UIN/NIN, including functions such as:

- authentication using UIN/NIN or VID through eSignet;
- viewing or downloading digital ID artefacts where enabled;
- checking identity or service-request status;
- verifying or updating email and mobile information;
- requesting demographic or biometric updates according to country policy;
- generating or managing virtual identifiers where configured;
- booking appointments through Pre-Registration;
- receiving notifications related to identity lifecycle events.

The Nigerian portal may expose these functions directly, embed them, or orchestrate them through country-specific APIs and user journeys. The integration pattern must be confirmed.

## 5. Proposed logical architecture

```mermaid
flowchart TB
    CITIZEN[Citizen / resident]
    ASSISTED[Assisted service operator]

    subgraph PORTAL[Nigeria Citizen Portal]
        UX[Unified web/mobile UX]
        ORCH[Journey orchestration]
        CASE[Case and request tracking]
        NOTIF[Notification preferences]
        ACCESS[Accessibility and assisted-mode controls]
    end

    subgraph ACCESSPLANE[Access and federation]
        ESIGNET[eSignet — OIDC citizen federation]
        KEYCLOAK[Keycloak — internal client/API access]
        RECOVERY[Account recovery and step-up policy]
    end

    subgraph ISSUANCE[Identity issuance]
        PREREG[MOSIP Pre-Registration]
        AID[Application ID / appointment]
        REGCLIENT[Registration Client]
        REGPROC[Registration Processor]
    end

    subgraph RESIDENT[Identity management]
        RSP[MOSIP Resident Services]
        IDAUTH[MOSIP ID Authentication]
        IDREPO[Identity Repository]
    end

    subgraph CREDENTIALS[Digital credentials]
        CERTIFY[Inji Certify]
        WALLET[Inji Wallet / Inji Web]
        VERIFY[Inji Verify]
    end

    CITIZEN --> UX
    ASSISTED --> ACCESS
    UX --> ORCH
    ORCH --> CASE
    ORCH --> PREREG
    PREREG --> AID
    AID --> REGCLIENT
    REGCLIENT --> REGPROC

    ORCH -->|OIDC login| ESIGNET
    ESIGNET --> IDAUTH
    ORCH --> KEYCLOAK
    KEYCLOAK --> RSP
    RSP --> IDREPO
    RSP --> PREREG
    ORCH --> RECOVERY

    IDREPO --> CERTIFY
    CERTIFY --> WALLET
    UX --> WALLET
    WALLET --> VERIFY
    NOTIF --> CITIZEN
```

## 6. Project-supplied component information

- NIMC requires MOSIP for foundational identity functions.
- The citizen portal covers or orchestrates enrolment, pre-enrolment and MOSIP Resident Services.
- The biometric SDK is expected to be **IDEMIA BioSDK**; confirmation is planned for Friday.
- IBRS integrates the ABIS function, uses IDEMIA MBSS for 1:N matching, and covers manual biometric adjudication.
- MOSIP and Inji are expected to use recent/current releases, but exact approved versions remain to be validated.

These statements must remain labelled as project-supplied until supported by an approved architecture, xBOM, contract or version manifest.

## 7. Version-governance rule

“Latest version” is not a sufficiently precise architecture baseline because MOSIP and Inji modules have independent release trains and different maturity/support designations.

The project must freeze a module-level manifest such as:

```yaml
baseline_date: YYYY-MM-DD
mosip:
  registration_processor: <version>
  identity_repository: <version>
  id_authentication: <version>
  resident_services: <version>
  pre_registration: <version>
  partner_management: <version>
  esignet: <version>
  keycloak_distribution: <version>
inji:
  certify: <version>
  mobile_wallet: <version>
  web_wallet: <version>
  verify: <version>
biometrics:
  idemIA_biosdk: <product-and-version>
  ibrs: <version>
  mbss: <version>
```

The approved baseline should also record support level, security patches, compatibility matrix, container digest and configuration repository commit.

## 8. Critical acceptance questions

1. Can a person without a NIN pre-register without creating a false impression of verified identity?
2. Is there one portal account or separate pre-registration and resident-service accounts?
3. How is an initial low-assurance account bound to the NIN after successful enrolment?
4. Which citizen authentication factors and assurance levels are implemented through eSignet?
5. Which operations require step-up authentication or in-person presence?
6. How are lost phone, changed number, inaccessible email and compromised account handled?
7. Are portal cases and MOSIP service requests correlated through a stable, auditable identifier?
8. Can citizens track corrections across NIMC and dependent ecosystems?
9. What happens when eSignet, Keycloak, Resident Services or notification services are unavailable?
10. How are accessibility, low-bandwidth, multilingual and assisted-service requirements tested?

## 9. Official technical references

- MOSIP Resident Services overview: https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-management/resident-services/overview
- MOSIP Resident Services functional overview: https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-management/resident-services/test/functional-overview
- MOSIP Pre-Registration overview: https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-issuance/pre-registration/overview
- MOSIP Pre-Registration features: https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-issuance/pre-registration/overview/features
- Inji documentation: https://docs.inji.io/
