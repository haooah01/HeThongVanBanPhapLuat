# UNIFIED LEGAL KNOWLEDGE & COMPLIANCE ARCHITECTURE (VLK-001 · GLICE-0.1)

**Author:** Trần Thế Hảo  
**Document Status:** LOCKED SPECIFICATION (DRAFT v1.0.0)  
**Structural Lock Date:** 2026-11-25  
**Scope:** Vietnamese Legal Knowledge System (`VLK-001`) & Global Legal Intelligence Compliance Engine (`GLICE v0.1`)  
**Legal Notice:** Structural knowledge and compliance reference specification; does not constitute formal legal advice.

---

<a id="top"></a>
## Table of Contents & Quick Navigation Matrix

### 1. Structural Architecture Navigation (Parts I – VIII)

| Section | Core Focus | Quick Jump |
| :--- | :--- | :--- |
| **00** | **Core Declaration & Operational Principles** (6 core capabilities, canonical reasoning chain) | [Jump to Section 00](#core-principles) |
| **I** | **Six-Layer System Architecture (`VLK-001`)** (`L0` Foundation → `L5` Intelligence) | [Jump to Part I](#part-1) |
| **II** | **Legal Domain & Subdomain Taxonomy** (8 Clusters `A–H` · 57 Specialized Subsystems) | [Jump to Part II](#part-2) |
| **III** | **Legal Source Hierarchy & Validity Verification** (Official sources, 6 validity states) | [Jump to Part III](#part-3) |
| **IV** | **Normative Rule Parser & Legal Knowledge Graph** (`Legal Rule Object`, `Knowledge Graph`) | [Jump to Part IV](#part-4) |
| **V** | **12-Stage Curriculum Roadmap & Completion Standards** (`Curriculum Engine`) | [Jump to Part V](#part-5) |
| **VI** | **Canonical Data Schema (`40-Column GLICE` + `VLK Tables`)** (`C01–C40`, `JSON Seed`) | [Jump to Part VI](#part-6) |
| **VII** | **Quality Assurance, `LAW-000` Bootstrap & Deployment Status** (5 KPIs, execution priority) | [Jump to Part VII](#part-7) |
| **VIII** | **Core Internal Operational Mechanisms** (Line-by-Line Translation & Multi-Axis Jump) | [Jump to Part VIII](#part-8) |

### 2. Direct Legal Cluster Quick-Jump

> `[A. State & Constitutional Foundations](#cluster-a)` · `[B. Civil Rights & Social Relations](#cluster-b)` · `[C. Economy, Finance & Property](#cluster-c)` · `[D. Public Order, Security & Liability](#cluster-d)` · `[E. Technology, Data & IP](#cluster-e)` · `[F. Resources & Development](#cluster-f)` · `[G. Judiciary & Dispute Resolution](#cluster-g)` · `[H. International & Specialized Law](#cluster-h)`

---

<a id="core-principles"></a>
## Core Declaration & Operational Principles

This architecture transforms statutory and regulatory texts from static document repositories into an **operational, verifiable legal knowledge system**, fulfilling six core capabilities:

1. Comprehensive taxonomy across all legal domains and specialized subdomains.
2. Direct rule retrieval traceable to primary official legislative and regulatory sources.
3. Exact determination of legal validity status and amendment lineage at any specific legal point in time.
4. Structural binding of rules to legal subjects, regulated conduct, rights, obligations, sanctions, and legal consequences.
5. Real-world scenario analysis and compliance risk evaluation.
6. Continuous updating, cross-referencing, and verification upon legislative or policy changes.

### Canonical Legal Reasoning Chain

Every legal issue and compliance scenario must be resolved along the deterministic pipeline:

`EVENT / CONDUCT → LEGAL SUBJECT → LEGAL RELATIONSHIP → STATUTORY BASIS → APPLICABILITY CONDITIONS → RIGHTS / OBLIGATIONS / PROHIBITIONS → CONSEQUENCES / SANCTIONS → ENFORCEMENT & DISPUTE MECHANISM`

Never conclude legality or violation based solely on the label of an act; always verify constituent elements, validity status, territorial/personal scope, and conflict-of-law rules.

`[↑ Back to Top](#top)` · `[→ Proceed to Part I: 6-Layer Architecture](#part-1)`

---

<a id="part-1"></a>
## Part I: Six-Layer System Architecture (VLK-001)

- **L0 — LEGAL FOUNDATION:** Constitution, rule-of-law principles, sovereignty, human rights, and fundamental citizen rights.
- **L1 — LEGAL STRUCTURE:** Legal system hierarchy, branches of law, primary sources, normative legal instruments (*VBQPPL*), and international treaties/conventions.
- **L2 — LEGAL DOMAINS:** Domain clusters, high-level legal fields, and regulatory subdomains.
- **L3 — LEGAL RULES:** Articles, clauses, points, applicability thresholds, exceptions, prohibited acts, sanctions, and legal consequences.
- **L4 — LEGAL OPERATIONS:** Competent authorities, administrative/judicial procedures, filing requirements, enforcement, supervision, and dispute resolution.
- **L5 — LEGAL INTELLIGENCE:** Scenario analysis, legality verification, compliance auditing, validity tracking, risk governance, and knowledge updates.

`[↑ Back to Top](#top)` · `[→ Proceed to Part II: Domain Taxonomy](#part-2)`

---

<a id="part-2"></a>
## Part II: Legal Domain & Subdomain Taxonomy

The system combines a granular **8-Cluster / 57-Subsystem** classification tree (optimized for Vietnamese statutory law) with cross-border extensibility for **Global Jurisdictions**.

**Select a cluster to jump directly:**  
[Cluster A (`LAW-001`–`006`)](#cluster-a) | [Cluster B (`LAW-007`–`014`)](#cluster-b) | [Cluster C (`LAW-015`–`026`)](#cluster-c) | [Cluster D (`LAW-027`–`032`)](#cluster-d) | [Cluster E (`TECH-001`–`008`)](#cluster-e) | [Cluster F (`ENV-001`–`008`)](#cluster-f) | [Cluster G (`JUST-001`–`007`)](#cluster-g) | [Cluster H (`INT-001`–`006`)](#cluster-h)

<a id="cluster-a"></a>
### A. State & Constitutional Foundations

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `LAW-001` | Constitutional Law | Organization of state power, human rights, fundamental citizen rights |
| `LAW-002` | Legal Theory & Jurisprudence | Nature, functions, sources of law, and foundational legal principles |
| `LAW-003` | State Apparatus Organization Law | National Assembly, Government, Courts, Procuracy, local government |
| `LAW-004` | Administrative Law | State administrative management, procedures, and administrative decisions |
| `LAW-005` | Cadres, Civil Servants & Public Employees Law | Recruitment, appointment, duties, discipline, public service liability |
| `LAW-006` | Election & Direct Democracy Law | Elections, referenda, citizen participation in state governance |

<a id="cluster-b"></a>
### B. Civil Rights & Social Relations

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `LAW-007` | Civil Law | Legal capacity, civil transactions, representation, limitation periods, obligations |
| `LAW-008` | Property Law | Ownership rights, possession, and other rights over property |
| `LAW-009` | Contract Law | Formation, performance, modification, termination, and breach of contract |
| `LAW-010` | Marriage & Family Law | Marriage, spousal relations, parent-child relations, family property |
| `LAW-011` | Inheritance & Succession Law | Testamentary succession, intestate succession, estate distribution |
| `LAW-012` | Labor & Employment Law | Labor relations, employment contracts, wages, occupational safety |
| `LAW-013` | Social Security Law | Social insurance, health insurance, unemployment insurance, allowances |
| `LAW-014` | Education Law | Right to education, educational system structure, education governance |

<a id="cluster-c"></a>
### C. Economy, Finance & Property

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `LAW-015` | Enterprise & Corporate Law | Incorporation, entity forms, corporate governance, restructuring, dissolution |
| `LAW-016` | Commercial Law | Sale of goods, supply of services, trade promotion, commercial intermediaries |
| `LAW-017` | Investment Law | Domestic and foreign business investment, investment incentives and protection |
| `LAW-018` | Public Finance Law | State budget, public investment, public asset management, public debt |
| `LAW-019` | Tax Law | Corporate/personal income tax, VAT, special consumption tax, tax administration |
| `LAW-020` | Banking & Monetary Law | Currency, banking operations, credit, payment systems, foreign exchange |
| `LAW-021` | Securities & Capital Markets Law | Public offerings, listing, securities trading, disclosure obligations |
| `LAW-022` | Insurance Law | Insurance business operations, insurance contracts, statutory insurance schemes |
| `LAW-023` | Competition & Antitrust Law | Anti-competitive agreements, economic concentration, unfair competition |
| `LAW-024` | Bankruptcy & Insolvency Law | Insolvency criteria, business recovery, bankruptcy proceedings |
| `LAW-025` | Land Law | Land use rights, land-use planning, allocation, lease, recovery, compensation |
| `LAW-026` | Housing & Real Estate Business Law | Housing ownership/development, real estate projects, property transactions |

<a id="cluster-d"></a>
### D. Public Order, Security & Liability

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `LAW-027` | Criminal Law | Offenses, elements of crime, criminal penalties, judicial measures |
| `LAW-028` | Administrative Sanctions Law | Administrative violations, penalty forms, remedial measures |
| `LAW-029` | Criminal Procedure Law | Prosecution, investigation, indictment, trial, criminal jurisdiction and procedures |
| `LAW-030` | Enforcement of Judgments Law | Civil judgment enforcement, criminal sentence execution, coercive enforcement |
| `LAW-031` | National Security Law | Protection of political, economic, ideological, cultural, and social security |
| `LAW-032` | National Defense Law | All-people national defense, defense zones, military service obligations |

<a id="cluster-e"></a>
### E. Technology, Data & Intellectual Property

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `TECH-001` | Information Technology Law | IT application and development, digital infrastructure, digital services |
| `TECH-002` | Cybersecurity Law | Cybersecurity protection, cybercrime prevention, cyberspace threat mitigation |
| `TECH-003` | Data & Personal Data Protection Law | Collection, storage, processing, sharing, and cross-border transfer of data/PII |
| `TECH-004` | Electronic Transactions Law | Legal validity of data messages, electronic signatures, digital transactions |
| `TECH-005` | Intellectual Property Law | Copyright, related rights, patents, trademarks, industrial designs, trade secrets |
| `TECH-006` | AI & Emerging Technologies Law | Risk governance, liability allocation, and regulatory frameworks for AI/new tech |
| `TECH-007` | Telecommunications Law | Network infrastructure, telecom services, spectrum/resources, subscriber management |
| `TECH-008` | Publishing & Press Law | Publishing, journalism, broadcasting, television, and electronic information |

<a id="cluster-f"></a>
### F. Resources & Development

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `ENV-001` | Environmental Protection Law | Environmental protection, environmental impact assessment (EIA), pollution control |
| `ENV-002` | Water Resources Law | Management, exploitation, utilization, and protection of water resources |
| `ENV-003` | Minerals & Mining Law | Geological exploration, mining, processing, and mineral resource governance |
| `ENV-004` | Forestry Law | Forest management, protection, development, and sustainable utilization |
| `ENV-005` | Energy & Electricity Law | Power generation/grid, renewable energy, energy efficiency and conservation |
| `ENV-006` | Construction Law | Construction planning, permitting, execution, supervision, and acceptance |
| `ENV-007` | Transportation Law | Road, rail, maritime, inland waterway, aviation, and traffic safety |
| `ENV-008` | Agriculture & Fisheries Law | Crop production, livestock, forestry/fisheries, aquaculture, and food safety |

<a id="cluster-g"></a>
### G. Judiciary & Dispute Resolution

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `JUST-001` | Civil Procedure | Sequence and procedures for resolving civil cases and matters in Court |
| `JUST-002` | Administrative Procedure | Administrative complaints, litigation, and adjudication of administrative cases |
| `JUST-003` | Commercial Arbitration | Resolution of commercial disputes by arbitral tribunals |
| `JUST-004` | Mediation & Conciliation | Grassroots mediation, commercial mediation, court-annexed mediation/dialogue |
| `JUST-005` | Legal Profession & Notarization Law | Legal practice, legal services, notarization, and certification |
| `JUST-006` | Legal Aid Law | State-funded free legal assistance for eligible beneficiaries |
| `JUST-007` | Case Law & Judicial Precedents | Judicial reasoning, binding precedents (*Án lệ*), and uniform law application guides |

<a id="cluster-h"></a>
### H. International & Specialized Law

| Code | Subsystem | Core Regulatory Scope |
| :--- | :--- | :--- |
| `INT-001` | Public International Law | Subjects of international law, sovereignty, treaties, state responsibility |
| `INT-002` | Private International Law | Conflict of laws, jurisdiction, and civil relations involving foreign elements |
| `INT-003` | International Trade Law | WTO commitments, FTAs, cross-border trade, trade remedies |
| `INT-004` | International Investment Law | Bilateral/multilateral investment treaties, investor protection, ISDS |
| `INT-005` | Diplomatic & Consular Law | Diplomatic relations, diplomatic missions, privileges and immunities |
| `INT-006` | International Maritime & Aviation Law | International carriage, maritime/aviation conventions, liability limitations |

> **Classification Rule:** Several subsystems represent interdisciplinary legal domains rather than a strict 1-to-1 mapping with a single statute. A single real-world event may simultaneously trigger obligations across multiple subsystems.

`[↑ Back to Top](#top)` · `[→ Proceed to Part III: Sources & Validity](#part-3)` · `[→ Multi-Axis Jump Protocol](#mechanism-2)`

---

<a id="part-3"></a>
## Part III: Legal Source Hierarchy & Validity Verification

### 1. Source Classification & Evidentiary Weight

| Source Category | Role & Operational Usage in System |
| :--- | :--- |
| Constitution | Supreme legal foundation of the jurisdiction |
| Codes, Laws & Resolutions of the National Assembly | Primary normative legal instruments enacted under legislative authority |
| Ordinances/Resolutions of NA Standing Committee; Decrees; Decisions; Circulars | Subordinate normative legal instruments issued within statutory authority and form |
| International Treaties | Applied pursuant to domestic treaty legislation and ratification scope |
| Judicial Precedents (*Án lệ*) | Authoritative interpretive and adjudicative reference per official promulgation |
| Court Judgments & Decisions | Empirical analysis of judicial practice and case resolution |
| Administrative Guidance Letters (*Công văn*) / Individual Decisions | Must verify issuing authority and legal nature; never presumed to be normative instruments (*VBQPPL*) |
| Academic Literature, Textbooks & Commentaries | Doctrinal interpretation and research support; never replaces primary statutory text |

### 2. Official Primary Repositories (Vietnam)

- **National Database of Legal Normative Documents:** `https://vbpl.vn/` (primary source for full texts, validity status, amendment history, and linked instruments).
- **Government Portal / Official Gazette & Instruments:** `https://vanban.chinhphu.vn/`
- **National Assembly of Vietnam:** `https://quochoi.vn/`
- **Supreme People's Court:** `https://www.toaan.gov.vn/`
- **Supreme People's Procuracy:** `https://vksndtc.gov.vn/`
- **Global Legal Intelligence Compliance Discovery Portal (GLICE):** `https://sites.google.com/view/legalintelligencecompliancedis`

### 3. Foundational Vietnamese Legislative Milestones (Provision-Level Verification Required)

| Instrument / Document ID | Role / Recorded Effective Milestone |
| :--- | :--- |
| Constitution 2013 (as amended in 2025) | Constitutional foundation |
| Resolution `203/2025/QH15` | Constitutional amendments (recorded effective date: `2025-06-16`) |
| Consolidated Text `52/VBHN-VPQH` | Consolidated Constitution text (recorded issuance date: `2025-07-21`) |
| Law `64/2025/QH15` | Law on Promulgation of Legal Normative Documents (recorded effective date: `2025-04-01`) |
| Law `87/2025/QH15` | Amendments to Law on Promulgation of Legal Normative Documents (recorded effective date: `2025-07-01`) |
| Consolidated Text `54/VBHN-VPQH` | Consolidated Law on Promulgation of Legal Normative Documents (recorded authentication: `2025-08-11`) |

> **Mandatory Verification Rule:** Never rely on the unamended text of an original statute if specific articles or clauses have been amended, supplemented, or repealed by subsequent legislation (e.g., always cross-check amendments under Law `87/2025/QH15` when reading Law `64/2025/QH15`).

<a id="validity-states"></a>
### 4. Six Canonical Validity States (`Validity Engine`)

- `VALID`: Currently in full force and effect at the verification timestamp.
- `PARTIALLY_VALID`: Specific articles, clauses, points, or scopes have expired, been amended, or been repealed.
- `NOT_YET_EFFECTIVE`: Promulgated/enacted, but the effective date has not yet arrived.
- `EXPIRED`: No longer in force in its entirety due to sunset expiration, replacement, or full repeal.
- `SUSPENDED`: Effectiveness or application temporarily suspended by a competent authority's decision.
- `UNVERIFIED`: Insufficient primary official documentation to confirm status; prohibited from serving as conclusive legal authority.

### 5. Verification Workflow & Anti-Hallucination Rules

**Six-Step Verification Protocol:**
1. Identify the primary instrument (document number, issuing authority, promulgation date, verbatim full text).
2. Inspect metadata attributes (effective date, substantive scope, territorial and personal applicability).
3. Audit legislative lineage (amendments, supplements, replacements, suspensions, repeals).
4. Cross-reference consolidated texts (*VBHN*) against original instruments to pinpoint exact amending sources.
5. Check implementing regulations (Decrees, Circulars) and transitional provisions (*Điều khoản chuyển tiếp*).
6. Lock the legal evaluation timestamp (date of event, transaction execution, or adjudication).

**Strict Anti-Error Rules:**
- Never substitute the promulgation date for the effective date.
- Never treat a consolidated text (*Văn bản hợp nhất*) as an independent, newly enacted normative instrument.
- Never treat administrative guidance letters (*Công văn*) as superior to statutory provisions.
- Never mark an entire instrument as `EXPIRED` when only specific provisions were amended or repealed.
- Never rely on generic web search snippets in place of official primary repositories.
- Never apply laws retroactively unless explicitly permitted by statutory provisions.
- In case of normative conflict, evaluate issuing authority, legal hierarchy, enactment date, specialized vs. general scope, and statutory conflict-resolution rules.

`[↑ Back to Top](#top)` · `[→ Proceed to Part IV: Rule Parser & Knowledge Graph](#part-4)`

---

<a id="part-4"></a>
## Part IV: Normative Rule Parser & Legal Knowledge Graph

<a id="legal-rule-object"></a>
### 1. Canonical Rule Structure (`LEGAL RULE OBJECT`)

Every individual legal provision (article, clause, point) is decomposed into 12 structured attributes:
- **IDENTITY:** Document number, official title, article, clause, point.
- **SOURCE:** Issuing authority, official primary URL, original vs. consolidated text status.
- **VALIDITY:** Promulgation date, effective date, expiry date, normalized validity state.
- **SUBJECT:** Competent authority, organization, individual, or protected/regulated entity.
- **CONDITION:** Triggering conditions, quantitative thresholds, or applicability scope.
- **RIGHT:** Granted, recognized, or protected rights and legal powers.
- **OBLIGATION:** Mandatory duties and affirmative compliance requirements.
- **PROHIBITION:** Prohibited acts, restrictions, and negative covenants.
- **EXCEPTION:** Statutory exceptions, exemptions, waivers, and carve-outs.
- **CONSEQUENCE:** Legal consequences, administrative/civil/criminal sanctions, and liability.
- **ENFORCEMENT:** Supervisory/enforcement agency, procedures, required filings, and dispute mechanisms.
- **RELATION:** Directed links for amendments, supplements, replacements, cross-references, and implementing rules.

### 2. Legal Knowledge Graph (`Knowledge Graph`)

Rather than isolating statutes in silos, the graph maps a central legal entity (e.g., an **ENTERPRISE**) across seven operational axes:
- **Ownership:** Members/shareholders, charter capital, assets, property rights.
- **Governance:** Organizational structure, legal representatives, executive management, internal control.
- **Finance:** Accounting, taxation, banking, cash flows, financial obligations.
- **Human Resources:** Employment contracts, compensation, social/health/unemployment insurance, workplace safety.
- **Commerce:** Commercial contracts, supply of goods/services, partners, customers, commercial disputes.
- **Technology & Data:** Enterprise data, personal data protection, cybersecurity, intellectual property.
- **Compliance & Liability:** Business licensing conditions, regulatory permits, administrative/civil/criminal sanctions, risk governance.

Equivalent graph topologies apply to: Individuals, Households, Credit Institutions, State Agencies, Social Organizations, Investors, Property Owners, Data Controllers/Processors, and Cross-Border Transaction Entities.

`[↑ Back to Top](#top)` · `[→ Proceed to Part V: 12-Stage Curriculum](#part-5)`

---

<a id="part-5"></a>
## Part V: 12-Stage Curriculum Roadmap & Completion Standards

### 1. 12-Stage Progression (`Curriculum Engine`)

| Stage | Core Focus | Target Competency Objective |
| :--- | :--- | :--- |
| `00` | Legal Literacy Foundations (`LAW-000`) | Master the 7 foundational legal concepts and statutory reading methodology |
| `01` | Constitutional Law (`LAW-001`) | Understand state power architecture and fundamental human/citizen rights |
| `02` | Legal Instruments & Sources (`LAW-002` & Sources) | Read, stratify, retrieve, and verify legal validity across instrument hierarchies |
| `03` | Civil Law (`LAW-007` – `LAW-011`) | Master legal persons, transactions, obligations, contracts, property, inheritance |
| `04` | Administrative Law (`LAW-003` – `LAW-006`) | Understand state administrative governance, procedures, complaints, and litigation |
| `05` | Criminal Law (`LAW-027`, `LAW-029`) | Understand offenses, elements of crime, criminal liability, and criminal procedure |
| `06` | Procedure & Dispute Resolution (`JUST-001` – `JUST-007`) | Master litigation, arbitration, mediation, and judgment enforcement mechanisms |
| `07` | Business & Enterprise Law (`LAW-015` – `LAW-017`, `LAW-023` – `LAW-024`) | Master corporate, commercial, investment, competition, and insolvency frameworks |
| `08` | Finance & Real Property (`LAW-018` – `LAW-022`, `LAW-025` – `LAW-026`) | Master public finance, taxation, banking, land, housing, and real estate law |
| `09` | Technology & Data Law (`TECH-001` – `TECH-008`) | Master e-transactions, data governance, cybersecurity, IP, and AI regulation |
| `10` | Resources, Development & Specialized Fields (`ENV-001` – `ENV-008`, `LAW-012` – `LAW-014`, `LAW-028`, `LAW-030` – `LAW-032`) | Cover labor, social security, environment, construction, transport, defense/security |
| `11` | International Law (`INT-001` – `INT-006`) | Master cross-border legal relations, treaties, and conflict-of-law rules |

**Five Learning & Verification Methods per Stage:**
1. Master the foundational 20% of core principles governing 80% of the subsystem structure.
2. Read primary official statutory texts directly.
3. Deconstruct real-world scenarios using the canonical legal reasoning chain.
4. Cross-reference amending statutes, implementing decrees/circulars, and related rules.
5. Self-audit explanatory clarity, primary citation accuracy, and practical application.

### 2. Subsystem Completion Criteria

A subsystem is certified complete when the learner or system agent can:
- Accurately define regulatory scope and covered legal subjects.
- Clearly articulate foundational legal concepts and definitions.
- Retrieve exact legal bases down to article, clause, and point with verified source citations.
- Distinguish rights, obligations, prohibitions, applicability conditions, and exceptions.
- Identify competent authorities, legal consequences, and dispute resolution pathways.
- Verify instrument validity at the target timestamp and resolve baseline practical scenarios.

`[↑ Back to Top](#top)` · `[→ Proceed to Part VI: 40-Column Data Schema](#part-6)`

---

<a id="part-6"></a>
## Part VI: Canonical Data Schema (40-Column GLICE + VLK Tables)

<a id="schema-40"></a>
### 1. Canonical 40-Column Schema (`C01–C40` | Excel `A–AN`)

| Col | Excel | Field Name | Standardized Specification |
| :--- | :--- | :--- | :--- |
| `C01` | `A` | Record ID | Unique identifier for each legal instrument or granular provision |
| `C02` | `B` | Jurisdiction | Country, territory, supranational union, or treaty regime |
| `C03` | `C` | Legal Domain | High-level legal domain (public, private, criminal, tax, labor, data, IP, trade, etc.) |
| `C04` | `D` | Legal Subdomain | Specialized subsystem code (`LAW-001`, `TECH-003`, etc.) for filtering and obligation matrices |
| `C05` | `E` | Instrument Type | Constitution, code, law, decree, circular, treaty, convention, directive, decision |
| `C06` | `F` | Document Number | Official document number, gazette ID, treaty symbol, or formal registration code |
| `C07` | `G` | Official Title | Official full title (preserving original language with translation/annotation as needed) |
| `C08` | `H` | Issuing Authority | Legislative, executive, judicial body, international organization, or depositary |
| `C09` | `I` | Promulgation Date | Date of adoption, signature, or enactment (`YYYY-MM-DD`), noting date nature |
| `C10` | `J` | Effective Date | Date of entry into force or commencement of application (`YYYY-MM-DD`) |
| `C11` | `K` | Expiry / Termination Date | Date of expiration, repeal, or termination (`YYYY-MM-DD` or `null`) |
| `C12` | `L` | Legal Status | Normalized validity status (`VALID`, `PARTIALLY_VALID`, `NOT_YET_EFFECTIVE`, `EXPIRED`, `SUSPENDED`, `UNVERIFIED`) |
| `C13` | `M` | Amendment History | Amending, supplementing, correcting, or repealing instruments and consolidated texts |
| `C14` | `N` | Part / Chapter | Structural Part or Chapter containing the provision |
| `C15` | `O` | Section / Subsection | Structural Section or Subsection (if applicable) |
| `C16` | `P` | Article | Article / Section / Rule number |
| `C17` | `Q` | Clause | Clause or paragraph within the Article |
| `C18` | `R` | Point | Point or sub-clause within the Clause |
| `C19` | `S` | Source Page | Verified page number in official gazette or PDF; `N/A` if unavailable (never fabricated) |
| `C20` | `T` | Source Line | Verified line number if official text has stable line numbering; `N/A` otherwise |
| `C21` | `U` | Legal Subject | Regulated or protected individual, organization, authority, or entity |
| `C22` | `V` | Regulated Conduct | Act, activity, transaction, or decision governed by the provision |
| `C23` | `W` | Compliance Obligation | Concise, actionable summary of the primary compliance duty |
| `C24` | `X` | Official Source URL | Direct URL to the primary official repository of the issuing/depositary authority |
| `C25` | `Y` | Legislative Purpose | Legislative or treaty objective (distinguishing preamble/purpose from operative rules) |
| `C26` | `Z` | Legal Principle | Governing legal principles guiding interpretation and application |
| `C27` | `AA` | Applicability Scope | Triggering conditions, thresholds, jurisdictional hooks, and exclusions |
| `C28` | `AB` | *(Extended)* Rights & Permissions | Granted rights, protected interests, or legal permissions |
| `C29` | `AC` | *(Extended)* Prohibitions & Restrictions | Prohibited conduct, statutory restrictions, and negative obligations |
| `C30` | `AD` | *(Extended)* Exceptions & Exemptions | Statutory exceptions, exemptions, waivers, and special regimes |
| `C31` | `AE` | *(Extended)* Sanctions & Remedies | Administrative, civil, or criminal penalties and remedial measures |
| `C32` | `AF` | *(Extended)* Enforcement Authority | Competent state agency or institution empowered to inspect, enforce, and penalize |
| `C33` | `AG` | *(Extended)* Procedure & Filing | Administrative procedures, required filings, deadlines, and reporting duties |
| `C34` | `AH` | *(Extended)* Dispute Resolution | Complaints, administrative litigation, civil/commercial courts, arbitration, mediation |
| `C35` | `AI` | *(Extended)* Related Instruments | Implementing decrees/circulars, cross-referenced statutes, transitional rules |
| `C36` | `AJ` | *(Extended)* Precedents & Case Notes | Related binding precedents (*Án lệ*), judicial guidance, and practical case notes |
| `C37` | `AK` | *(Extended)* Risk Level | Compliance risk tier (`LOW`, `MEDIUM`, `HIGH`, `CRITICAL`) by sanction severity and impact |
| `C38` | `AL` | *(Extended)* Verification Status | Source audit status (`VERIFIED`, `PARTIAL`, `PENDING`, `DISPUTED`) |
| `C39` | `AM` | *(Extended)* Verified At | Date of last primary-source verification (`YYYY-MM-DD`) |
| `C40` | `AN` | *(Extended)* Notes & Audit Trail | Analytical notes, supplementary verification references, and update audit log |

### 2. Core Relational Data Tables (`VLK Data Tables`)

- `legal_documents`: Master catalog of legal instruments and validity metadata.
- `legal_articles`: Granular articles, clauses, points, and verbatim normative text.
- `legal_domains`: Taxonomy of domain clusters, fields, and subsystems.
- `legal_subjects`: Registry of legal subjects and regulated entities.
- `legal_rights`: Structured rights and legal permissions.
- `legal_obligations`: Actionable compliance duties and obligations.
- `legal_sanctions`: Penalties, sanctions, and remedial consequences.
- `legal_relations`: Directed edges for amendments, supplements, replacements, citations, and implementing rules.
- `legal_cases`: Real-world scenarios, disputes, and court/arbitral decisions.
- `legal_precedents`: Judicial precedents and interpretive holdings.
- `legal_sources`: Official primary source registry and reliability ratings.
- `legal_versions`: Point-in-time version history and textual diffs.
- `verification_logs`: Audit trail of validity and source verification checks.

### 3. Canonical Seed Record (`JSON Seed Record`)

```json
{
  "schema_version": "VLK-001 + GLICE-0.1 (LOCKED)",
  "snapshot_date": "2026-11-25",
  "record_id": "VN-LAW-64-2025-DOC",
  "jurisdiction": "VN",
  "classification": {
    "domain": "LEGAL_SYSTEM",
    "subdomain": "LAW-002_LEGAL_NORMATIVE_DOCUMENTS"
  },
  "document": {
    "instrument_type": "LAW",
    "number": "64/2025/QH15",
    "title": "Luật Ban hành văn bản quy phạm pháp luật",
    "issuing_authority": "Quốc hội",
    "promulgation_date": "2025-02-19",
    "effective_date": "2025-04-01",
    "expiry_date": null,
    "status": "PARTIALLY_VALID",
    "amended_by": [
      "87/2025/QH15"
    ],
    "consolidated_reference": "54/VBHN-VPQH",
    "official_source": "[https://vbpl.vn/](https://vbpl.vn/)"
  },
  "verification": {
    "status": "VERIFIED",
    "verified_at": "2026-11-17",
    "method": "Official source cross-check",
    "notes": "Initial seed record; cross-check provision-level amendments introduced by Law 87/2025/QH15 prior to operational application."
  }
}
```
