<h1 align="center">Parth Dhote</h1>
<p align="center"><strong>Backend Engineering · Distributed Systems · Financial Infrastructure · Applied AI</strong></p>
<p align="center">B.Tech, Computer Science & Engineering · IIIT Bhopal · Class of 2027</p>
<p align="center">
  <a href="#featured-engineering-projects">Projects</a> ·
  <a href="#competitive-programming">Competitive Programming</a> ·
  <a href="#technical-toolkit">Technical Toolkit</a> ·
  <a href="https://github.com/ParthDhote54?tab=repositories">All Repositories</a>
</p>

---

## About me

I build Java and Spring Boot backends where correctness matters as much as functionality. My work explores payment processing, transactional consistency, concurrency, failure recovery, database performance and reliable AI-assisted decisions.

I enjoy debugging difficult failure modes, turning business requirements into explicit invariants, and validating implementations through automated tests, reproducible experiments and engineering documentation.

**Open to:** Software Engineer (New Grad), Backend Engineer and Forward Deployed Engineer opportunities.

## Engineering & problem-solving highlights

| Competitive programming | Backend reliability | Applied AI & performance |
| :--- | :--- | :--- |
| **2,000+** DSA problems solved across platforms | **118** Stripe webhook starter CI tests passed | **281** automated FinSight AI tests |
| **1453** Codeforces peak · Specialist | **39/39** ReconGuard frozen challenge cases passed | **207+ req/s** FinSight API load test |
| **1,000+** LeetCode problems · **1766** peak rating | **7/7** Stripe worker ownership cases passed | **110/110** VerifiAI critical cases passed |

## Featured engineering projects

### 01 · Durable Webhook Inbox for Stripe Checkout

**Payment infrastructure · Crash recovery · Idempotency**

An independent Spring Boot starter for durable event acceptance and recoverable Checkout fulfillment, designed around duplicate delivery, concurrent processing and worker failures.

`Java 21` · `Spring Boot` · `PostgreSQL` · `db-scheduler` · `Flyway` · `Testcontainers`

- **Atomic event acceptance:** verify webhook signatures and persist the inbox identity and scheduler task in a single PostgreSQL transaction before HTTP 200.
- **Safe fulfillment:** deduplicate provider events and enforce one entitlement per Checkout Session through database uniqueness. Grant access only after confirmed payment.
- **Failure recovery:** bounded retries and recoverable accepted work; fixed a stale recovery callback race using transactional locking and scheduler task version checks.
- **Verified sandbox redelivery:** two HTTP 200 responses, one processing attempt and one entitlement.
- **118 tests passed on hosted Ubuntu CI**, including all **7 worker ownership cases** using actual Linux process suspension and resumption. Tested delayed ACH success/failure and worker restart recovery.

**Status:** Independent prototype; private source code. Results are from CI, controlled recovery rehearsals and Stripe sandbox validation, not live merchant traffic or Stripe endorsement.

### 02 · [ReconGuard AI](https://github.com/ParthDhote54/ReconGuard-AI)

**Financial reconciliation · ERP-style workflows · Recoverable accounting**

An end-to-end workflow for reconciling bank statements, invoices and ledger extracts with exact-decimal rules, evidence-backed exceptions, independent approvals and auditable simulated accounting.

<p align="center"><a href="https://github.com/ParthDhote54/ReconGuard-AI/blob/main/docs/media/01-reconciliation-workspace.png"><img src="https://raw.githubusercontent.com/ParthDhote54/ReconGuard-AI/main/docs/media/01-reconciliation-workspace.png" alt="ReconGuard AI product workspace showing matched payments, review items, discrepancies and approval status" width="820"></a></p>
<p align="center"><em>Product preview · Reconciliation workspace using synthetic financial records</em></p>

`Java 21` · `Spring Boot` · `FastAPI` · `React` · `PostgreSQL` · `pgvector` · `Docker`

| Engineering validation | Result |
| :--- | :--- |
| Frozen financial challenge | **36/39 → 39/39** after correcting three high-severity defects |
| Release checks / original financial cases | **11/11** and **10/10** passed |
| Two-worker terminal recovery | **3/3 jobs recovered; zero duplicate simulated postings** |

- Corrected XLSX precision loss, premature reversal balance release and duplicate invoice matching after settlement.
- Enforced tenant isolation, independent approval, version checks and receipt-verified compensating reversals.
- Validated lost-acknowledgement recovery and database restore using row counts and digests.

<p align="center"><a href="https://github.com/ParthDhote54/ReconGuard-AI/blob/main/docs/media/06-system-architecture.png"><img src="https://raw.githubusercontent.com/ParthDhote54/ReconGuard-AI/main/docs/media/06-system-architecture.png" alt="ReconGuard AI system architecture showing React, Spring Boot, FastAPI, accounting simulator and two logical PostgreSQL databases" width="820"></a></p>
<p align="center"><em>System architecture · Financial authority, transaction boundaries and simulated posting flow</em></p>

