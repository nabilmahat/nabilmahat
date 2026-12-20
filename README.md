<div align="center">

# Nabil Mahat

### **Senior Software Engineer · AI, Web3 & Distributed Systems Architect**

*Turning ambitious product theses into production systems where deterministic AI, cryptographic trust, and high-concurrency backends converge.*

<br/>

![Systems & Prototypes](https://img.shields.io/badge/Systems_%26_Blueprints-25%2B-0F172A?style=for-the-badge)
![Languages](https://img.shields.io/badge/Core_Languages-10%2B-1E40AF?style=for-the-badge)
![Focus](https://img.shields.io/badge/AI_·_Web3_·_Cloud_·_Mobile-065F46?style=for-the-badge)
![Location](https://img.shields.io/badge/Based_in-Malaysia-7C2D12?style=for-the-badge)

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nabil-mahat-348479120)
[![Email](https://img.shields.io/badge/Email-mnabilmahat%40gmail.com-1F2937?style=flat-square&logo=gmail&logoColor=white)](mailto:mnabilmahat@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-nabilmahat-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/nabilmahat)

</div>

---

## Systems Landscape

```mermaid
flowchart LR
    classDef pillar fill:#0f172a,stroke:#38bdf8,stroke-width:1.5px,color:#f8fafc
    classDef node fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#e2e8f0

    A["🧠 AI & Retrieval"]:::pillar --> A1["Hybrid BM25 + Vector RRF"]:::node
    A --> A2["Citation Verification & PII Masking"]:::node
    A --> A3["Multi-LLM Gateways & SSE Streaming"]:::node

    B["🔐 Web3 & Crypto"]:::pillar --> B1["EVM ↔ Solana Cross-Chain Bridges"]:::node
    B --> B2["HD Wallets · EIP-712 / 1271 · Merkle"]:::node
    B --> B3["KMS-Isolated Signing Services"]:::node

    C["⚙️ Distributed Backends"]:::pillar --> C1["Go · Python · Node.js Microservices"]:::node
    C --> C2["SQS · RabbitMQ · Celery Async Pipelines"]:::node
    C --> C3["Postgres RLS · pgvector · DuckDB · MongoDB"]:::node

    D["📱 Client & Edge"]:::pillar --> D1["Next.js · Angular · Vue 3"]:::node
    D --> D2["Flutter (iOS/Android/Desktop) · Kotlin"]:::node
    D --> D3["Cloudflare Workers · Hono · D1"]:::node
```

> *Note: Selected production and advisory builds are presented under anonymized titles to respect confidentiality.*

---

## Flagship Engineered Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>⚖️ Grounded Legal AI &amp; Simulation Platform</h4>
      <p>Multi-service reasoning engine and interactive multi-turn trial simulator engineered for high-stakes jurisprudence.</p>
      <ul>
        <li><strong>Architecture:</strong> Go orchestration backend + stateless Python retrieval engine + Next.js web &amp; ops consoles + AWS Bedrock / SES</li>
        <li><strong>Standout Engineering:</strong> Hybrid <code>BM25</code> + <code>Qdrant</code> vector RRF retrieval, strict citation verification against authoritative records, real-time SSE streaming, bidirectional PII pseudonymisation, and PDF pipeline processing (<code>pdfcpu</code> / <code>pdf-lib</code>).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🌉 Trust-Minimised Cross-Chain Token Bridge</h4>
      <p>Lock-and-mint / burn-and-release asset bridge moving tokens seamlessly between EVM networks and Solana.</p>
      <ul>
        <li><strong>Architecture:</strong> Solidity (<code>Foundry</code>), Rust (<code>Anchor</code>), Node.js / Express relayer, PostgreSQL, Next.js</li>
        <li><strong>Standout Engineering:</strong> Isolated signing microservice backed by <code>AWS KMS</code> &amp; Secrets Manager, automated cross-chain event orchestration, and SPL/ERC token metadata syncing.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🔐 Non-Custodial Multi-Chain Crypto Wallet</h4>
      <p>Production mobile wallet securing self-custody assets across multiple chains with hardware-grade storage patterns.</p>
      <ul>
        <li><strong>Architecture:</strong> Flutter (Dart), Firebase Cloud Functions, multi-chain RPC &amp; EVM/Solana contracts</li>
        <li><strong>Standout Engineering:</strong> Single-mnemonic derivation (<code>BIP-39/32/44/84</code> &amp; <code>Ed25519</code>) across EVM, Solana, and BTC, secure hardware-backed keystore integration, and automated log sanitisation.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🏛️ Gasless Off-Chain Orderbook &amp; NFT Marketplace Suite</h4>
      <p>Full-stack asset marketplace spanning smart contracts, high-concurrency Go API, real-time socket server, and cross-platform wallet app.</p>
      <ul>
        <li><strong>Architecture:</strong> Solidity (<code>Foundry</code>), Go (Gin), MongoDB, Socket.IO, Flutter</li>
        <li><strong>Standout Engineering:</strong> Signature-gated order fulfillment supporting both 65-byte ECDSA and <code>EIP-1271</code> smart-contract wallets, royalty-split settlement routes, and room-scoped real-time order updates.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🧭 Multi-Tenant Messaging-First ATS</h4>
      <p>High-volume frontline hiring platform enforcing strict data isolation and auditable AI-assisted candidate ranking.</p>
      <ul>
        <li><strong>Architecture:</strong> FastAPI, Celery + Redis, PostgreSQL (<code>RLS</code> + <code>pgvector</code>), Next.js, Terraform (AWS)</li>
        <li><strong>Standout Engineering:</strong> Database-layer tenant isolation, deterministic knockout filtering, OpenTelemetry + Sentry observability, typed OpenAPI client generation, and Playwright + Axe accessibility tests.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🗳️ On-Chain Governance &amp; XP Ledger Engine</h4>
      <p>Decentralised membership, gamified progression ledger, and asynchronous vote submission pipeline on Solana.</p>
      <ul>
        <li><strong>Architecture:</strong> Go (Fiber), Solana SVM / Anchor, Next.js (i18n), Firestore, AWS S3, <code>k6</code></li>
        <li><strong>Standout Engineering:</strong> Backend-owned idempotent vote relay with retry scheduling, atomic XP awards upon chain confirmation, and load-tested API throughput.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🗺️ Geospatial B2B Prospecting &amp; Outreach Engine</h4>
      <p>Local-first intelligence tool discovering businesses by district boundary, verifying contact domains, and orchestrating multi-channel outreach.</p>
      <ul>
        <li><strong>Architecture:</strong> Python (Flask), DuckDB, Overture Maps, BeautifulSoup, Firestore, Microsoft 365 Outlook</li>
        <li><strong>Standout Engineering:</strong> District-polygon spatial filtering, DNS MX email-deliverability verification, automated bounce/reply inbox parsing, and conversion attribution reporting.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>📊 Event-Driven Community Analytics Platform</h4>
      <p>Real-time ingestion and analytics suite processing high-volume community server activity across distributed workers.</p>
      <ul>
        <li><strong>Architecture:</strong> Node.js / TypeScript, WebSockets, AWS SQS &amp; S3, MongoDB / DocumentDB, GraphQL, D3.js</li>
        <li><strong>Standout Engineering:</strong> Decoupled collector → queue → aggregator pipeline with shared monorepo schemas, CSV/SVG reporting, and Stripe billing integration.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>🏅 Verifiable On-Chain Certification Portal</h4>
      <p>Interactive merchant certification explorer and signature-gated minting dApp with decentralised metadata storage.</p>
      <ul>
        <li><strong>Architecture:</strong> Angular, Solidity (Upgradeable / <code>Hardhat</code>), Ethers.js, IPFS / Helia, Google Maps</li>
        <li><strong>Standout Engineering:</strong> TypeChain-typed upgradeable contracts, wallet-based auth, interactive geospatial explorer, and multi-language i18n support.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>🛒 Distributed E-Commerce Microservices</h4>
      <p>Clean microservices blueprint separating identity, catalog, and order lifecycles across async messaging boundaries.</p>
      <ul>
        <li><strong>Architecture:</strong> Go (Chi), PostgreSQL (<code>pgxpool</code>), RabbitMQ (AMQP), Vue 3 + Pinia, Docker</li>
        <li><strong>Standout Engineering:</strong> Independent service &amp; DB boundaries, persistent AMQP event choreography, JWT/RBAC auth, and reverse-proxied SPA delivery.</li>
      </ul>
    </td>
  </tr>
</table>

<details>
<summary><strong>⚡ Additional Built Utilities, Demos &amp; Edge Builds</strong></summary>
<br/>

- **Edge Demo Suite (Cloudflare Workers + Hono + D1):** Rapid full-stack web prototypes, booking/loyalty mobile apps (Flutter), and a lightweight Firestore-backed CRM for SME digital transformation.
- **Modular Android Device Control Hub:** Multi-module Kotlin + Jetpack Compose (Material 3, Gradle KTS) architecture cleanly separating UI, connectivity bridge interfaces, and local test stubs.
- **Keccak-256 Merkle Proof Microservice:** Containerized Node.js/Express service generating and verifying cryptographic allowlist & airdrop proofs.
- **Multi-Role Web3Auth dApp:** Social-login wallet onboarding with on-chain RBAC tiers (`User` / `Admin` / `Super Admin`) via Polygon testnet smart contracts.
- **Automated Currency & Market Data Services:** Go cron-style FX aggregator persisting multi-chain market rates to MongoDB & Firestore, plus a Python margin-ranking data scraper (`Pandas`, `BeautifulSoup`, `lxml`).
- **Membership, Payments & Exchange APIs:** Production-patterned Go/Gin APIs integrating Stripe subscriptions, Google OAuth, transactional MongoDB replica sets, and TTL-cached ECIES endpoints, paired with a Next.js FullCalendar/Stripe portal.
- **Multi-Chain Angular & Flutter Prototypes:** Wallet-adapter dApps bridging Solana + EVM ecosystems, plus a custom Android theme kit studio (live video wallpapers, lock-screen widgets, icon packs).
- **Systems & Rust Practice Lab:** Low-level Rust language exercises, Solidity/Foundry experiments, and Next.js financial UI sandboxes.

</details>

---

## Product Concepts, Architectures & Venture Thesis Lab

*Beyond writing code, I turn messy real-world problems into structured PRDs, architecture specs, and go-to-market blueprints.*

| Concept / Blueprint | Core Idea | Key Technical / Business Angle |
| :--- | :--- | :--- |
| **🎮 Gamified Franchise Fitness Platform** | Turns gym members into players, branches into leagues, and lobbies into stadiums — reducing subscription churn. | B2B2C mobile app + coach web portal + live lobby leaderboard; avatar progression tied directly to visit retention metrics. |
| **🧾 Local-First Tax Relief Optimizer** | Offline-private mobile tracker mapping daily spending to statutory relief quotas and projecting year-end tax refunds. | Zero-cloud privacy posture, remaining-quota alerts before fiscal year-end, and withholding projection engine. |
| **🧳 Adaptive Family Trip Pacer** | Bridges static itinerary planning and chaotic day-of-travel execution for families and small groups. | Flutter prototype with local notifications, fatigue-aware schedule pacing, and lightweight offline trip sharing. |
| **🥫 Two-Person Household Pantry** | Minimalist kitchen stock & expiry tracker designed for couples managing both fresh items and emergency pantry stock. | Complete spec suite (PRD → TRD → DB schema → IPD); SQLite-first with peer export sync to avoid mandatory accounts. |
| **🕌 Time-Windowed Geo-Verified Giving** | Scheduled weekly background geofencing surfaces nearby verified donation QR codes during congregation hours. | Abuse-resistant QR verification portal + low-battery Friday-only location trigger window. |
| **📈 Solana Cross-Margin Perps Blueprint** | Master architecture spec for a decentralized cross-margin trading platform and liquidation keeper network. | Full Solana PDA account ERD, binary data layouts, risk/margin sequences, and off-chain keeper design. |
| **🏢 AI Business Succession & Modernization** | Thesis suite tackling SME ownership transitions, verified legacy-system migration, and ISO/IEC 42001 AI governance. | Pragmatic revenue modeling, knowledge-capture OS design, and non-custodial compliance applications of blockchain. |
| **🌍 Multi-Store Retail Ordering Architecture** | End-to-end distributed system blueprint serving hundreds of global retail stores from desktop terminals. | Flutter Windows client + Go microservices & serverless AWS workers + event-driven order synchronization. |
| **🧸 Policy-Safe Kids Learning App Thesis** | Market research and lean MVP roadmap targeting parent-purchased educational apps on mobile app stores. | Regulation-as-a-moat positioning, zero-ad subscription economics, and strict child-safety UX patterns. |

---

## Technology Stack

**Languages**
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**AI, Search & Data Engineering**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white)
![BM25 + RRF](https://img.shields.io/badge/BM25_%2B_RRF-1E293B?style=flat-square)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)

**Web3 & Applied Cryptography**
![Foundry](https://img.shields.io/badge/Foundry-111827?style=flat-square)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=flat-square&logo=ethereum&logoColor=black)
![Anchor](https://img.shields.io/badge/Anchor_(Solana)-14F195?style=flat-square&logo=solana&logoColor=black)
![Ethers.js](https://img.shields.io/badge/Ethers.js-2535A0?style=flat-square&logo=ethereum&logoColor=white)
![EIP-712 / 1271](https://img.shields.io/badge/EIP--712_%2F_1271-374151?style=flat-square)
![BIP-39/44/84](https://img.shields.io/badge/BIP--39%2F44%2F84-F7931A?style=flat-square&logo=bitcoin&logoColor=white)
![IPFS](https://img.shields.io/badge/IPFS_%2F_Helia-65C2CB?style=flat-square&logo=ipfs&logoColor=black)
![Merkle Trees](https://img.shields.io/badge/Keccak--256_Merkle-0F172A?style=flat-square)

**Cloud, Messaging & Infrastructure**
![AWS](https://img.shields.io/badge/AWS_(KMS_·_SQS_·_S3_·_SES)-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![GCP / Firebase](https://img.shields.io/badge/GCP_%2F_Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers_%2B_D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(RLS)-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Frontend & Mobile**
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Vue 3](https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

## How I Engineer

- **Security & isolation as defaults:** Postgres Row-Level Security, KMS-isolated signing keys, PII pseudonymisation before LLM calls, and deterministic fallbacks wherever probabilistic models touch money or compliance.
- **Full-stack ownership, end to end:** Comfortable moving from smart-contract storage layouts and Rust/Go concurrency primitives up to Terraform modules, Flutter keystores, and accessible Next.js interfaces.
- **Built for real constraints:** Local-first when privacy wins, event-driven when scale demands it, and backed by crisp PRDs, architecture diagrams, and load tests (`k6`) before scaling.

---

<div align="center">

<sub><b>Open to senior/staff engineering roles, AI systems architecture, and Web3 infrastructure collaborations.</b></sub>

</div>
