# MIVC architecture and service boundaries

## 1. Platform model

Metadusk Identity & Verification Center (MIVC) is the parent platform and engineering domain for identity, trust/verification, credentials and identity governance. It coordinates cross-service architecture and contracts and hosts the five specialist service workspaces whose development has not yet started. It is not a monolithic runtime and is not required by an installed service at runtime.

## 2. Existing implementation repository: Metadusk Identity

Repository: https://github.com/Iamgetty/metadusk-identity

The existing repository contains implementation work for two MIVC domains:

- **Identity Center (DII):** identity authority, identity records and lifecycle, identity policy, authorization and identity integration capabilities.
- **Trust Services (MTS):** verification capabilities, including the work tracked in the verification capability registry.

Keep the existing repository intact while these two domains are completed and qualified. Do not split or migrate it as part of this structural change.

### DII storage architecture — owner-approved clarification, 2026-12-16

DII is a zero-database identity infrastructure product. It has exactly three customer-selected storage choices:

1. **Standalone:** no customer-owned database and no MIS.
2. **Customer-owned database:** the customer owns and controls the selected database; DII uses supported adapters and versioned contracts.
3. **Metadusk Identity Storage (MIS):** the customer explicitly selects the separately operated MCS storage service.

Storage choice is independent of identity-authority choice. Each storage choice must work with both first-party and delegated identity authority, producing six required launch profiles. All six profiles must meet the same agreed identity conformance requirements.

MIS is a required supported and qualified selectable option in the DII launch release, but remains optional per customer. It is not a universal runtime dependency. Standalone and customer-owned modes must operate without MIS.

### Standalone boundary

Standalone must deliver the agreed identity capabilities without a customer database, MIS, a DII-owned database, Durable Object/SQLite, KV, R2, cache, process-local durable substitute or another mandatory external state authority. There is no fourth state-authority option.

The standalone no-storage design is not yet proven for all stateful guarantees, including atomic single-use challenges/OAuth state, immediate revocation, recovery/key rotation, durable audit history and privacy export/deletion. It must remain unqualified until a compliant design passes the full conformance suite. Where a guarantee is not provided, the implementation must fail closed. Do not solve the problem by introducing hidden persistence or weakening the capability contract.

### Service ownership boundary

- **DII/MIVC:** identity authority, identity records and lifecycle, proofing, identity policy and authorization.
- **Metadusk Authentication System (MAS):** authentication mechanisms, authenticators, authentication sessions and token services.
- **MTS:** trust and verification services.
- **MIS:** managed storage only; not an identity provider, IAM/authentication platform, verification decision engine or trust service.

DII and MIS machine access must use the approved versioned DII↔MAS service-identity contract. Do not invent issuer URLs, audiences, JWKS endpoints or static shared credentials.

These choices must be explicit in configuration, documentation, tests and release claims. No storage mode may silently fall back to memory or another provider.

## 3. Five service workspaces in this repository

The following service workspaces live under services/ in the MIVC parent repository:

- services/digital-credential-services/ — Digital Credential Services
- services/digital-signature-and-trust-transactions/ — Digital Signature and Trust Transactions
- services/identity-governance-and-administration/ — Identity Governance and Administration
- services/privacy-and-consent-services/ — Privacy and Consent Services
- services/identity-intelligence-services/ — Identity Intelligence Services

Each directory is a service workspace, not a nested Git repository or submodule. When development begins, keep its implementation, tests, versioned API contracts, documentation, and release evidence within its own directory. The MIVC parent repository remains the Git and governance boundary.

The workspaces are currently structural placeholders. Their creation does not mean development has started or that their services are implemented.

## 4. Cross-service contracts

Before services integrate, define and version explicit contracts for:

- identity and subject identifiers;
- authentication and assurance context;
- credential formats and lifecycle;
- verification outcomes and evidence references;
- consent and privacy decisions;
- signing requests and verification results;
- audit event shape and correlation identifiers;
- DII↔MAS machine identity, tenant binding and authorization hand-off;
- error semantics, version compatibility, and deprecation.

Do not share private keys, password material, session secrets, or other sensitive state through shared packages or cross-service contracts.

## 5. Security, installation, and state rules

- Keep every service headless and API-first; no mandatory dashboard or frontend.
- Keep provider integrations replaceable and provider-neutral.
- DII itself remains database-free in all three storage choices.
- Standalone uses neither a customer database nor MIS and must not depend on a fourth external state authority.
- Customer-owned mode uses only the customer's selected store and approved adapter.
- MIS mode uses only the separately operated MIS API and its published versioned contract.
- Do not introduce DII-owned durable databases, Durable Objects/SQLite, KV, R2, caches or process-local durable substitutes.
- Do not silently persist customer identities, credentials, passwords, MFA secrets, sessions or tokens.
- Where a selected mode cannot provide a required guarantee, fail closed and keep that mode unqualified.
- Use least-privilege service identities and scoped credentials.
- Validate inputs at trust boundaries.
- Keep secrets out of source control, logs and client bundles.
- Treat security-critical dependency failures as unavailable; do not silently downgrade.
- Define data ownership, retention, deletion and revocation semantics for every stateful capability.
- All six storage/authority profiles must pass the same conformance suite before DII launch claims are made.

## 6. Delivery rules

- Develop each of the five planned services inside its corresponding services/<service-name>/ workspace in this repository.
- Keep DII and Trust Services implementation in the existing Iamgetty/metadusk-identity repository until their launch and any later migration decision is explicitly approved.
- Use feature branches and pull requests for subsequent changes.
- Run relevant unit, integration, security and compatibility tests before merge.
- Do not merge or deploy without explicit approval.
- Mark planned, partial, disabled, staging-only and production-ready capabilities accurately.
