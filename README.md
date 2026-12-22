<div align="center">

<a href="https://nabil-mahat-works.web.app">
  <img src="./assets/hero-banner.svg" alt="DEV/NABIL.MAHAT — Cyberbrutalist Portfolio Header" width="100%"/>
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/LIVE_PORTFOLIO-nabil--mahat--works.web.app-0F3BFF?style=flat-square&logo=firebase&logoColor=white)](https://nabil-mahat-works.web.app)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-nabil--mahat-0A0A0A?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nabil-mahat-348479120)
[![Email](https://img.shields.io/badge/EMAIL-mnabilmahat%40gmail.com-C8FF2E?style=flat-square&logo=gmail&logoColor=0A0A0A)](mailto:mnabilmahat@gmail.com)
[![GitHub](https://img.shields.io/badge/GITHUB-nabilmahat-0A0A0A?style=flat-square&logo=github&logoColor=white)](https://github.com/nabilmahat)

![Systems & Blueprints](https://img.shields.io/badge/SYSTEMS_%26_BLUEPRINTS-25%2B-0A0A0A?style=flat-square)
![Job Work](https://img.shields.io/badge/JOB_WORK-17_FEATURED-0F3BFF?style=flat-square)
![Side Ideas](https://img.shields.io/badge/SIDE_IDEAS-6_CONCEPTS-C8FF2E?style=flat-square)
![Languages](https://img.shields.io/badge/CORE_LANGUAGES-10%2B-0A0A0A?style=flat-square)
![Location](https://img.shields.io/badge/BASE-MALAYSIA-F4F4F0?style=flat-square)

</div>

---

## `01 // PROFILE · SKILLS.EXE · STATS.JSON`

<div align="center">
  <img src="./assets/skills-stats.svg" alt="SKILLS.EXE and STATS.JSON" width="100%"/>
</div>

<br/>

```mermaid
flowchart LR
    classDef pillar fill:#0F3BFF,stroke:#0A0A0A,stroke-width:2px,color:#FFFFFF
    classDef acid fill:#C8FF2E,stroke:#0A0A0A,stroke-width:2px,color:#0A0A0A
    classDef node fill:#FFFFFF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A

    A["01 // AI & RETRIEVAL"]:::pillar --> A1["Hybrid BM25 + Qdrant RRF"]:::node
    A --> A2["Citation Verification & PII Masking"]:::node
    A --> A3["Multi-LLM Gateways & SSE Streaming"]:::node

    B["02 // WEB3 & CRYPTO"]:::acid --> B1["EVM ↔ Solana Cross-Chain Bridges"]:::node
    B --> B2["HD Wallets · EIP-712 / 1271 · Merkle"]:::node
    B --> B3["AWS KMS-Isolated Signing Services"]:::node

    C["03 // DISTRIBUTED BACKENDS"]:::pillar --> C1["Go · Java · Python · Node.js Services"]:::node
    C --> C2["RabbitMQ · SQS · Celery · BlockingQueues"]:::node
    C --> C3["Postgres RLS · pgvector · DuckDB · MongoDB"]:::node

    D["04 // CLIENT, EDGE & INFRA"]:::acid --> D1["Next.js · Angular · Vue 2→3 · Flutter · Kotlin"]:::node
    D --> D2["Cloudflare Workers · Hono · D1"]:::node
    D --> D3["AWS EC2 (Self-Hosted MongoDB & Geth RPC)"]:::node
```

> *Confidentiality Notice: Enterprise production builds and client systems are presented under anonymized titles to respect NDA and IP boundaries.*

---

## `02 // JOB & PRODUCTION WORKS (01–17)`

### Flagship Engineered Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <p><kbd>01</kbd> <code>BACKEND · ARCHITECTURE</code></p>
      <h4>Enterprise Blockchain-as-a-Service (BaaS)</h4>
      <p>Multi-tenant <strong>9-microservice</strong> Spring Cloud platform for enterprise onboarding, billing, L1 chain operations, DID/VC issuance, and L2 rollup batching.</p>
      <ul>
        <li><strong>Stack:</strong> Java 11, Spring Boot/Cloud (Config, Eureka, Zuul, Feign, Hystrix), Spring Batch, RabbitMQ, PostgreSQL, Flyway, OAuth2, AWS KMS/S3, Web3j, Docker.</li>
        <li><strong>Engineering:</strong> Durable RabbitMQ <code>rollupQueue</code> with <code>AcknowledgeMode.MANUAL</code> &amp; <code>prefetchCount=1</code>, idempotency pre-checks, dedicated async queues per side effect, and Protobuf WebSocket node listeners.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><kbd>02</kbd> <code>WEB3 · INFRASTRUCTURE</code></p>
      <h4>Trust-Minimised Cross-Chain Token Bridge</h4>
      <p>Lock-and-mint / burn-and-release asset bridge spanning <strong>12 EVM &amp; Solana networks</strong> with strict signing isolation.</p>
      <ul>
        <li><strong>Stack:</strong> Solidity (Foundry), Rust (Anchor), Node.js / Express relayer, PostgreSQL, Next.js, AWS KMS &amp; Secrets Manager.</li>
        <li><strong>Engineering:</strong> Isolated <code>tx-signer</code> microservice with zero UI exposure backed by AWS KMS, automated cross-chain event orchestration, and SPL/ERC metadata syncing.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><kbd>03</kbd> <code>AI SYSTEMS · FULL-STACK</code></p>
      <h4>Grounded Legal AI &amp; Courtroom Simulator</h4>
      <p>Multi-service reasoning engine and interactive multi-turn trial simulator engineered for high-stakes jurisprudence.</p>
      <ul>
        <li><strong>Stack:</strong> Go (Gin) orchestrator, Python (FastAPI) retrieval engine, Next.js 16, Qdrant, MongoDB, AWS Bedrock &amp; SES, SSE.</li>
        <li><strong>Engineering:</strong> Hybrid <code>BM25</code> + <code>Qdrant</code> vector RRF retrieval, strict citation verification, real-time SSE streaming, bidirectional PII pseudonymisation, and PDF pipelines (<code>pdfcpu</code> / <code>pdf-lib</code>).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><kbd>04</kbd> <code>AI · SECURITY · FULL-STACK</code></p>
      <h4>Multi-Tenant Messaging-First ATS</h4>
      <p>High-volume frontline recruiting platform enforcing database-layer tenant isolation and auditable AI-assisted candidate ranking.</p>
      <ul>
        <li><strong>Stack:</strong> Python 3.12, FastAPI, Celery, Redis, PostgreSQL 16 (<code>RLS</code> + <code>pgvector</code>), Next.js 15, Terraform (AWS), OpenTelemetry, Sentry, Playwright.</li>
        <li><strong>Engineering:</strong> Fail-closed PostgreSQL Row-Level Security (<code>set_config</code>), deterministic knockout rules (AI ranks, never auto-rejects), typed OpenAPI codegen, and Axe accessibility tests.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><kbd>05</kbd> <code>DATA PIPELINE · CONCURRENCY</code></p>
      <h4>Layer-1 Blockchain Explorer &amp; Analytics</h4>
      <p>Multi-service explorer separating public read APIs, real-time block ingestion, dual-database statistics rollups, and analytics dashboards.</p>
      <ul>
        <li><strong>Stack:</strong> Java 8, Spring Boot, MySQL (Dual DB), Redis (Jedis), MongoDB, Quartz Scheduler, OpenCSV, Vue 2.7, Vuex 3, ECharts, ApexCharts.</li>
        <li><strong>Engineering:</strong> <strong>7 bounded <code>LinkedBlockingQueue</code></strong> buffers drained by a 6-worker <code>ExecutorService</code>, CPU-aware <code>ThreadPoolExecutor</code>, and Quartz aggregation jobs.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><kbd>06</kbd> <code>WEB3 · CRYPTOGRAPHY</code></p>
      <h4>Non-Custodial Multi-Chain Mobile Wallet &amp; SBT</h4>
      <p>Production mobile wallet securing self-custody assets across EVM, Solana, and Bitcoin alongside Soulbound Token tooling.</p>
      <ul>
        <li><strong>Stack:</strong> Flutter (Dart), Solidity, Firebase Cloud Functions, Node.js, Multi-Chain RPC.</li>
        <li><strong>Engineering:</strong> Single-mnemonic derivation (<code>BIP-39/32/44/84</code> &amp; <code>Ed25519</code>), hardware-backed keystore integration, single-flight locks on sensitive flows, RPC health checks, and log sanitisation.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p><kbd>07</kbd> <code>WEB3 · REAL-TIME · FULL-STACK</code></p>
      <h4>Gasless Off-Chain Orderbook &amp; NFT Suite</h4>
      <p>Full-stack asset marketplace spanning smart contracts, high-concurrency Go API, real-time socket server, and cross-platform wallet app.</p>
      <ul>
        <li><strong>Stack:</strong> Solidity (Foundry), Go (Gin), MongoDB, Socket.IO, Flutter.</li>
        <li><strong>Engineering:</strong> Signature-gated order fulfillment supporting 65-byte ECDSA and <code>EIP-1271</code> smart-contract wallets, royalty-split settlement routes, and room-scoped real-time order updates.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <p><kbd>08</kbd> <code>FRONTEND REVAMP · WEB3</code></p>
      <h4>Multi-Sig dApp Revamp &amp; DID Platform UI</h4>
      <p>Major-version frontend modernization migrating a multi-sig co-signing dApp from Vue 2 to Vue 3, plus a modern DID UI scaffold.</p>
      <ul>
        <li><strong>Stack:</strong> Vue 3.2/3.5, Vuetify 3.6, Vuex 4, Pinia 2.2, Vite 6, Tailwind CSS, DaisyUI, STOMP over SockJS, Wallet Connect SDK.</li>
        <li><strong>Engineering:</strong> Breaking migration (<code>Vue 2.6 → 3.2</code>, <code>Vuetify 2.6 → 3.6</code>), stepper transaction workflows, and real-time co-signing topics (<code>/topic/multisig/tx</code>).</li>
      </ul>
    </td>
  </tr>
</table>

### Production, Governance, Integration & Infrastructure Index (`09–17`)

| # | Project / System | Focus | Core Stack | Key Engineering Highlights |
| :--- | :--- | :--- | :--- | :--- |
| **`09`** | **Merchant NFT Certification Portal** | `Full-Stack` · `Smart Contracts` | Angular 17, Solidity (Upgradeable / Hardhat), OpenZeppelin, Ethers.js, IPFS/Helia, Google Maps | `EIP-712` signature-gated minting, TypeChain proxies, geospatial explorer, i18n |
| **`10`** | **On-Chain Governance & XP Ledger Engine** | `Backend` · `Solana` · `Load Test` | Go (Fiber), Rust/Anchor (SVM), Next.js (i18n), Firestore, AWS S3, `k6`, MongoDB | Idempotent vote relay with retry scheduling, atomic XP awards, fixed-RPS/stepped `k6` load tests w/ signed Solana txs |
| **`11`** | **Cloud E-Commerce Microservices** | `Architecture` · `Backend` | Go (Chi), PostgreSQL 16 (`pgxpool`), RabbitMQ (AMQP), Vue 3 + Pinia, Docker | Independent auth (RBAC), catalog & order DB boundaries, AMQP reconnect, correlation IDs, materialized views |
| **`12`** | **Event-Driven Community Analytics** | `Backend` · `Data Pipeline` | Node.js / TypeScript, WebSockets, AWS SQS & S3, MongoDB / DocumentDB, GraphQL, D3.js, Stripe | Decoupled collector → SQS → aggregator pipeline, shared monorepo schemas, CSV/SVG reporting |
| **`13`** | **Geospatial B2B Prospecting Engine** | `Data` · `Automation` | Python (Flask), DuckDB, Overture Maps, BeautifulSoup, Firestore, MS365 Outlook | District-polygon spatial filtering, DNS MX deliverability checks, automated bounce/reply parsing |
| **`14`** | **Attestation, KYC & Electronic Bank Guarantee** | `Backend` · `GovTech` · `FinTech` | Java, Spring Boot, Spring Batch, MyBatis, MySQL, Redis, RabbitMQ, OCR, e-Stamping, PGW, Huawei OBS/OSS | Strategy + Factory approval lifecycles, `@Async` domain event listeners, `@Sync` distributed locks, AOP role guards, STOMP `/ws` |
| **`15`** | **Enterprise Storage, Booking, Form & Survey Suites** | `Full-Stack` · `Maintenance` | PHP, JavaScript, MySQL, CSV/Excel, PDF, Email, WhatsApp | Cluster storage reporting & migrations (active through 2026), time-slot calendars, category-routed email/PDF forms, drag-and-drop analytics |
| **`16`** | **Wallet SDK OSS PR, Smart Contract Toolkit & Geth Diagnostics** | `Tooling & OSS` · `Smart Contracts` | TypeScript, Node.js, Mocha/Chai/NYC, `go-ethereum`, JSON-RPC | Merged upstream Wallet Connect SDK deeplink PR (Apr 2025), token/DAO contract standards (`ERC-20/721/1155`-style), Geth snapshot pruning diagnostics |
| **`17`** | **Self-Hosted MongoDB & EVM Nodes on AWS EC2** | `Cloud & Infra Ops` | AWS EC2, MongoDB, `go-ethereum` (Geth), JSON-RPC, Linux | Provisioned & hardened MongoDB replica sets and EVM JSON-RPC nodes on EC2; snapshot pruning & remote RPC exposure |

<details>
<summary><strong>▸ ADDITIONAL BUILT UTILITIES, DEMOS & EDGE BUILDS (CLICK TO EXPAND)</strong></summary>
<br/>

- **Edge Demo Suite (`Cloudflare Workers + Hono + D1`):** Rapid full-stack web prototypes, booking/loyalty mobile apps (Flutter), and a lightweight Firestore-backed CRM for SME digital transformation.
- **DAO Real-Time Chat Prototypes (`Vue 3 + Firebase`):** Multiple `vue-advanced-chat` + Cloud Firestore `onSnapshot` prototypes evaluated for embedded community rooms.
- **Keccak-256 Merkle Proof Microservice:** Containerized Node.js/Express service generating and verifying cryptographic allowlist and airdrop proofs.
- **Multi-Role Web3Auth dApp:** Social-login wallet onboarding with on-chain RBAC tiers (`User` / `Admin` / `Super Admin`) on Polygon testnet.
- **Automated FX & Market Data Services:** Go cron-style FX aggregator persisting multi-chain rates to MongoDB & Firestore, plus a Python margin-ranking scraper (`Pandas`, `BeautifulSoup`, `lxml`).
- **Membership, Payments & Exchange APIs:** Go/Gin APIs integrating Stripe subscriptions, Google OAuth, transactional MongoDB replica sets, and TTL-cached ECIES endpoints, paired with a Next.js FullCalendar/Stripe portal.
- **Browser Extension Wallet & Backend:** Dual-chain Vue 2 + `chrome.storage`-persisted Vuex extension paired with a Spring Boot polling backend (`@Scheduled` 1,000-tx EVM reconciliation, Google Drive OAuth backup, MinIO).
- **Systems & Rust Practice Lab:** Low-level Rust language exercises, Solidity/Foundry experiments, and Next.js financial UI sandboxes.

</details>

---

## `03 // SIDE PROJECT IDEAS & VENTURE BLUEPRINTS (S1–S6 + LAB)`

| ID | Concept / Prototype | Stage & Stack | Core Engineering / Product Angle |
| :--- | :--- | :--- | :--- |
| **`S1`** | **Friday Prayer Mosque Donation Finder** | Plan & Concept · `Mobile`, `Geolocation`, `Admin Web`, `QR` | Battery-conscious Friday-only (`11am–3pm`) background geofencing + owner-only verification portal (1 active verified QR per mosque). |
| **`S2`** | **Household Kitchen & Pantry Expiry Tracker** | Full 6-Doc Spec (`PRD–IPD`) · `SQLite`, `Offline-First`, `Mobile` | Zero-cloud privacy posture tracking fresh & pantry stock with expiry reminders and peer export/import spouse sync. |
| **`S3`** | **Family Trip Pacer & Live Day Navigator** | Blueprint, Wireframes & Prototype · `Flutter / RN`, `Deep Links` | Live Day Mode state machine with `+15m/+30m` ripple schedule shifting and `$0–~$15/yr` zero-cost native Maps/Waze deep links. |
| **`S4`** | **Primary School Syllabus Reference Helper** | Early Concept · `EdTech`, `KSSR / DSKP` | Structured, parent-friendly search over Malaysian primary curriculum documents (Years 1–6). |
| **`S5`** | **Kids Learning & Play App Market Research** | Strategy & Compliance · `Google Play Families`, `COPPA / GDPR-K` | Policy-safe STEM mini-games & interactive storybooks with parent-gated subscription economics. |
| **`S6`** | **Modular Smart Home Hub Android App** | Multi-Module Prototype · `Kotlin`, `Jetpack Compose`, `Material 3`, `Coroutines` | Clean Gradle KTS boundaries decoupling `:app`, `:tether-bridge`, and `:tether-stub` (`compileSdk 35`, `minSdk 28`). |

<details>
<summary><strong>▸ VENTURE THESIS & ARCHITECTURE LAB (ADDITIONAL BLUEPRINTS)</strong></summary>
<br/>

| Blueprint | Core Idea | Technical / Architecture Focus |
| :--- | :--- | :--- |
| **Gamified Franchise Fitness Platform** | Turns gym members into players, branches into leagues, and lobbies into stadiums to cut churn. | B2B2C mobile app + coach web portal + live lobby leaderboard tied to visit retention metrics. |
| **Local-First Tax Relief Optimizer** | Offline-private tracker mapping daily spending to statutory relief quotas and projecting refunds. | Zero-cloud local storage, fiscal year-end quota alerts, and withholding projection engine. |
| **Solana Cross-Margin Perps Blueprint** | Master architecture spec for decentralized cross-margin trading and liquidation keepers. | Solana PDA account ERDs, binary layouts, risk/margin sequences, and off-chain keeper design. |
| **AI Business Succession & Modernization** | Thesis suite for SME ownership transitions, legacy migration, and ISO/IEC 42001 AI governance. | Revenue modeling, knowledge-capture OS design, and non-custodial compliance proofs. |
| **Multi-Store Retail Ordering Architecture** | Distributed system blueprint serving hundreds of global retail stores from desktop terminals. | Flutter Windows client + Go microservices + serverless AWS workers + event-driven order sync. |

</details>

---

## `04 // CAPABILITIES & ENGINEERING MATRIX`

| Category | Pattern / Mechanism | Concrete Evidence |
| :--- | :--- | :--- |
| **Cloud & Infra Ops** | Self-hosted MongoDB replica sets & EVM nodes (`go-ethereum` / JSON-RPC) on AWS EC2 | `EC2 Infra Ops` · `NFT Suite` |
| **Queues & Messaging** | RabbitMQ durable `Manual-ACK` (`prefetchCount=1`) & dedicated side-effect queues | `Enterprise BaaS` · `Attestation` |
| **Queues & Messaging** | 7 bounded `LinkedBlockingQueue` / `LinkedBlockingDeque` buffers + 6-worker pool | `L1 Explorer & Analytics` |
| **Queues & Messaging** | Celery async workers + Redis broker · Go `amqp091` reconnect choreography · AWS SQS | `WhatsApp ATS` · `Go E-Com` · `Analytics` |
| **Concurrency & Locking** | Custom `@Sync` distributed locks & single-flight locks on key/payment/chain flows | `DAO` · `Attestation` · `eBG` · `Mobile Wallet` |
| **Polling & Batch** | Spring Batch L2 rollups & financial reports · Quartz jobs · `@Scheduled` 1,000-tx EVM polling | `BaaS` · `eBG` · `Explorer` · `Wallet Backend` |
| **Real-Time & Webhooks** | SSE AI streaming · STOMP/SockJS (`/ws`, `/topic/multisig/tx`) · Socket.IO · Outgoing Webhooks | `Legal AI` · `Multi-Sig` · `NFT Suite` · `BaaS` |
| **Security & Isolation** | Isolated `AWS KMS` signing service · PostgreSQL 16 `RLS` · `EIP-712` / `EIP-1271` · PII masking | `Bridge` · `ATS` · `NFT Cert` · `Legal AI` |
| **Frontend Revamp** | `Vue 2.6 / Vuetify 2.6` → `Vue 3.2 / Vuetify 3.6 + Pinia` · `chrome.storage` Vuex persistence | `Multi-Sig Revamp` · `Extension Wallet` |
| **Testing & OSS** | `k6` signed-tx load tests · Playwright + Axe a11y · Merged Wallet SDK PR · `Mocha/NYC` | `Solana Vote k6` · `ATS` · `OSS` · `Toolkit` |

---

## `05 // ARCHITECTURE DECISIONS (ADRS) & PRINCIPLES`

| Code | Decision | Trade-Off & Rationale |
| :--- | :--- | :--- |
| **`ADR-01`** | **Isolated `tx-signer` with AWS KMS** vs. relayer holding keys | Adds one internal hop, but eliminates key exposure if the public relayer is compromised. |
| **`ADR-02`** | **Go Orchestrator + Stateless Python AI Engine** vs. single monolith | Two runtimes to deploy, but avoids Python GIL limits while preserving the ML/RAG ecosystem. |
| **`ADR-03`** | **PostgreSQL Row-Level Security (RLS)** vs. app-layer `WHERE` filters | Requires disciplined `set_config` session context, but enforces fail-closed multi-tenant isolation. |
| **`ADR-04`** | **Manual-ACK RabbitMQ + Bounded Queues** vs. fire-and-forget async | Lower peak burst ceiling, but guarantees backpressure and zero silent message drops. |

- **Security & isolation as defaults:** Postgres RLS, KMS-isolated signing keys, PII pseudonymisation before LLM calls, and deterministic fallbacks wherever probabilistic models touch money or compliance.
- **Full-stack ownership, end to end:** Moving fluently from smart-contract storage layouts and Rust/Go concurrency primitives up to Terraform modules, Flutter keystores, and accessible Next.js / Vue 3 interfaces.
- **Built for real constraints:** Local-first when privacy wins, event-driven when scale demands it, and backed by crisp PRDs, architecture diagrams, and `k6` load tests before scaling.

---

## `06 // TECH STACK MATRIX`

**Languages**  
![Go](https://img.shields.io/badge/Go-0A0A0A?style=flat-square&logo=go&logoColor=00ADD8)
![Python](https://img.shields.io/badge/Python-0A0A0A?style=flat-square&logo=python&logoColor=3776AB)
![TypeScript](https://img.shields.io/badge/TypeScript-0F3BFF?style=flat-square&logo=typescript&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-0A0A0A?style=flat-square&logo=rust&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-0A0A0A?style=flat-square&logo=solidity&logoColor=C8FF2E)
![Java](https://img.shields.io/badge/Java-0A0A0A?style=flat-square&logo=openjdk&logoColor=ED8B00)
![Dart](https://img.shields.io/badge/Dart-0F3BFF?style=flat-square&logo=dart&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-0A0A0A?style=flat-square&logo=kotlin&logoColor=7F52FF)
![PHP](https://img.shields.io/badge/PHP-0A0A0A?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-0F3BFF?style=flat-square&logo=postgresql&logoColor=white)

**AI, Search & Data Engineering**  
![FastAPI](https://img.shields.io/badge/FastAPI-0A0A0A?style=flat-square&logo=fastapi&logoColor=009688)
![Qdrant](https://img.shields.io/badge/Qdrant-0F3BFF?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-0A0A0A?style=flat-square&logo=postgresql&logoColor=white)
![BM25 + RRF](https://img.shields.io/badge/BM25_%2B_RRF-C8FF2E?style=flat-square)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-0A0A0A?style=flat-square&logo=amazonaws&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-C8FF2E?style=flat-square&logo=duckdb&logoColor=0A0A0A)
![Pandas](https://img.shields.io/badge/Pandas-0A0A0A?style=flat-square&logo=pandas&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-0A0A0A?style=flat-square&logo=celery&logoColor=37814A)

**Web3 & Applied Cryptography**  
![Foundry](https://img.shields.io/badge/Foundry-0A0A0A?style=flat-square)
![Hardhat](https://img.shields.io/badge/Hardhat-C8FF2E?style=flat-square&logo=ethereum&logoColor=0A0A0A)
![Anchor](https://img.shields.io/badge/Anchor_(Solana)-0A0A0A?style=flat-square&logo=solana&logoColor=14F195)
![go-ethereum](https://img.shields.io/badge/go--ethereum_(Geth)-0F3BFF?style=flat-square&logo=ethereum&logoColor=white)
![Ethers.js](https://img.shields.io/badge/Ethers.js-0F3BFF?style=flat-square&logo=ethereum&logoColor=white)
![EIP-712 / 1271](https://img.shields.io/badge/EIP--712_%2F_1271-0A0A0A?style=flat-square)
![BIP-39/44/84](https://img.shields.io/badge/BIP--39%2F44%2F84-0A0A0A?style=flat-square&logo=bitcoin&logoColor=F7931A)
![IPFS](https://img.shields.io/badge/IPFS_%2F_Helia-0A0A0A?style=flat-square&logo=ipfs&logoColor=65C2CB)
![Merkle Trees](https://img.shields.io/badge/Keccak--256_Merkle-0A0A0A?style=flat-square)

**Cloud, Messaging & Infrastructure**  
![AWS](https://img.shields.io/badge/AWS_(EC2_·_KMS_·_SQS_·_S3_·_SES)-0A0A0A?style=flat-square&logo=amazonaws&logoColor=C8FF2E)
![GCP / Firebase](https://img.shields.io/badge/GCP_%2F_Firebase-C8FF2E?style=flat-square&logo=firebase&logoColor=0A0A0A)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers_%2B_D1-0A0A0A?style=flat-square&logo=cloudflare&logoColor=F38020)
![Docker](https://img.shields.io/badge/Docker-0F3BFF?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-0A0A0A?style=flat-square&logo=terraform&logoColor=844FBA)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-0A0A0A?style=flat-square&logo=rabbitmq&logoColor=FF6600)
![Spring Boot / Cloud](https://img.shields.io/badge/Spring_Boot_%2F_Cloud-0A0A0A?style=flat-square&logo=springboot&logoColor=6DB33F)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-0A0A0A?style=flat-square&logo=opentelemetry&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_(RLS)-0F3BFF?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-0A0A0A?style=flat-square&logo=mongodb&logoColor=47A248)
![Redis](https://img.shields.io/badge/Redis-0A0A0A?style=flat-square&logo=redis&logoColor=DC382D)

**Frontend, Mobile & Testing**  
![Next.js](https://img.shields.io/badge/Next.js-0A0A0A?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-0A0A0A?style=flat-square&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-0A0A0A?style=flat-square&logo=angular&logoColor=DD0031)
![Vue 3](https://img.shields.io/badge/Vue_2→3_%2B_Pinia-0A0A0A?style=flat-square&logo=vuedotjs&logoColor=4FC08D)
![Flutter](https://img.shields.io/badge/Flutter-0F3BFF?style=flat-square&logo=flutter&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-0A0A0A?style=flat-square&logo=jetpackcompose&logoColor=4285F4)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0A0A0A?style=flat-square&logo=tailwindcss&logoColor=06B6D4)
![Playwright](https://img.shields.io/badge/Playwright-0A0A0A?style=flat-square&logo=playwright&logoColor=2EAD33)
![k6](https://img.shields.io/badge/k6_Load_Testing-0A0A0A?style=flat-square&logo=k6&logoColor=7D64FF)

---

## `07 // TERMINAL.SH & CONNECT`

<div align="center">
  <a href="https://nabil-mahat-works.web.app">
    <img src="./assets/terminal-footer.svg" alt="TERMINAL.SH and Contact CTA" width="100%"/>
  </a>
</div>
