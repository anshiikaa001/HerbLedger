<div align="center">
    
# HerbLedger

### A Hyperledger-Based Blockchain Framework for Ayurvedic Herb Quality, Traceability and Consumer Transparency

**Transparent • Traceable • Trusted Ayurvedic Supply Chains**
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


HerbLedger is organized as a set of web portals, a backend API, a blockchain network, and supporting storage. The project repository includes separate `backend`, `frontend`, `blockchain`, `mobile`, `shared`, `scripts`, `tests`, and `docs` areas.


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

## Future enhancements

- Expand integration with verified laboratory and regulatory workflows.
- Improve analytics for quality trends and supply-chain performance.
- Add more deployment automation, monitoring, and end-to-end tests.
- Evaluate additional document-verification and storage integrations.

## Team

- **Anshika Tiwari**
- **Aditi Vishwakarma**
- **Akshita Bhatia**

Project guide: **Prof. Imran Ali Khan**

## License

The root `package.json` declares the project as **MIT**. Make sure the repository contains a matching `LICENSE` file before relying on that license statement.

---

<div align="center">

</div>
