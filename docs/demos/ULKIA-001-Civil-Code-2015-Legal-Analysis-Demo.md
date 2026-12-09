# ULKIA-001 — Legal Analysis Demo: Vietnam Civil Code 2015

**Author:** Trần Thế Hảo

## Demo objective

This demo illustrates how ULKIA structures a code into data that helps users:

- Quickly understand an instrument's scope and architecture.
- Read a provision in terms of its rule, conditions of application, and consequences.
- Trace relationships between provisions.
- Move from a real-world scenario to a list of rules that need to be checked.

The example is **Vietnam's Civil Code No. 91/2015/QH13**. This is a sample reading method; it does not claim to analyze all 689 Articles and does not replace legal advice.

## Instrument information

| Attribute | Value |
|---|---|
| Instrument title | Civil Code 2015 |
| Number | 91/2015/QH13 |
| Issuing authority | National Assembly |
| Promulgation date | 24 November 2015 |
| Effective date | 1 January 2017 |
| Structure | 6 Parts, 27 Chapters, 689 Articles |
| Demo status | Initial review of the architecture and foundational provisions |

Before legal use, verify instrument information and analysis against the official text in the National Database of Legal Normative Documents and the Government Official Gazette.

## Screen 1 — Structural map

| Part | Articles | Content |
|---|---:|---|
| I | 1–157 | General provisions |
| II | 158–273 | Ownership and other rights over property |
| III | 274–608 | Obligations and contracts |
| IV | 609–662 | Inheritance |
| V | 663–687 | Civil relations involving foreign elements |
| VI | 688–689 | Implementing provisions |

**Key observation:** Part III contains the largest range of Articles. The demo flags it for deeper review when analyzing transactions involving individuals, businesses, and technology-service providers.

## Screen 2 — Quick review of Articles 1–7

| Article | Topic | Role in the demo |
|---:|---|---|
| 1 | Scope of regulation | Identify relations within the Code's scope |
| 2 | Protection of civil rights | Shows the recognition and protection of rights |
| 3 | Fundamental principles | Provides foundational principles for civil relations |
| 4 | Application of the Civil Code | Consider the relationship between general and specialized laws |
| 5 | Application of customary practices | Provides a supplementary approach where agreement and legislation are absent |
| 6 | Application by analogy | Addresses cases without a directly applicable provision |
| 7 | State policy | Shows policy direction and encouragement of lawful mediation |

### Example analysis: Article 4

**Legal Rule Record**

| Field | Demo content |
|---|---|
| Rule ID | `BLDS-2015-A04` |
| Rule type | Rule on application of law |
| Subject | Legal decision-maker applying the law |
| Scope | Civil relations |
| Main rule | The Civil Code serves as the general law |
| Special rule | Other laws may govern specific fields |
| Constraint | Specialized laws must be considered together with the fundamental principles in Article 3 |
| Fallback | Consider applying the Civil Code in the circumstances covered by Clause 3 |
| International layer | Consider international treaties under Clause 4 |
| Dependencies | Article 3, specialized legislation, international treaties |

This is a structural summary of the analysis. For actual use, verify the verbatim text of each Clause and its conditions in the official instrument.

## Screen 3 — Provision relationship graph

```text
Article 1: Scope of regulation
          |
          v
Article 2: Civil rights  <-->  Article 3: Fundamental principles
                                  |
                                  v
                         Article 4: Selecting applicable rules
                           /                   \
                          v                     v
             Article 5: Customary practice   Specialized law /
                          |                  international treaty
                          v
             Article 6: Application by analogy

Article 7: State policy and mediation
```

The graph represents relationships used for analysis; it does not represent a hierarchy of legal force among Articles.

## Screen 4 — SaaS scenario walkthrough

**Hypothetical scenario:** A company provides SaaS software to a customer. The service is interrupted, and the customer seeks compensation.

| Question to analyze | Rules to check |
|---|---|
| What kind of civil relationship is involved, and who are the parties? | Article 1 |
| Which civil rights and interests are relevant? | Article 2 |
| Which principles govern formation and performance? | Article 3 |
| Is specialized legislation or an international treaty relevant? | Article 4 and related instruments |
| How is the contract formed and performed? | Article 274 onward |
| Was an obligation breached, or is there a basis for exemption from liability? | Article 351 and related provisions |
| How should loss, causation, and compensation be assessed? | Articles 360–361 and related provisions |
| Could the relationship qualify as a service contract? | Article 513 onward |

**Demo result:** ULKIA produces issues and provisions to investigate; it does not conclude that the company is necessarily liable. Assessment depends on the contract, cause of the interruption, fault, loss, causation, and any exemption from liability.

Depending on the facts, additional areas may include digital technology, electronic transactions, personal data protection, cybersecurity, consumer protection, and intellectual property. Their specific application must be verified against current instruments.

## Demo user flow

1. **Select an instrument:** Open the Civil Code 2015 record and review its basic attributes.
2. **Explore its structure:** Review the six Parts, Article ranges, and subject areas.
3. **Read provisions:** Open Articles 1–7 and review their topics and decomposed legal mechanisms.
4. **Follow links:** Move from one Article to related Articles and sources.
5. **Try a scenario:** Enter a SaaS interruption and receive questions and provisions for further research.
6. **Review result limitations:** Distinguish provisions to investigate from a final legal conclusion.

## Scope and status

| Item | Result |
|---|---|
| Scope and structure identified | Demonstrated |
| Initial review of foundational Articles 1–7 | Demonstrated |
| Decomposition of one Article into a Legal Rule Record | Demonstrated for Article 4 |
| Provision relationships represented as a graph | Demonstrated |
| Initial application to an IT scenario | Demonstrated as a research guide |
| Analysis of all 689 Articles | Not performed |
| Verification of all related legislation | Not performed |

**Key message:** ULKIA is intended to do more than store Articles as disconnected text. It aims to clarify regulatory scope, subjects, conditions, application mechanisms, relationships between rules, and the questions that need to be checked in real-world situations.
