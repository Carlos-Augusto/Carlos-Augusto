# Projects & Technical Initiatives Portfolio

A structured record of engineering projects, architectural initiatives, and system implementations, with domain context and technology stacks.

## Index

- [1. Digital Health, Medical Devices & Regulated Systems](#1-digital-health-medical-devices--regulated-systems)
  - [Recovery Cat · EU MDR Certified Class I Medical Device Platform](#recovery-cat--eu-mdr-certified-class-i-medical-device-platform)
  - [Recovery Cat Architecture & Automated Threat Modeling (`rcc-architecture`)](#recovery-cat-architecture--automated-threat-modeling-rcc-architecture)
  - [Recovery Cat Keycloak Extensions & Custom IAM Plugins (`keycloak-plugins`)](#recovery-cat-keycloak-extensions--custom-iam-plugins-keycloak-plugins)
  - [Recovery Cat User Data Storage API (`rcc-user-data-storage-api`)](#recovery-cat-user-data-storage-api-rcc-user-data-storage-api)
  - [German COVID-19 Digital Vaccination Certificate (`CovPass` & `EU DCC`)](#german-covid-19-digital-vaccination-certificate-covpass--eu-dcc)
- [2. Distributed Systems, Blockchain & Data Integrity Platforms](#2-distributed-systems-blockchain--data-integrity-platforms)
  - [Ubirch Attestation Platform](#ubirch-attestation-platform)
  - [Ubirch Identity Service (`ubirch-id-service`)](#ubirch-identity-service-ubirch-id-service)
  - [Ubirch Token Manager (`ubirch-token-manager`)](#ubirch-token-manager-ubirch-token-manager)
  - [Ubirch Blockchain Service (`ubirch-blockchain-service`)](#ubirch-blockchain-service-ubirch-blockchain-service)
  - [Ubirch Accounting & Metering Service (`ubirch-accounting-service`)](#ubirch-accounting--metering-service-ubirch-accounting-service)
  - [Ubirch Key Service Migration Pipeline (`ubirch-key-service-migration`)](#ubirch-key-service-migration-pipeline-ubirch-key-service-migration)
  - [Ubirch Point of Certification Agent (`ubirch-poc-agent`)](#ubirch-point-of-certification-agent-ubirch-poc-agent)
  - [Ubirch Kafka Express · Kafka Microservice Framework](#ubirch-kafka-express--kafka-microservice-framework)
  - [KYCT (Know Your Customer Token) · On-Chain KYC Token](#kyct-know-your-customer-token--on-chain-kyc-token)
  - [Catalina · Ubirch Trust Platform Client & Verification Suite](#catalina--ubirch-trust-platform-client--verification-suite)
  - [Catalina Slack App · Verifiable Message Timestamping](#catalina-slack-app--verifiable-message-timestamping)
  - [Technical Debt Framework](#technical-debt-framework)
- [3. E-Commerce, SaaS & Marketing Automation Platforms](#3-e-commerce-saas--marketing-automation-platforms)
  - [pluriME Multi-Tenant Website-Builder Platform](#plurime-multi-tenant-website-builder-platform)
  - [pluriWow E-Commerce & Checkout Suite](#pluriwow-e-commerce--checkout-suite)
  - [Instream Multi-Channel Marketing Automation](#instream-multi-channel-marketing-automation)
- [4. ERP & Open-Source Contributions](#4-erp--open-source-contributions)
  - [Simple S.A. Invoicing & Data Integration Solution](#simple-sa-invoicing--data-integration-solution)
  - [Aminco Legacy ERP Modernization & Migration](#aminco-legacy-erp-modernization--migration)
  - [Ecuadorian University ERP & Official Localization of Ecuador (`LEC`)](#ecuadorian-university-erp--official-localization-of-ecuador-lec)
  - [iDempiere Core Contributions & Regional Localizations](#idempiere-core-contributions--regional-localizations)
- [5. Applied AI & Deep Learning](#5-applied-ai--deep-learning)
  - [Session Behavioral Anomaly Detection System](#session-behavioral-anomaly-detection-system)
  - [Interpretable Portfolio Management Workflow (`portafolio-workflow`)](#interpretable-portfolio-management-workflow-portafolio-workflow)
  - [User Story to Development Plan Agent Workflow (`user-story-to-dev-plan`)](#user-story-to-development-plan-agent-workflow-user-story-to-dev-plan)
- [6. Developer Tooling, CI/CD & Deployment Management](#6-developer-tooling-cicd--deployment-management)
  - [Cherry Change · Deployment Lifecycle & Release Management Platform](#cherry-change--deployment-lifecycle--release-management-platform)
  - [Ubirch Scala Client SDK (`ubirch-client-scala`)](#ubirch-scala-client-sdk-ubirch-client-scala)
  - [Ubirch Protocol Verifier for JavaScript (`ubirch-protocol-js`)](#ubirch-protocol-verifier-for-javascript-ubirch-protocol-js)
  - [Ubirch Kafka Service Template (`ubirch-kafka-service-template`)](#ubirch-kafka-service-template-ubirch-kafka-service-template)
  - [ZooKeeper Service Discovery & Leader Election Framework (`zookeeper-service-discovery`)](#zookeeper-service-discovery--leader-election-framework-zookeeper-service-discovery)
  - [Distributed Attestation Load Testing & Simulation Suite (`load-tests-sim`)](#distributed-attestation-load-testing--simulation-suite-load-tests-sim)

## 1. Digital Health, Medical Devices & Regulated Systems

### Recovery Cat · EU MDR Certified Class I Medical Device Platform
- **Role & Organization**: Head of Development · Recovery Cat GmbH (Berlin, Germany), later acquired by Resilience Care
- **Domain & Ecosystem**: Digital Mental Health, Measurement-Based Care (MBC), Remote Patient Monitoring (RPM), Charité – Universitätsmedizin Berlin spin-off, Berlin Institute of Health (BIH) Digital Health Accelerator, Techniker Krankenkasse (TK) statutory reimbursement contract.
- **Technologies**: EU MDR 2017/745 (Class I SaMD), Scala, TypeScript, Angular, React, Node.js, WebRTC, Keycloak (OIDC/OAuth2), Progressive Web Apps (PWA), Docker, GitLab CI/CD, Threagile (Threat Modeling), Trivy (Vulnerability Scanning), Cross-Browser E2E Testing, Scrum.
- **Key Deliverables & Practical Impact**:
  - **SaMD Architecture & Regulatory Threat Modeling**: Owned the end-to-end software architecture and regulatory security posture for an EU MDR 2017/745 certified Class I Medical Device, protecting psychiatric patient data across inpatient and outpatient care pathways deployed in ~20 German hospital networks and psychiatric clinics.
  - **WebRTC Signaling Rebuild**: Rebuilt the real-time WebRTC signaling service from the ground up, replacing the original JavaScript implementation with a modern, secure Scala backend. Patient information now transferred reliably between the clinician and patient apps, and support tickets about transfer problems stopped completely.
  - **Patient Data Migration to Backend**: Moved patient data from PWA browser storage to the backend through an automated, encrypted migration without data loss. This resolved the data-loss issues and let patients use the app on other devices, for example after changing phones.
  - **IAM Integration (Keycloak)**: Evaluated Keycloak against SaaS identity providers and chose it for data sovereignty and GDPR compliance with health data. Designed and deployed a multi-tenant, custom-branded Keycloak Identity & Access Management (OIDC/OAuth2) infrastructure, migrating unauthenticated PWA endpoints to role-based access control (RBAC) with per-role session policies.
  - **Security Scanning & Checks in CI/CD**: Set up the GitLab CI/CD pipelines to run Trivy container scans, unit and end-to-end tests, and architecture checks on every build.
  - **Cross-Browser E2E Testing in CI**: Added end-to-end test runs across multiple browsers to the GitLab CI pipeline, so every change to the patient and clinician PWAs was checked in each supported browser before release.
  - **Unit Test Coverage**: Raised unit test coverage from 10% to between 71% and 90%, depending on the project.
  - **Release Frequency**: Increased production deployments from 3 to 10 or more per year.
  - **Code Reviews & Definition of Done**: Made code reviews mandatory for every change and introduced a Definition of Done for the team.
  - **Kubernetes Provider Migration**: Moved the Kubernetes workloads to a new provider without data loss.
  - **TypeScript Frontend & Node.js Work**: Added features and modules to the existing patient and clinician PWAs with TypeScript and Angular, and worked on Node.js services alongside the Scala and Java backends.
  - **AI Coding Agents in Daily Work**: Tested different coding agents (Junie, Claude, GitHub Copilot) with the tech team during normal development work. Moved from using the agents directly to custom agent rules and harnesses, which reduced the amount of unneeded, verbose code they generated.
  - **Team Leadership & Mentoring**: Held 1:1s with the developers, kept the team aligned on priorities, and mentored them, while staying hands-on in the code.

### Recovery Cat Architecture & Automated Threat Modeling (`rcc-architecture`)
- **Role & Organization**: Head of Development · Recovery Cat GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Medical Device Security Architecture, STRIDE Threat Modeling, EU MDR 2017/745.
- **Technologies**: Threagile (Code-as-Threat-Model, Go/YAML), Docker, GitLab CI/CD, Scaleway Kapsule (Kubernetes), Hetzner Bare Metal & Cloud, Traefik, Keycloak (OIDC), PostgreSQL, WebRTC/STUN, Python.
- **Key Deliverables & Practical Impact**:
  - **Executable Threat Model & Architecture-as-Code**: Wrote and maintained the code-driven architecture specification and threat model, mapping 34 technical assets, 16 data assets, 13 trust boundaries, and 44 communication links, with risk reports and data flow diagrams generated automatically for compliance.
  - **Infrastructure-Based Risk Modeling**: Modeled 300 STRIDE/ASVS security risks against the infrastructure actually built, kept as a threat model separate from the CI pipelines. This gave the team an organized process to assess, prioritize, and track each risk.
  - **Cloud Provider Evaluation**: Evaluated Scaleway, OVH, AWS, and Hetzner against technical, legal, and organizational requirements as the basis for selecting the cloud providers.
  - **Multi-Cloud Infrastructure**: Designed and built the operational deployment topology spanning Scaleway Kapsule Kubernetes (production apps, monitoring, and Flux GitOps), dedicated managed PostgreSQL clusters, Hetzner VM infrastructure (STUN signaling, GitLab CI runners), and Jointech Bare Metal hosts (Zammad, Matomo).
  - **From Local-Only Data to Accounts & Backend Storage**: Took over the first version of the apps, built by another developer, which had no user accounts and kept all patient data in the browser. Developed the client and backend components for user accounts and secure remote storage, moving the apps from local-only storage without accounts to authenticated accounts with backend storage. This resolved the data-loss issues and made multi-device use possible.

### Recovery Cat Keycloak Extensions & Custom IAM Plugins (`keycloak-plugins`)
- **Role & Organization**: Head of Development · Recovery Cat GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Medical IAM & Multi-Realm Sync, Custom Keycloak SPI Extensions, Multi-Realm Healthcare Architecture, German Statutory Health Insurance Integration (§ 290 SGB V).
- **Technologies**: Java 17, Keycloak 26.5 (Quarkus runtime), Keycloak Server SPIs (Authenticator, Event Listener, Validator, custom Provider SPI), React, TypeScript, Jakarta RESTful Web Services 3.1, JBoss Logging, Lombok, Maven (Shade, Enforcer, Spotless, PMD), JUnit 5, Mockito, Docker, GitLab CI/CD.
- **Key Deliverables & Practical Impact**:
  - **Client-Driven Role & Group Assignment Authenticator**: Built custom Keycloak authentication flow interceptors that map and validate user groups and role privileges based on the calling OIDC client (clinician app or patient app).
  - **German Health Insurance Number (KVN) Checksum Validator**: Implemented strict server-side validation of German statutory health insurance numbers (§ 290 SGB V 10-digit checksum algorithm), preventing invalid medical reimbursement registrations.
  - **Clinic & Profile Sync Between Realms**: Built custom Event Listeners and cross-realm validators that synchronize healthcare clinic organizations and update user profile metadata, attributes, and i18n localizations dynamically between administrative and clinical realms.
  - **Insurance Catalog Provider SPI & Cache**: Designed and built a custom Keycloak Provider SPI that fetches, caches (with time-to-live eviction), and synchronizes statutory and private health insurance catalogs, with automated User Profile attribute schema enrichment.
  - **Keycloak Account UI**: Built the Keycloak Account UI, where users manage their own account, with React and TypeScript on top of Keycloak's built-in components.
  - **Age Eligibility Validation**: Created configurable minimum/maximum age validators embedded into Keycloak User Profile registration flows for clinical trial and psychiatric SaMD eligibility compliance.

### Recovery Cat User Data Storage API (`rcc-user-data-storage-api`)
- **Role & Organization**: Head of Development · Recovery Cat GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Regulated Medical Device Backend, Encrypted Client-Side Data Storage & Backup, Multi-Tenant OIDC RBAC, SOUP Regulatory BOM Compliance (IEC 62304 & EU MDR).
- **Technologies**: Java 21, Quarkus (REST Jackson, Hibernate ORM Panache, OIDC Multi-Tenant, SmallRye Fault Tolerance, SmallRye Health, Micrometer Prometheus, Scheduler), PostgreSQL 17 (JSONB), Liquibase, MapStruct, Hypersistence Utils, JSON Schema Validation, Lombok, Spotless, PMD, JaCoCo, REST-Assured, Gradle, Docker Jib & Harbor Registry, GitLab CI/CD.
- **Key Deliverables & Practical Impact**:
  - **Encrypted Health Data Storage**: Designed and built a compliant REST backend for storing and synchronizing encrypted clinical client state across 12 distinct health data types, using PostgreSQL JSONB storage with time-sorted identifiers and JSON Schema validation.
  - **Multi-Tenant JWT Issuer Resolution**: Implemented custom Quarkus OIDC tenant resolution that inspects the JWT issuer across the clinical and patient Keycloak realms, establishing unified security contexts with fine-grained RBAC policies for patients, clinicians, and administrators.
  - **Insurance Catalog API for Keycloak**: Built API-key protected internal integration endpoints serving active German health insurance catalogs directly to the Keycloak IAM plugins.
  - **SOUP/SBOM Generator for Audits**: Wrote tooling that extracts Software of Unknown Provenance (SOUP) lists from Gradle dependency trees for IEC 62304 & EU MDR Class I medical device technical file audits and post-market surveillance.
  - **Retry Handling & Usage Metrics**: Integrated SmallRye retry handling for optimistic concurrency and constraint collisions, alongside scheduled Prometheus gauges tracking active patient and clinician counts.

### German COVID-19 Digital Vaccination Certificate (`CovPass` & `EU DCC`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: National Public Health Infrastructure, EU Digital COVID Certificate (EU DCC), German Federal Ministry of Health (BMG) consortium partnership with IBM and Bechtle/GovOS.
- **Technologies**: Scala, Akka (Actors, HTTP, Streams), Apache Kafka, Apache Cassandra, PostgreSQL, Cryptographic Signing (ECDSA/Ed25519), High-Throughput REST APIs.
- **Key Deliverables & Practical Impact**:
  - **National Vaccination Certificate Backend**: Delivered core backend streaming, verification and signing components for the official German Vaccination Proof (*Digitales Impfzertifikat*), integrating thousands of pharmacies (DAV), vaccination centers, and medical practices into the EU DCC trust gateway. More than 250 million certificates were issued.
  - **BSI Security Review**: Components underwent security review by the BSI (German Federal Office for Information Security).

## 2. Distributed Systems, Blockchain & Data Integrity Platforms

### Ubirch Attestation Platform
- **Role & Organization**: Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Cryptographic Data Integrity, IoT & Sensor Attestation, Distributed Ledger Anchoring.
- **Technologies**: Scala, Java, JavaScript, Apache Kafka, Apache Cassandra, PostgreSQL, Redis, JanusGraph, Merkle Tree Aggregations, Blockchain Anchoring (IOTA, Ethereum incl. Bloxberg & GovDigital, Polygon).
- **Key Deliverables & Practical Impact**:
  - **Event-Driven Ingestion Pipeline**: Co-developed and maintained the message ingestion microservices (decoding, signature verification, device certificate validation, and high-throughput serialization) handling continuous streams of cryptographic data packets.
  - **Merkle Tree Event Log & Multi-Chain Anchoring**: Built the event log service that aggregates cryptographic hashes into linked Merkle trees and periodically anchors root hashes into public ledgers (IOTA, Ethereum, Polygon), generating tamper-proof timestamps and verifiable proofs of existence.
  - **JavaScript Verification Library**: Built the open-source JavaScript library that verifies signed Ubirch Protocol Packets in the browser and in Node.js (see `ubirch-protocol-js`).
  - **Certificate Storage**: Designed a multi-tier storage layer using Cassandra, JanusGraph, and Redis for fast verification and cryptographic lineage tracing across thousands of connected devices.
  - **Team Leadership & Mentoring**: As lead, held 1:1s with the developers, kept the team aligned on priorities, and mentored them, while staying hands-on in the code.

### Ubirch Identity Service (`ubirch-id-service`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Public Key Infrastructure (PKI), Decentralized Identity (DID), Cryptographic Key Lifecycle & Device Attestation.
- **Technologies**: Scala, Monix, Scalatra, Apache Cassandra (Quill), Apache Kafka (Ubirch Kafka Express), Ed25519, ECDSA, X.509 Certificates, Docker, Prometheus.
- **Key Deliverables & Practical Impact**:
  - **Public Key Service**: Designed and developed the central identity management microservice handling public key registration, verification, and cryptographic lifecycle management for thousands of IoT devices and identity anchors using Monix and Scalatra.
  - **Multi-Algorithm Cryptographic Key Storage**: Built persistence and retrieval pipelines on Apache Cassandra, supporting Ed25519 and ECDSA public key algorithms, certificate chains, and key revocation lists.
  - **Key Lifecycle Events on Kafka**: Integrated bidirectional Apache Kafka event streaming for instant pub/sub notification of key lifecycle transitions (activation, expiration, and invalidation) across all downstream verification services.
  - **Signature Verification API**: Designed RESTful and streaming verification endpoints enforcing cryptographic signature validation against registered public keys.

### Ubirch Token Manager (`ubirch-token-manager`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Multi-Tenant Access Control, Scoped Token Delegation, API Security & Authorization Infrastructure.
- **Technologies**: Scala, Monix, Scalatra, Apache Cassandra (Quill), JWT, SHA-256 Token Hashing, Keycloak OIDC, Docker, Prometheus.
- **Key Deliverables & Practical Impact**:
  - **Scoped Access Tokens**: Designed and implemented a multi-tenant token management service issuing cryptographically signed JWTs with fine-grained, per-capability scopes.
  - **Hierarchical Token Delegation & Sub-Token Trees**: Built hierarchical sub-token generation workflows allowing master accounts and enterprise tenants to delegate restricted access rights and expiration policies to downstream devices and automated services.
  - **Cassandra Persistence & SHA-256 Token Verification**: Built a validation and persistence pipeline using Apache Cassandra with SHA-256 token hashing for fast token lookup and authorization checks.
  - **Keycloak Integration**: Integrated with the Keycloak IAM, translating user identity contexts and bearer tokens into short-lived service tokens for secure inter-service communication.

### Ubirch Blockchain Service (`ubirch-blockchain-service`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Distributed Ledger Technology (DLT), Multi-Chain Anchoring, Public Consensus Validation & Proof of Existence.
- **Technologies**: Scala, Java, IOTA (Native C/JNI & Rust Client), Ethereum/EVM (Web3j) incl. Bloxberg & GovDigital, Polygon, Apache Kafka, Prometheus.
- **Key Deliverables & Practical Impact**:
  - **Multi-Chain Anchoring Service**: Developed a multi-chain ledger dispatching microservice that consumes aggregated Merkle tree root hashes from Kafka and asynchronously commits cryptographic anchors to IOTA, Ethereum, and Polygon, plus Ethereum-based networks such as Bloxberg and GovDigital. The set of supported chains changed over time.
  - **Native IOTA Bindings (JNI)**: Built native JVM-to-C/Rust JNI bindings for the IOTA client library, optimizing transaction payload serialization, tip selection, and proof-of-work delegation under high message volume.
  - **Dynamic Gas Management & Balance Telemetry**: Implemented automated gas price estimation, wallet balance monitors, and Prometheus alerting to keep transactions going out during network congestion.
  - **Verifiable Transaction Receipt Pipeline**: Built asynchronous receipt generation and validation pipelines returning immutable blockchain transaction hashes and block numbers to the Ubirch attestation lineage.

### Ubirch Accounting & Metering Service (`ubirch-accounting-service`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Usage Metering, Multi-Tenant Billing Telemetry, High-Volume Event Accounting & Auditability.
- **Technologies**: Scala, Monix, Scalatra, Apache Cassandra, PostgreSQL (Flyway), Apache Kafka, Keycloak JWT, Prometheus, Docker.
- **Key Deliverables & Practical Impact**:
  - **Usage Accounting Service**: Designed and built an event-driven accounting platform tracking, partitioning, and aggregating billable cryptographic operations (anchoring and verification requests).
  - **Dual-Channel Ingestion & Cassandra Partitioning**: Designed dual Kafka streaming and RESTful HTTP batch ingestion endpoints persisting time-partitioned accounting records into Apache Cassandra for high-write scalability.
  - **Asynchronous Enrichment & Aggregation Jobs**: Built dedicated background enrichment workers using PostgreSQL and Flyway to aggregate raw transaction volumes into monthly tenant usage reports with tag-based filtering.
  - **Customer Usage APIs**: Implemented Keycloak OIDC/JWT-authenticated query endpoints allowing enterprise customers to audit, monitor, and export real-time consumption and quota analytics.

### Ubirch Key Service Migration Pipeline (`ubirch-key-service-migration`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Database Migration, Graph-to-Columnar Schema Translation, Data Modernization.
- **Technologies**: Scala, Neo4j, Apache HttpClient, JSON4S, CSV Audit Reporting, Docker.
- **Key Deliverables & Practical Impact**:
  - **Neo4j to Cassandra Migration**: Built an automated data migration pipeline extracting historical cryptographic public keys from legacy Neo4j graph databases and translating them into the modern Identity Service Cassandra store. All keys were migrated without data loss.
  - **Batch Migration with Retries**: Implemented batch extraction with cursor pagination, payload normalization, and REST dispatching to Identity Service endpoints with cryptographic verification and retry handling.
  - **Migration Audit Reports**: Integrated automated dual-stream reconciliation generating detailed CSV transaction logs and summary reports tracking migrated, updated, and failed key records for regulatory verification.

### Ubirch Point of Certification Agent (`ubirch-poc-agent`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Edge Certification, Hybrid Cloud/On-Premise Gateway, EU Digital Health Interoperability.
- **Technologies**: Scala, Monix, Scalatra, STTP, Ubirch Protocol (UPP), EU Digital COVID Certificate (EU DCC & Base45), Bouncy Castle, Prometheus, Docker.
- **Key Deliverables & Practical Impact**:
  - **On-Premise Certification Agent**: Developed an on-premise and hybrid-cloud certification agent using Scalatra and Monix, acting as a facade that coordinates cryptographic UPP signing and EU DCC health certificate generation.
  - **Local & Remote Signing with Fallback**: Built request distribution pipelines using STTP, multiplexing certification workloads across local UPP signers and remote certification APIs with automated fallback and error buffering.
  - **Lightweight Edge Deployment**: Designed lightweight, containerized edge deployment profiles ensuring reliable Base45 payload encoding and certificate issuance in low-connectivity or security-restricted hospital/testing center environments.

### Ubirch Kafka Express · Kafka Microservice Framework
- **Role & Organization**: Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Event-Driven Architecture, High-Throughput Stream Processing, JVM Microservices, Developer Experience & Framework Tooling.
- **Technologies**: Scala, Apache Kafka, Prometheus, JVM Concurrency (Futures/Actors), Maven/SBT.
- **Key Deliverables & Practical Impact**:
  - **Shared Kafka Service Framework**: Designed and implemented a generic component abstraction simplifying Kafka consumer and producer initialization across microservices, with unified configuration, deserialization/serialization pipelines, and multi-topic routing.
  - **Consumer Runner with Back-Pressure**: Built a consumer runner with back-pressure, partition rebalance handling, configurable commit and retry policies, and ready-made consumers for common message formats.
  - **Two-Tier Error Handling**: Implemented two-tier error handling that separates transient failures on single records from fatal partition or broker errors that need escalation.
  - **Metrics & Graceful Shutdown**: Integrated real-time Prometheus throughput and lag monitoring, alongside JVM shutdown hooks that let consumers and producers finish in-flight work before redeployments.

### KYCT (Know Your Customer Token) · On-Chain KYC Token
- **Role & Organization**: Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Web3, Self-Sovereign Identity, Privacy-Preserving Compliance, Deutsche Telekom & T-Mobile US Innovation Ecosystem.
- **Technologies**: Solidity, ERC-721 Smart Contracts, Ethereum, Polygon, Non-PII Verification Patterns.
- **Key Deliverables & Practical Impact**:
  - **"Best Solution" Award**: Won **"Best Solution"** at the international T-Challenge 2022/2023 (*Human-Centered Web3 & 5G Innovation*), run by Deutsche Telekom, T-Mobile US, and T-Labs, chosen from 282 teams across 53 countries for privacy-preserving decentralized tokenization.
  - **KYC Tokens on Ethereum & Polygon**: Designed and built KYCT, an on-chain identity verification mechanism using ERC-721 non-fungible tokens on Ethereum and Polygon.
  - **KYC Checks Without Personal Data**: Enabled decentralized finance (DeFi) protocols and Web3 dApps to cryptographically verify user KYC compliance and accreditation without exposing underlying Personally Identifiable Information (PII).

### Catalina · Ubirch Trust Platform Client & Verification Suite
- **Role & Organization**: Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Cryptographic Data Integrity, Verifiable Data Auditing, Trust-as-a-Service Cloud APIs.
- **Technologies**: Java, Scala, REST APIs, Cryptographic Micro-Certificates, Merkle Tree Anchoring, Public Ledgers.
- **Key Deliverables & Practical Impact**:
  - **Multi-Source Micro-Certificate Dispatch**: Built client interface modules enabling automated generation and dispatch of cryptographic micro-certificates from diverse data sources (local files, arbitrary text payloads, user inputs, and static strings) to the Ubirch Trust Service.
  - **Verification Tooling**: Built verification tooling that checks micro-certificates against their public ledger anchors, proving when the data existed and that it has not changed.
  - **Integration for Third-Party Systems**: Simplified integration pipelines for third-party systems to embed cryptographic attestation and lineage tracking directly into upstream data ingestion workflows.

### Catalina Slack App · Verifiable Message Timestamping
- **Role & Organization**: Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: ChatOps, Communication Integrity, Immutable Audit Trails.
- **Technologies**: Slack API & Bot Framework, Webhooks, RESTful Integrations, Cryptographic Hashing, Ubirch Trust Service.
- **Key Deliverables & Practical Impact**:
  - **Message Timestamping in Slack**: Developed a Slack integration enabling teams to generate tamper-proof, verifiable timestamps and cryptographic snapshots of messages directly inside communication channels.
  - **Audit Trails from Chat**: Automated the conversion of critical chat decisions, operational incidents, and contractual exchanges into immutable proofs anchored via the Ubirch Trust Service.
  - **Verification Inside Slack**: Added slash commands and message actions that let any channel participant audit and verify message integrity without leaving the Slack client.

### Technical Debt Framework
- **Role & Organization**: Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Software Architecture, Engineering Governance, Radar Metrics, CI/CD Quality Gates.
- **Technologies**: Architectural Decision Records (ADRs), Automated CI Testing Suites.
- **Key Deliverables & Practical Impact**:
  - **6-Dimension Evaluation Framework**: Designed and put into practice a structured technical debt assessment matrix across Security, Compliance, Performance, Modifiability, Testability, and Usability/DX.
  - **Ongoing Refactoring Program**: Guided multi-year codebase refactoring programs, maintaining an 80/20 delivery-to-refactoring balance that continuously reduced vulnerability surface area while feature work continued.

## 3. E-Commerce, SaaS & Marketing Automation Platforms

### pluriME Multi-Tenant Website-Builder Platform
- **Role & Organization**: Senior Software Engineer · pluriME International Inc. (Bahamas / USA), remote from Bogotá, Colombia
- **Domain & Ecosystem**: Multi-Tenant SaaS, SMB Digital Enablement, Cloud Content Management.
- **Technologies**: RESTful APIs, Throttling & Rate-Limiting Systems, Java/JVM, Relational Databases, Modular Cloud Services.
- **Key Deliverables & Practical Impact**:
  - **Site Builder**: Developed core platform modules enabling non-technical users to build, customize, and publish digital storefronts, portfolios, and custom domains in minutes.
  - **Store Modules**: Built full-lifecycle business modules including dynamic product catalogs, inventory management, automated invoicing, and shopping cart checkouts.
  - **API Tier & Rate Limiting**: Built scalable REST APIs and rate-limiting/throttling subsystems to keep the backend stable during traffic spikes.
  - **Team Mentoring**: Mentored the developers on the team.

### pluriWow E-Commerce & Checkout Suite
- **Role & Organization**: Senior Software Engineer · pluriME International Inc. (Bahamas / USA), remote from Bogotá, Colombia
- **Domain & Ecosystem**: E-Commerce, Payment Integration, Automated Sales Funnels.
- **Technologies**: Stripe API, Payment Gateway Integrations, Sales Automation, Java.
- **Key Deliverables & Practical Impact**:
  - **Payment Processing**: Built the pluriWow checkout flow, integrating Stripe for automated credit card handling, recurring billing, and multi-currency transactions.
  - **Order Fulfillment Automation**: Implemented backend sales automation that handled fulfillment, notifications, and invoicing for merchants.

### Instream Multi-Channel Marketing Automation
- **Role & Organization**: Senior Software Engineer · pluriME International Inc. (Bahamas / USA), remote from Bogotá, Colombia
- **Domain & Ecosystem**: Marketing Automation, Omnichannel Campaign Management, Conversion Analytics.
- **Technologies**: Social Media APIs (Facebook, Twitter/X, LinkedIn), Email/SMS Gateways, CTA Tracking Analytics, REST APIs.
- **Key Deliverables & Practical Impact**:
  - **Multi-Channel Campaign Broadcasting**: Built a marketing automation suite (HubSpot alternative) allowing cross-channel composition, scheduling, and multi-network broadcasting across social platforms, email, and SMS.
  - **Real-Time Conversion Analytics**: Developed real-time Call-To-Action (CTA) tracking and conversion telemetry, giving marketers conversion metrics per campaign.

## 4. ERP & Open-Source Contributions

### Simple S.A. Invoicing & Data Integration Solution
- **Role & Organization**: Senior Software Engineer Contractor · Iteria (Bogotá, Colombia)
- **Domain & Ecosystem**: Billing, Electronic Invoicing, Data ETL.
- **Technologies**: iDempiere, OSGi, Java, SQL, Batch ETL.
- **Key Deliverables & Practical Impact**:
  - **Invoicing Plugin**: Developed a decoupled OSGi plugin on iDempiere to automate electronic invoicing and financial data synchronization for Simple S.A.

### Aminco Legacy ERP Modernization & Migration
- **Role & Organization**: Software Engineer, later Senior Software Engineer · Global QSS (Bogotá, Colombia)
- **Domain & Ecosystem**: ERP Modernization, Database Migration, Legacy Refactoring.
- **Technologies**: Compiere 2.5b, iDempiere 1.0, OSGi Plugin Architecture, Database Schema Migration, Java.
- **Key Deliverables & Practical Impact**:
  - **Compiere to iDempiere Migration**: Led the full-cycle migration of Aminco's core ERP from legacy Compiere 2.5b to iDempiere 1.0.
  - **OSGi Modularization**: Refactored complex proprietary customizations into isolated OSGi bundles, so later iDempiere upgrades no longer broke client customizations.

### Ecuadorian University ERP & Official Localization of Ecuador (`LEC`)
- **Role & Organization**: Software Engineer · Global QSS (Bogotá, Colombia)
- **Domain & Ecosystem**: Higher Education ERP, Statutory Tax & Regulatory Compliance.
- **Technologies**: iDempiere, OSGi, Open-Source Development, Ecuadorian Tax Engine.
- **Key Deliverables & Practical Impact**:
  - **Higher Education Implementation**: Designed customized ERP modules for university administration, academic fees, and billing workflows.
  - **Official Open-Source Localization (LEC)**: Promoted statutory compliance modules into the official open-source Localization of Ecuador (LEC) for iDempiere, giving the regional community shared tax compliance tooling.

### iDempiere Core Contributions & Regional Localizations
- **Role & Organization**: Software Engineer · Global QSS & Open Source Community (Bogotá, Colombia)
- **Domain & Ecosystem**: Global Open-Source ERP (iDempiere Project), International Financial Systems.
- **Technologies**: iDempiere Core, Localization of Colombia (LCO), Financial Reporting Engines, Java, i18n.
- **Key Deliverables & Practical Impact**:
  - **Core Engine Contributions**: Submitted upstream patches, bug fixes, and performance improvements to the central iDempiere codebase.
  - **Internationalization & LCO**: Contributed to the official Localization of Colombia (LCO) and translated the complete iDempiere Setup Wizard into Spanish.
  - **Accounting & Reconciliation Modules**: Built customized accounting, reconciliation, and financial reporting modules for clients in Colombia and the USA (including TrekGlobal client ecosystems).

## 5. Applied AI & Deep Learning

### Session Behavioral Anomaly Detection System
- **Role & Organization**: Software Engineer · Personal Project (Berlin, Germany)
- **Domain & Ecosystem**: Anomaly Detection, Session Behavioral Analytics, IAM & API Gateway Security, Zero-Trust Architecture.
- **Technologies**: Python, PyTorch, ONNX, Autoencoders, Cyclic Feature Encoding, Dynamic Thresholding.
- **Key Deliverables & Practical Impact**:
  - **Unsupervised Deep Learning Autoencoder**: Built an unsupervised deep learning anomaly detection architecture trained exclusively on normal behavioral sessions, eliminating dependency on labeled attack datasets.
  - **Symmetric Deep Architecture & Linear Output**: Designed a 5-layer symmetric network (11 input features compressed to a 6-dimensional latent space) with unbounded linear output to maximize reconstruction error penalties on extreme behavioral outliers.
  - **Feature Preprocessing & Separate User Models**: Implemented sine/cosine cyclic encodings for temporal signals (hour, day of week), logarithmic compression for geolocation distance, and separate models for standard vs. privileged user workloads.
  - **Explainability & ONNX Export**: Integrated per-feature reconstruction error attribution ranking root-cause anomaly signals for incident review, and exported the models to ONNX so they can run inside JVM services.

### Interpretable Portfolio Management Workflow (`portafolio-workflow`)
- **Role & Organization**: Software Engineer · Personal Project (Berlin, Germany)
- **Domain & Ecosystem**: Personal Wealth Management, Interpretable Context Methodology, Multi-Stage Analytical Pipelines, Financial Auditing & Rebalancing.
- **Technologies**: Python 3.9+ (standard library only), Yahoo Finance API, CoinGecko API, YAML, Vector SVG Graphics, Markdown Reporting, unittest.
- **Key Deliverables & Practical Impact**:
  - **Six-Stage Auditable Pipeline**: Designed and implemented a decoupled 6-stage data pipeline based on the *Interpretable Context Methodology* (arXiv:2603.16021), where intermediate YAML artifacts act as verifiable, human-in-the-loop audit and correction surfaces. It can be deployed on any modern AI agent as long as it can reason and use tools.
  - **Multi-Asset Price Retrieval**: Built zero-dependency price retrieval modules querying live quotes and historical spot data for equities, ETFs, and cryptocurrencies with built-in rate-limit handling and YAML schema normalization.
  - **Valuation & Asset Allocation**: Developed scripts computing total holdings value, liquid cash reserves, total portfolio net worth, and granular percentage allocations across asset classes and individual instruments.
  - **Zero-Dependency SVG Visualizations & Markdown Reporting**: Implemented vector charting that generates multi-tier SVG distribution visualizations (overall asset classes vs. ETF breakdowns) and consolidated Markdown summaries.
  - **History & Trend Analysis**: Created historical analysis and backfill tooling to aggregate archived run snapshots, compute temporal deltas and asset drift, and generate trend comparisons across customizable date ranges and offsets.
  - **Automated Test Suite & Character Sanitization**: Built a unittest suite covering valuation mathematics, distribution logic, and schema integrity, accompanied by encoding sanitization tooling to enforce repository-wide character and formatting hygiene.

### User Story to Development Plan Agent Workflow (`user-story-to-dev-plan`)
- **Role & Organization**: Software Engineer · Personal Project (Berlin, Germany)
- **Domain & Ecosystem**: Agentic Software Delivery Planning, Interpretable Context Methodology (arXiv:2603.16021), Human-in-the-Loop Review, Requirements Traceability.
- **Technologies**: Claude Code, Markdown Stage Contracts, Python (workflow generators), INVEST, Given/When/Then Scenarios.
- **Key Deliverables & Practical Impact**:
  - **Five-Stage Planning Pipeline**: Designed and built an agent workspace in Claude Code that turns one user story into a reviewable development plan through five stages: story analysis, requirements, technical design, task breakdown, and the final plan. Each stage gives the agent a different role (business analyst, requirements engineer, architect, tech lead, delivery lead).
  - **Folder Structure Instead of an Orchestration Framework**: Each stage has a written contract listing its inputs, steps, and outputs, and the agent loads only the files that contract names, keeping each stage at about 2,000 to 8,000 tokens of context. Requirements never see technology choices, and the design stage never re-reads the raw story.
  - **Human Review Between Stages**: The agent stops after every stage and waits for review. It must get every open question answered or turned into an explicit assumption before moving on, and edits made by the reviewer take priority over its own earlier output. It also flags downstream stages as stale when an earlier output changes.
  - **End-to-End Traceability**: Defined a shared ID scheme for acceptance criteria, requirements, design decisions, components, tasks, risks, and milestones, with checks in both directions so that every acceptance criterion reaches a task and a milestone, and every task traces back to a requirement or carries a stated reason.
  - **Built-In Quality Checks**: Each stage ends with a checklist the agent runs before saving (no unmeasurable adjectives, estimates as ranges with confidence levels, inferences marked as such, no invented facts about the team), and the final stage re-checks the plan against the requirements to catch added or dropped scope.
  - **Reusable Setup**: A one-time questionnaire configures team, stack, estimation unit, Definition of Done, and risk appetite, so the same workspace can be copied to another project.

## 6. Developer Tooling, CI/CD & Deployment Management

### Cherry Change · Deployment Lifecycle & Release Management Platform
- **Role & Organization**: Software Engineer · Personal Project (Berlin, Germany)
- **Domain & Ecosystem**: DevOps Tooling, Release Management, Deployment Lifecycle Tracking & Team Management.
- **Technologies**: Ruby on Rails, Sidekiq, Redis, PostgreSQL, Docker, Docker Compose, Background Job Processing, Charting & Analytics Dashboards.
- **Key Deliverables & Practical Impact**:
  - **Deployment Tracking Across Environments**: Built a release management platform to coordinate and track software deployments across progressive environments (Development, Staging, and Production).
  - **Team Coordination & Access Management**: Implemented granular team and resource management capabilities, organizing engineers and system resources with role-specific visibility and execution controls.
  - **Deployment Frequency Dashboards**: Designed visualization dashboards providing telemetry on deployment frequency, status distributions (daily, weekly), and release health metrics, so teams could see how often and how reliably they shipped.
  - **Asynchronous Jobs & Automated Snapshotting**: Integrated Sidekiq and Redis to run background processing for automated system state snapshots, scheduled maintenance tasks, and transactional email alerts.
  - **Docker Setup**: Built Docker and Docker Compose configurations ensuring reproducible, isolated development, staging, and deployment workflows.

### Ubirch Scala Client SDK (`ubirch-client-scala`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: JVM SDK, Cryptographic Protocol Implementation, Client-Side Data Integrity & Key Resolution.
- **Technologies**: Scala, Ubirch Protocol Packet (UPP), Ed25519/ECDSA, Skinny HTTP Client, JSON4S, Maven/SBT.
- **Key Deliverables & Practical Impact**:
  - **Scala Cryptographic SDK**: Developed the official JVM client library implementing the binary Ubirch Protocol Packet (UPP) specification for client-side data hashing, signing, and verification.
  - **Extensible Protocol Signers & Verifiers**: Implemented composable signing and verification components supporting pluggable keystores and multi-key verification.
  - **Dynamic Public Key Resolution**: Built public key provider abstractions with local caching and automated remote key fetching from the Ubirch Identity Service.

### Ubirch Protocol Verifier for JavaScript (`ubirch-protocol-js`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Client-Side Cryptographic Verification, Browser & Node.js SDK, Open-Source npm Package (Apache 2.0).
- **Technologies**: JavaScript, Node.js, ECDSA (elliptic), Ed25519/EdDSA, MessagePack, Webpack, Mocha, ESLint, GitHub Actions, npm.
- **Key Deliverables & Practical Impact**:
  - **UPP Verification Library**: Created and maintained the open-source library, published on npm, that checks whether a Ubirch Protocol Packet (UPP) was signed by a given public key, so web apps and Node.js services could verify data without calling a backend.
  - **Device Identity Check**: Added a verification mode that also confirms the packet belongs to the expected device or identity.
  - **Verification Against the Identity Service**: Built a mode that fetches a device's registered public keys from the Ubirch Identity Service and verifies the packet against them.
  - **EdDSA Support**: Extended the library from ECDSA to Ed25519 keys, with tests and linting added in the same change.
  - **Browser Bundle & Tests**: Set up the Webpack browser bundle, the Mocha test suite with fixtures, and the CI workflow that runs the tests on several Node.js versions.

### Ubirch Kafka Service Template (`ubirch-kafka-service-template`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Microservice Architecture, Event-Driven Streaming Boilerplate, Developer Tooling.
- **Technologies**: Scala, Apache Kafka, Ubirch Kafka Express, Typesafe Config, Prometheus Metrics, Docker, Maven.
- **Key Deliverables & Practical Impact**:
  - **Service Starter Template**: Created the reference microservice archetype and starter template using Ubirch Kafka Express to speed up new backend streaming service bootstrap across the engineering organization.
  - **Sample Pipelines**: Embedded opinionated configuration structures, JSON serialization/deserialization abstractions, and sample stream processors demonstrating end-to-end data pipelines.
  - **Operational Readiness Out of the Box**: Included Docker build specs, JVM graceful shutdown handlers, and Prometheus telemetry endpoints, so every new service started production-ready.

### ZooKeeper Service Discovery & Leader Election Framework (`zookeeper-service-discovery`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Distributed Coordination, High Availability, Dynamic Cluster Topology & Leader Election.
- **Technologies**: Java, Scala, Apache ZooKeeper, Apache Curator, Akka HTTP, Monix, Distributed Locks, Maven.
- **Key Deliverables & Practical Impact**:
  - **Distributed Coordination & Service Discovery**: Designed and built a modular service discovery framework using Apache ZooKeeper and Apache Curator enabling dynamic microservice registration, heartbeat monitoring, and automatic consumer routing.
  - **Distributed Leader Election**: Implemented leader election recipes enabling distributed worker clusters to dynamically elect leader instances for singleton job coordination and to hand over leadership automatically upon node failure.
  - **Decoupled Provider & Consumer Libraries**: Split the framework so services could register as providers or discover dependencies independently, pulling in only the side they needed.

### Distributed Attestation Load Testing & Simulation Suite (`load-tests-sim`)
- **Role & Organization**: Senior, later Lead Software Engineer · Ubirch GmbH (Berlin, Germany)
- **Domain & Ecosystem**: Performance Engineering, High-Throughput Stress Simulation, Distributed Load Generation.
- **Technologies**: Scala, Gatling, Apache Kafka, Async HTTP, Cryptographic Key Generation, Docker.
- **Key Deliverables & Practical Impact**:
  - **Load Test Suite**: Built a high-throughput load testing and benchmarking suite using Gatling and Scala to simulate real-world IoT sensor fleets transmitting thousands of cryptographic payloads.
  - **Test Data Generation**: Built synthetic dataset generators creating thousands of devices, cryptographic identities, public keys, and signed hash payloads for stress simulations.
  - **Continuous Rate & Peak Benchmark Scenarios**: Developed Gatling simulation models (continuous-rate sending and verification stress tests) benchmarking latency degradation, Kafka ingestion back-pressure, and microservice recovery thresholds under sustained load.
  - **JVM Production Diagnostics**: Used load-test findings and production telemetry (Prometheus, heap/thread dumps) to diagnose concurrency contention, memory pressure, and GC behavior in the ingestion and verification services.
