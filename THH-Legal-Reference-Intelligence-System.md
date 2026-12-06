# SYSTEM SPECIFICATION & OPERATING PROCEDURES
## THH LEGAL REFERENCE INTELLIGENCE SYSTEM (v1.0)

**Author:** Trần Thế Hảo  
**Document classification:** Legal Architecture & Business Process Specification  
**Scope:** Legal research, statutory lookup, and citation verification  
**Default jurisdiction:** Vietnamese law, with international references where relevant  

---

## 1. SYSTEM OVERVIEW & OBJECTIVES

### 1.1. Core objective
Upgrade legal information processing from **basic search** to **verifiable legal research and citation intelligence**.

### 1.2. Six core functions
The system is designed to address six core operational requirements:
1. **Locate:** Identify the exact legal location of a rule within the instrument structure.
2. **Retrieve:** Obtain the correct original instrument and the version in force at the relevant time.
3. **Parse:** Accurately decompose the hierarchy: `Article` → `Clause` → `Point`.
4. **Interpret:** Identify the regulated matter, applicable subjects, conditions, legal consequences, and exceptions.
5. **Cross-reference:** Link referenced provisions and instruments that amend, supplement, replace, or implement the rule.
6. **Cite & Verify:** Produce accurate citations with official provenance and auditability.

### 1.3. Foundational principle
> **Separate Legal Identity from Display Location:**  
> Do not confuse a provision's legal coordinates with its physical presentation in a file.  
> *Example:* **“Point a, Clause 2, Article 5”** is the stable legal identifier; **“page 12, line 8”** is only a display location in a particular printout or PDF.

---

## 2. LEGAL BASIS & REFERENCE STANDARD

The system follows the applicable requirements for the form and technical presentation of Vietnamese legal normative documents and legal databases:

* **Decree 78/2025/ND-CP (Article 63):** Establishes the standard structural hierarchy for legal normative documents (Part, Chapter, Section, Subsection, Article, Clause, Point), with each Point expressing a distinct idea.
* **Decree 78/2025/ND-CP (Article 68) and Decree 187/2025/ND-CP:** Address standardized legal citation techniques; read the consolidated text to incorporate amendments and supplements.
* **Law 64/2025/QH15 (Article 66):** Addresses the National Database of Legal Normative Documents and the use of digital technology in legal activities.

> **Risk-control note:** Do not mechanically apply outdated technical guidance under **Law 80/2015/QH13** without checking the amendments and replacement instruments identified above.

---

## 3. LEGAL REFERENCE HIERARCHY

### 3.1. Retrieval hierarchy
```text
[1] LEGAL INSTRUMENT (number · issuing authority · promulgation date)
 └── [2] MAJOR STRUCTURE (Part / Chapter / Section / Subsection)
      └── [3] ARTICLE
           └── [4] CLAUSE
                └── [5] POINT
                     └── [6] NORMATIVE CONTENT (rule · subject · condition · consequence · exception)
```

### 3.2. Citation normalization rules
* **Citation order:** Write from the smallest unit to the largest:  
  `Point` → `Clause` → `Article` → `Instrument title and number`
* **Standard example:** *Point a, Clause 2, Article 5 of Law No. XX/2025/QH15.*
* **Integrity principle:** Do not infer, add, or omit a `Clause` or `Point` when that unit does not exist in the original provision.

---

## 4. DATA SOURCES & LEGAL RESEARCH STACK

| Classification | System / Source | Role & Purpose |
| :--- | :--- | :--- |
| **Primary source** | **National Database of Legal Normative Documents** (Ministry of Justice) | Retrieve full texts, consolidated instruments, and legal validity metadata. |
| **Primary source** | **National Legal Portal / Government Portal** | Find policies, decrees, and implementation information. |
| **Primary legislative source** | **National Assembly Portal** | Retrieve legislative dossiers, laws, and National Assembly resolutions. |
| **Publication evidence** | **Electronic Official Gazette** | Verify official publication of an instrument. |
| **Comparative / international** | **WorldLII / WTO Legal Texts** | Consult international legal sources and trade commitments. |

---

## 5. ADVANCED SEARCH TECHNIQUES (KEYWORD ENGINEERING)

### 5.1. Operational keyword matrix

| Research objective | Vietnamese keywords | English reference keywords |
| :--- | :--- | :--- |
| **Locate a provision** | Điều, Khoản, Điểm, Chương, Mục | Article, Clause, Point, Chapter, Section |
| **Retrieve exact text** | Nguyên văn, Toàn văn, Trích yếu | Exact phrase, Full text, Verbatim |
| **Check validity** | Ngày có hiệu lực, Còn hiệu lực, Hết hiệu lực | Effective date, In force, Validity |
| **Trace amendments** | Được sửa đổi, bổ sung bởi, Bãi bỏ, Thay thế | Amended by, Supplemented by, Repealed |
| **Find consolidated texts** | Văn bản hợp nhất | Consolidated text |
| **Cross-reference** | Dẫn chiếu, Quy định chi tiết, Hướng dẫn thi hành | Cross-reference, Related provisions |
| **Identify exceptions** | Trừ trường hợp, Ngoại trừ, Không áp dụng đối với | Exception, Unless, Except where |
| **Identify obligations** | Phải, Có trách nhiệm, Có nghĩa vụ, Nghiêm cấm | Obligation, Shall, Must, Prohibited |
| **Identify sanctions** | Xử phạt, Chế tài, Biện pháp khắc phục hậu quả | Sanction, Penalty, Legal consequences |
| **Verify provenance** | Nguồn chính thức, Công báo, Bản gốc | Official source, Authenticity, Provenance |

