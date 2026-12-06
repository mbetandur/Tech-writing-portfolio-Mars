# Marcela Betancur — Technical Writing Portfolio

**[View Live Portfolio Site →](https://mbetandur.github.io/Tech-writing-portfolio-Mars/)**

This repository hosts the Markdown source files and MkDocs Material configuration for my technical writing portfolio. It demonstrates a **Docs-as-Code** workflow (Markdown, Git, MkDocs Material, and GitHub Pages) alongside three enterprise-style documentation samples.

---

## Included Writing Samples

1. **[Troubleshooting Guide: "Connected, No Internet" on Windows 11](docs/troubleshooting-windows-network.md)**  
   End-user and Tier 1 Help Desk diagnostic guide structured around bottom-up network isolation (physical link → DHCP renewal → DNS cache & ICMP testing) to reduce Tier 2 escalations.
2. **[Quickstart: Create and Track Support Tickets via REST API](docs/api-quickstart-guide.md)**  
   Developer quickstart covering Bearer token authentication, `POST` and `GET` endpoint parameters, JSON payloads, and HTTP error handling.
3. **[Implementation Guide: Configure GDPR and CCPA Consent Signals for Ad Monetization](docs/ad-consent-compliance-guide.md)**  
   Technical compliance guide translating IAB TCF v2.2 (GDPR) and GPP/US Privacy (CCPA/CPRA) requirements into CMP configuration steps, asynchronous ad-tag blocking, and DevTools verification.

---

## Repository Structure

    .
    ├── docs/
    │   ├── index.md                             # Portfolio landing page
    │   ├── troubleshooting-windows-network.md   # Sample 1: End-User & Help Desk Guide
    │   ├── api-quickstart-guide.md              # Sample 2: REST API Quickstart
    │   └── ad-consent-compliance-guide.md       # Sample 3: Privacy & Ad-Consent Compliance
    ├── mkdocs.yml                               # MkDocs Material theme & navigation config
    └── README.md                                # Repository overview
