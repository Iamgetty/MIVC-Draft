# Metadusk Identity & Verification Center (MIVC)

MIVC is the parent platform and engineering domain for Metadusk's identity, verification, credential, trust, and identity-governance capabilities.

This repository is the parent coordination repository and now also hosts the development workspaces for the five MIVC service domains that have not yet entered implementation. It defines cross-service architecture, contracts, service boundaries, integration standards, and release alignment.

## Service structure

| MIVC service/domain | Responsibility | Current implementation location/status |
|---|---|---|
| **Identity Center (DII) — Metadusk Identity** | Identity authority, identity records/lifecycle, proofing, identity policy, authorization and identity integration | [Iamgetty/metadusk-identity](https://github.com/Iamgetty/metadusk-identity) — existing implementation repository |
| **Trust Services — Metadusk Trust Services (MTS)** | KYC, KYB, biometric and other trust/verification capabilities | [Iamgetty/metadusk-identity](https://github.com/Iamgetty/metadusk-identity) — verification work already exists; see its implementation PRs and capability register |
| **Digital Credential Services** | Issuance, presentation, validation, exchange, status, and revocation of digital credentials | [services/digital-credential-services](services/digital-credential-services/README.md) — workspace created; development not started |
| **Digital Signature and Trust Transactions** | Digital signatures, digital seals, timestamps, signing workflows, and trust transactions | [services/digital-signature-and-trust-transactions](services/digital-signature-and-trust-transactions/README.md) — workspace created; development not started |
| **Identity Governance and Administration** | Provisioning, deprovisioning, access reviews, roles, entitlements, and governance | [services/identity-governance-and-administration](services/identity-governance-and-administration/README.md) — workspace created; development not started |
| **Privacy and Consent Services** | Privacy preferences, consent lifecycle, and data-sharing permissions | [services/privacy-and-consent-services](services/privacy-and-consent-services/README.md) — workspace created; development not started |
| **Identity Intelligence Services** | Identity risk signals, duplicate/synthetic identity detection, anomaly detection, and relationship intelligence | [services/identity-intelligence-services](services/identity-intelligence-services/README.md) — workspace created; development not started |

The five new service workspaces are directories in this MIVC Git repository, not nested Git repositories or submodules. This keeps them under their parent repository without creating empty standalone repositories. Their status is structural only: no implementation or production readiness is implied. MAS is a separate Metadusk authentication service: it owns authentication mechanisms, authenticators, authentication sessions and token services; DII owns identity authority, identity lifecycle and authorization.

## Architecture principles

- **API-first and headless:** capabilities are exposed through documented APIs and integration contracts, not tied to a particular user interface.
- **Provider-neutral:** external identity, verification, messaging, and infrastructure providers are integrated through replaceable adapters.
- **Three explicit DII storage choices:** standalone (no database and no MIS), customer-owned database, or customer-selected MIS. Storage choice is independent of first-party or delegated identity authority.
- **Zero-database DII:** DII does not own or provision durable identity storage in any mode. No hidden database, Durable Object/SQLite, KV, R2, cache, process-local durable substitute or fourth mandatory external state authority is permitted.
- **Standalone capability parity:** standalone must provide the agreed identity capabilities without customer database or MIS. It remains unqualified until a no-storage design proves the required guarantees; fail closed where a guarantee is not available.
- **MIS launch relationship:** MIS is optional per customer but must be a supported and qualified selectable option in the DII launch release. It must not be required by standalone or customer-owned modes.
- **Headless operation:** no mandatory dashboard or frontend; expose capabilities through APIs, SDKs, and CLI interfaces as appropriate.
- **Independent service boundaries:** each service workspace owns its implementation, tests, API contracts, documentation, and release evidence while remaining under the MIVC parent repository.
- **Secure by default:** least privilege, strong cryptography, auditable security decisions, data minimisation, and fail-closed handling for security-critical dependencies.

All six combinations of storage choice (standalone, customer-owned database, MIS) and identity authority (first-party, delegated) must pass the same agreed conformance requirements. A synthetic test matrix or provider declaration is not production qualification.

## Delivery status

A workspace being present does not mean its service is implemented, enabled, deployed, or commercially available. No merge to the default branch or production deployment is implied by this structural change.

See:
- [MIVC architecture and service boundaries](architecture/mivc-architecture-and-service-boundaries.md)
- [Service and capability register](governance/service-capability-register.md)