### 5.2. Advanced search operators
Use search operators to narrow results on official government portals:
* `site:vbpl.moj.gov.vn "Điều 5" "khoản 2"` *(find a provision in the Ministry of Justice legal database)*
* `site:phapluat.gov.vn "tên văn bản" "Điều 10"` *(search the National Legal Portal)*
* `"được sửa đổi, bổ sung bởi" "64/2025/QH15"` *(trace amendment history for an act)*
* `"văn bản hợp nhất" "tên luật"` *(find the latest consolidated text)*
* `"còn hiệu lực" "số hiệu văn bản"` *(check an instrument's status)*

### 5.3. Productivity shortcuts
* **Browser and document reader:** `Ctrl + F` (find a keyword), `Ctrl + G` (jump to a page/location), `Ctrl + L` (focus the address bar to copy a source URL), `Ctrl + D` (bookmark evidence), `Ctrl + Shift + T` (restore the last closed tab).
* **PDF documents:** Combine full-text search, the bookmarks/contents tree, and internal hyperlinks.

---

## 6. STANDARD LEGAL CITATION WORKFLOW

The following seven steps are required for every legal research task:

1. **Input recognition:** Identify the law, document number, legal domain, topic, and relevant date.
2. **Document identification:** Confirm the original instrument, issuing authority, number, and promulgation date.
3. **Provision localization:** Retrieve the actual hierarchy: `Part` → `Chapter` → `Section` → `Article` → `Clause` → `Point`.
4. **Version verification:** Review all amendments, supplements, replacements, repeals, and suspensions through the reference date.
5. **Cross-reference analysis:** Check internal references and implementing decrees/circulars.
6. **Citation reconstruction:** Produce an accurate citation and quote the essential normative text verbatim.
7. **Evidence verification:** Recheck against an official source and record the URL and, where available, the PDF page or paragraph identifier.

---

## 7. REUSABLE SYSTEM PROMPT

Use the following prompt structure to operate an AI legal research assistant:

```text
THH-LEGAL-REFERENCE-ENGINE v1.0
ROLE: Legal Researcher · Legislative Reference Analyst · Legal Citation Specialist · Source Verification Analyst.

OBJECTIVE:
Locate, retrieve, interpret, cross-reference and verify exact legal provisions.

EXECUTION PIPELINE:
1. IDENTIFY: Identify jurisdiction, legal domain, document type and research question.
2. RETRIEVE: Search official legal databases first. Retrieve the original document and authoritative consolidated version where available.
3. LOCALIZE: Identify exact Part, Chapter, Section, Subsection, Article, Clause and Point. Preserve the original numbering and wording.
4. VERIFY: Check issuing authority, document number, promulgation date, effective date and validity. Identify amendments, supplements, replacements, repeals and suspensions. Determine which version applies to the relevant date.
5. CROSS-REFERENCE: Retrieve referenced provisions and implementing documents. Distinguish direct provisions from related provisions.
6. INTERPRET: Extract regulated subjects, rights, obligations, conditions, exceptions and consequences. Separate statutory text from legal analysis.
7. CITE: Provide complete legal citations. Include official source URL and precise provision identifiers. Add PDF page or paragraph location where verifiable.
8. VALIDATE: Recheck every citation against the source. Identify missing evidence and unresolved conflicts. Never fabricate legal provisions, document status or source references.

OUTPUT STRUCTURE:
- Jurisdiction: [Country / legal system]
- Document: [Full title and number]
- Provision: [Article / Clause / Point]
- Original text: [Exact relevant wording]
- Effective date: [Verified date]
- Legal status: [Current / amended / repealed / unknown]
- Amendment history: [Related instruments]
- Interpretation: [Legal meaning]
- Cross-reference: [Related provisions]
- Official source: [URL]
- Evidence location: [Page / section / paragraph]
- Confidence: [Verified / partially verified / unresolved]

QUALITY CONTROL:
- No invented citations.
- No unverified claims of legal validity.
- No confusion between original and amended texts.
- No omission of relevant exceptions.
- No substitution of unofficial commentary for primary legal sources.
- Explicitly mark unavailable evidence.

DEFAULT JURISDICTION: Vietnam.
REFERENCE DATE: Date specified by the user; otherwise current date.
LANGUAGE: English, with Vietnamese legal terms where useful.
```

---

## 8. QUALITY ASSURANCE CHECKLIST

Every output must pass these seven checks before publication:

| Check | Pass criterion |
| :--- | :--- |
| **1. Correct instrument** | Accurately state the official title, number, promulgation date, and issuing authority. |
| **2. Correct location** | The Article/Clause/Point hierarchy matches the original instrument exactly. |
| **3. Correct version** | The latest applicable amendments, supplements, or consolidated text have been checked. |
| **4. Correct reference date** | Validity is determined for the date on which the rule must apply. |
| **5. Correct content** | Clearly distinguish **verbatim statutory text** from **interpretive analysis**. |
| **6. Correct source** | Cite the national database, Official Gazette, or another authoritative portal. |
| **7. Traceability** | Provide enough coordinates for an independent reviewer to locate the source immediately. |

### Confidence thresholds
* **VERIFIED:** All 7 criteria are met using evidence from official sources.
* **PARTIALLY VERIFIED:** The provision is identified, but information about implementing instruments or current validity is incomplete.
* **UNRESOLVED:** An official source is unavailable or a normative conflict remains unexplained.

---

## 9. OPERATIONAL VALUE

**THH Legal Reference Intelligence** shifts the workflow from *keyword search* to *verifiable legal knowledge management*. It is designed to answer six core questions for each legal issue:
1. Where exactly is the rule located in the legal hierarchy?
2. What is the verbatim text of the provision?
3. Which instrument directly governs the issue, and which instruments implement it?
4. When was the rule legally effective?
5. Has the provision been amended, repealed, or cross-referenced?
6. What evidence and links allow the result to be independently audited?