[Repository](https://github.com/ParthDhote54/ReconGuard-AI) · [59-second demo](https://github.com/ParthDhote54/ReconGuard-AI/blob/main/docs/media/reconguard-demo.mp4) · [Engineering case study](https://github.com/ParthDhote54/ReconGuard-AI/blob/main/docs/ReconGuard_AI_Engineering_Overview.pdf)

*Controlled local experiments with synthetic financial data and an accounting simulator.*

### 03 · [VerifiAI](https://github.com/ParthDhote54/VerifiAI)

**Recommendation reliability · Evidence-backed AI · Evaluation engineering**

Separates semantic relevance from mandatory candidate eligibility. Spring Boot owns business decisions and versioned preferences; FastAPI handles intelligence and retrieval. The system preserves evidence, decision history and historical replay.

`Java 21` · `Spring Boot` · `Python` · `FastAPI` · `PostgreSQL` · `pgvector` · `React`

| Evaluation | Result |
| :--- | :--- |
| Critical business validation | **110/110** passed |
| Independent challenge | **11/19 → 19/19** after corrections |
| Source-backed template claims | **53** verified |
| Evidence tampering probes | **14/14** detected |

- Separates accepted, rejected and needs-verification outcomes from retrieval scores.
- Supports versioned candidate preferences, mandatory rules and evidence-backed explanations.
- Includes reproducible evaluation suites and a React decision-inspection dashboard.

[Repository](https://github.com/ParthDhote54/VerifiAI) · [54-second demo](https://github.com/ParthDhote54/VerifiAI/blob/main/docs/screenshots/verifiai-demo.mp4) · [Benchmark results](https://github.com/ParthDhote54/VerifiAI/blob/main/docs/evaluation/benchmark-results.md)

*Evaluation results use synthetic catalogue data and frozen fixtures.*

### 04 · [FinSight AI](https://github.com/ParthDhote54/finsight-backend)

**Conversational finance · Transactional outbox · Cloud-deployed backend**

A finance copilot combining deterministic monetary calculations with LLM tool calling, tenant-scoped retrieval and asynchronous processing.

`Java 21` · `Spring Boot` · `Spring AI` · `Gemini` · `PostgreSQL` · `pgvector` · `Docker` · `Cloud Run`

- **281 automated tests across 57 classes**, including ArchUnit rules separating AI orchestration from financial calculations.
- **207+ requests/sec**, zero observed errors and p50 latency below 100 ms with 25 concurrent clients under the tested workload.
- Implemented transactional outbox claiming using `FOR UPDATE SKIP LOCKED`, idempotent consumers and retry backoff.
- Integrated 12 typed AI tools, deterministic BigDecimal services, scoped vector retrieval and citation validation.

[Backend](https://github.com/ParthDhote54/finsight-backend) · [Frontend](https://github.com/ParthDhote54/finsight-frontend)

### 05 · [Personal Finance Manager](https://github.com/ParthDhote54/personal-finance-manager)

**Secure REST APIs · SQL optimization · Multi-tenant data access**

`Java` · `Spring Boot` · `Spring Security` · `Spring Data JPA` · `PostgreSQL`

- **23.8× monthly and 3.9× yearly SQL speedup** in a hosted PostgreSQL 16 benchmark on 100,000 synthetic transactions; aggregate equivalence verified.
- **REST endpoints** with session authentication, user-scoped queries and IDOR prevention.
- **67 automated tests passed** in hosted Maven CI, with zero failures, errors or skips. [Validation run](https://github.com/ParthDhote54/personal-finance-manager/actions/runs/48491856766).
- Reduced duplicated default category rows by **99.9%** in a 1,000-user comparison.

[Backend](https://github.com/ParthDhote54/personal-finance-manager) · [Frontend](https://github.com/ParthDhote54/personal-finance-manager-frontend)

---

## Competitive programming

| Platform | Achievement |
| :--- | :--- |
| Across platforms | **2,000+ DSA problems solved** |
| Codeforces | **Specialist** · Peak rating **1453** |
| LeetCode | **1,000+ problems solved** · Peak rating **1766** |

**Core problem-solving interests:** graphs, dynamic programming, trees, segment trees, binary search, greedy algorithms and complexity analysis.

## Technical toolkit

| Area | Technologies & concepts |
| :--- | :--- |
| Languages | Java, Python, C++, SQL, TypeScript |
| Backend | Spring Boot, Spring Security, Spring Data JPA, Hibernate, FastAPI, REST APIs |
| Data | PostgreSQL, MySQL, pgvector, Flyway, indexing, query optimization |
| Reliability | ACID transactions, idempotency, row-level locking, concurrent workers, transactional inbox/outbox, retry/backoff, crash recovery |
| Applied AI | Spring AI, LLM tool calling, RAG, embeddings, hybrid retrieval, evidence validation |
| Testing | JUnit, Mockito, Testcontainers, ArchUnit, pytest, integration, load and failure testing |
| Tools & deployment | Git, GitHub Actions, Docker, Docker Compose, Google Cloud Run |
| Frontend | React, TypeScript |

## How I approach engineering

- **Correctness first:** model business invariants explicitly and enforce them at the appropriate boundary.
- **Design for failure:** consider duplicates, interrupted transactions, stale workers and uncertain external outcomes.
- **Measure rather than assume:** use repeatable benchmarks, regression tests and failure injection to support claims.
- **Keep decisions inspectable:** preserve evidence, document trade-offs and state the limits of each experiment.

---

<p align="center"><strong>Building reliable software, one verified invariant at a time.</strong></p>
<p align="center"><a href="https://github.com/ParthDhote54?tab=repositories">Explore my repositories</a></p>
