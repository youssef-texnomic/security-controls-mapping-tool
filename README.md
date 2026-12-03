# Security Controls Mapping Tool

**Crypto-Protocols & Network Security — Project 21**
Arab Open University · Cybersecurity Diploma

An interactive tool that maps threats to banking assets onto the **security service** they violate (Confidentiality, Integrity, Availability, Accountability, Authentication) and the **cryptographic control** that mitigates them, such as encryption, hashing, a MAC or a digital signature.

**Live demo:** https://youssef-texnomic.github.io/security-controls-mapping-tool/

## What it covers

- **9 banking assets:** core banking database, SWIFT payment messages, internet & mobile banking, corporate email, backups, API keys & open-banking APIs, payment card data (PAN & PIN), security/audit logs (SIEM), customer KYC documents
- **40 threats**, each classified with STRIDE
- **12 cryptographic control families**, each with recommended algorithms, algorithms to avoid, and the governing standard (NIST FIPS / SP 800 series, IETF RFCs, PCI DSS v4.0)

## Features

| View | Description |
| --- | --- |
| Asset mapper | Pick an asset to see a live trace from each threat to its security service and crypto control. Hover or tap a threat to isolate its path. Filter by service. |
| Coverage matrix | Heat map of threats per asset × service, plus a table of which control provides which service. |
| Control catalogue | One card per control: services, recommended/avoided algorithms, standard, design notes. |
| Map your own | Rule engine: enter any asset, threat, STRIDE category and data state (at rest / in transit / in use) to get the service and recommended controls. |

Every register can be copied as CSV.

## Mapping method

1. Identify the asset and its data state.
2. Classify each threat with STRIDE.
3. Map STRIDE to a security service: Spoofing → Authentication, Tampering → Integrity, Repudiation → Accountability, Information disclosure → Confidentiality, Denial of service → Availability, Elevation of privilege → Authentication + Accountability.
4. Select a cryptographic control that actually provides that service, using NIST-approved algorithms (AES-256, RSA-3072, ECC P-256, SHA-256 or stronger).
5. Mark links where cryptography plays only a **supporting** role, and list a complementary non-cryptographic control for every threat.

## Key finding

Cryptography directly mitigates threats to confidentiality, integrity, authentication and accountability. **Availability is the gap:** 4 of its 5 threats have only a supporting cryptographic control, so they depend on redundancy and immutable backups. Digital signatures are the most-used control (14 of 40 threats).

## Running it

It's a single self-contained `index.html` with no build step and no server. Open it in a browser or serve it with GitHub Pages.

## Disclaimer

Assets and threats are illustrative examples for a typical bank. They do not describe any real institution's environment.
