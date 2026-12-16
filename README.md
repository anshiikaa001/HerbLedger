<div align="center">

![HerbLedger banner](docs/images/herbledger-banner.png)

# HerbLedger

### A Hyperledger-Based Blockchain Framework for Ayurvedic Herb Quality, Traceability and Consumer Transparency

**Transparent • Traceable • Trusted Ayurvedic Supply Chains**

[Repository](https://github.com/anshiikaa001/HerbLedger) · [Report an issue](https://github.com/anshiikaa001/HerbLedger/issues)

</div>

---

## Overview

HerbLedger is a blockchain-enabled platform designed to improve trust and visibility across the Ayurvedic herb supply chain. It brings supply-chain participants onto a coordinated digital workflow and supports product provenance, quality information, and QR-based consumer verification.

The project addresses common challenges such as counterfeit or adulterated products, fragmented record keeping, limited visibility into product origin, and the lack of quality-linked valuation for herbs.

## Key capabilities

- **Stakeholder portals:** Separate workflows for farmers, processors, laboratories, regulators, and consumers.
- **Product and batch traceability:** Maintain product records and follow a batch through supply-chain events.
- **QR-based verification:** Generate and scan QR codes to help consumers access product and batch information.
- **Quality documentation:** Associate laboratory results and quality checks with product records.
- **Hybrid data handling:** Use blockchain for integrity-sensitive records and off-chain storage for supporting information.
- **Role-based access:** Separate stakeholder access and operations.
- **Supply-chain visibility:** Provide a consolidated view of relevant product and stakeholder information.

> The exact capabilities available in a running deployment depend on the configured services, ledger network, and environment variables.

## Supply-chain workflow

```mermaid
flowchart LR
    A[Farmer\nHarvest & origin details] --> B[Processor\nProcessing & batch details]
    B --> C[Testing laboratory\nQuality assessment]
    C --> D[Regulator\nReview & compliance]
    D --> E[Product batch\nQR code]
    E --> F[Consumer\nScan & verify]
    A -. supporting metadata .-> G[(Off-chain database)]
    B -. supporting metadata .-> G
    C -. reports / metadata .-> G
    A --> H[(Hyperledger Fabric ledger)]
    B --> H
    C --> H
    D --> H
    H --> F
```

## Architecture

![HerbLedger system architecture](docs/images/herbledger-architecture.svg)

HerbLedger is organized as a set of web portals, a backend API, a blockchain network, and supporting storage. The project repository includes separate `backend`, `frontend`, `blockchain`, `mobile`, `shared`, `scripts`, `tests`, and `docs` areas.

```mermaid
flowchart TB
    subgraph Portals["Stakeholder interfaces"]
      FARM[Farmer portal]
      PROC[Processor portal]
      LAB[Lab portal]
      REG[Regulator portal]
      CONS[Consumer portal]
      DASH[Stakeholder / management views]
    end

    API[Backend API]
    AUTH[Authentication & role handling]
    QR[QR generation / scanning]
    VALID[Validation & workflow services]
    FAB[Hyperledger Fabric network\nSmart contracts / ledger]
    DB[(MongoDB / off-chain data)]
    IPFS[Optional document storage\nif configured]

    FARM --> API
    PROC --> API
    LAB --> API
    REG --> API
    CONS --> API
    DASH --> API
    API --> AUTH
    API --> QR
    API --> VALID
    VALID --> FAB
    API --> DB
    API -. documents, if enabled .-> IPFS
    FAB --> CONS
```

## Technology stack

| Area | Technologies |
|---|---|
| Blockchain | Hyperledger Fabric (project design targets Fabric v2.4+) |
| Backend | Node.js, Express.js |
| Frontend | React / Next.js, TypeScript |
| Database | MongoDB |
| Containers & local services | Docker, Docker Compose |
| Authentication | JWT and Hyperledger Fabric CA (as configured) |
| QR functionality | `qrcode` npm package |
| API testing | Postman |
| Supporting libraries | Fabric SDK for Node.js, Axios, Multer |

## Repository structure

```text
HerbLedger/
├── backend/                  # Backend API
├── blockchain/               # Blockchain network and related files
├── docs/                     # Project documentation and images
├── frontend/                 # Stakeholder web portals
├── mobile/                   # Farmer mobile application
├── pilot/                    # Pilot workflow / sample project
├── scripts/                  # Setup, demo and workflow scripts
├── shared/                   # Shared modules
├── tests/                    # Test files
├── docker-compose.yml
├── package.json              # Root scripts and workspace configuration
└── .env.example              # Example environment configuration
```

## Getting started

### Prerequisites

Install the following before starting the complete local environment:

- Node.js **16 or later**
- npm **8 or later**
- Docker and Docker Compose (for containerized services / Fabric network)
- MongoDB, either locally or through the configured deployment

### 1. Clone the repository

```bash
git clone https://github.com/anshiikaa001/HerbLedger.git
cd HerbLedger
```

### 2. Configure environment variables

Create your local environment file from the example:

```bash
cp .env.example .env
```

On Windows Command Prompt:

```bat
copy .env.example .env
```

Update the values required by your local setup. **Do not commit real credentials, private keys, tokens, or production connection strings.**

### 3. Install dependencies

From the repository root:

```bash
npm run install:all
```

### 4. Start the application services

```bash
npm run start:all
```

The root `package.json` defines the following local development ports:

| Service | Port |
|---|---:|
| Backend API | 3000 |
| Consumer portal | 3001 |
| Farmer portal | 3002 |
| Processor portal | 3003 |
| Lab portal | 3004 |
| Regulator portal | 3005 |
| Stakeholder dashboard | 3006 |
| Management portal | 3007 |
| Supply-chain overview | 3008 |

Open the relevant local URL in your browser, for example `http://localhost:3002` for the farmer portal.

### 5. Blockchain and Docker commands

The root `package.json` also defines helper scripts:

```bash
npm run blockchain:start
npm run blockchain:stop
```

Docker Compose helpers:

```bash
npm run docker:build
npm run docker:up
npm run docker:logs
npm run docker:down
```

For environment-specific instructions, consult the deployment and startup guides already present in the repository.

## Demo and testing

The root scripts include:

```bash
npm run demo:setup
npm run demo:test
npm test
npm run health:check
```

The frontend test script currently reports that frontend tests are not implemented. Check the individual backend and portal documentation for the current test coverage and prerequisites.

## Screenshots

Add current screenshots from the running application to `docs/images/` and embed them here. Suggested screenshots:

| Screenshot | Suggested filename |
|---|---|
| Main landing page | `docs/images/homepage.png` |
| Farmer portal | `docs/images/farmer-portal.png` |
| Processor portal | `docs/images/processor-portal.png` |
| Laboratory portal | `docs/images/lab-portal.png` |
| Regulator portal | `docs/images/regulator-portal.png` |
| Consumer QR verification | `docs/images/consumer-verification.png` |

Example Markdown to add once the screenshots exist:

```md
![Farmer portal](docs/images/farmer-portal.png)
![Consumer verification](docs/images/consumer-verification.png)
```

## Project objectives

- Improve transparency and traceability across the Ayurvedic herb supply chain.
- Help stakeholders maintain consistent product and batch records.
- Make quality information easier to associate with product batches.
- Support consumer verification through QR-based access.
- Explore quality-informed and fairer herb valuation.
- Provide a framework that can be extended to additional herbs and supply chains.

## Future enhancements

- Expand integration with verified laboratory and regulatory workflows.
- Improve analytics for quality trends and supply-chain performance.
- Extend multilingual support and mobile workflows.
- Add more deployment automation, monitoring, and end-to-end tests.
- Evaluate additional document-verification and storage integrations.

## Team

- **Anshika Tiwari**
- **Aditi Vishwakarma**
- **Akshita Bhatia**

Project guide: **Prof. Imran Ali Khan**

## Contributing

Contributions, bug reports, and suggestions are welcome. Please open an issue describing the proposed change before submitting a pull request.

## License

The root `package.json` declares the project as **MIT**. Make sure the repository contains a matching `LICENSE` file before relying on that license statement.

---

<div align="center">

**HerbLedger — Bringing trust and traceability to Ayurvedic supply chains.**

</div>
