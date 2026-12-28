<!--meta
category: Observability & Governance
short: How a high-risk AI system is certified before it goes on the EU market, and the fact that for most of them, the provider certifies itself
aliases: [conformity assessment, notified body, CE marking, internal control, declaration of conformity, Annex VI, Annex VII, who certifies AI, third-party assessment]
tags: [Regulatory, Data Governance, Evaluation]
established: established
-->
[Applied AI Concepts](../README.md) › [Observability & Governance](../glossary/categories.md#observability--governance) › Conformity Assessment (AI Systems)

# Conformity Assessment (AI Systems)

> **Term status — Established.** A defined procedure in EU product law and in the AI Act, with a named institutional apparatus behind it.

## One-line essence
The procedure by which a high-risk AI system is shown to meet its legal requirements before being placed on the EU market, carried out either by the provider itself or, in defined cases, with a notified body.

---

## Technical definition

Conformity assessment is EU product-law machinery applied to AI: before a high-risk system is placed on the market, the provider must demonstrate it satisfies the Act's requirements, then draw up a declaration of conformity and affix **CE marking**. A **notified body** is a conformity assessment organization designated by a member state to perform that assessment independently.

**The fact that matters most, and that most summaries omit: for the majority of high-risk systems, no external body is involved.** Article 43 sets a different route for each kind of high-risk system.

| Kind of system | Who assesses it |
|---|---|
| **Annex III, points 2 to 8** (such as critical infrastructure, education, employment, credit and law enforcement) | The provider, through **internal control** (Annex VI). The Act provides for no notified body here. |
| **Annex III, point 1** (biometrics) | The provider may choose internal control or a **notified body** (Annex VII) if it has applied harmonised standards or common specifications. The notified body is mandatory where those do not exist, were not applied, or were applied only in part. If a standard was published with a restriction, it is mandatory for the restricted part. |
| **AI covered by the product laws in Annex I, Section A** (such as medical devices and toys) | Whatever procedure that product law already requires, with the AI Act's requirements added to it. |

**So "high-risk" does not mean "externally audited."** A provider of a hiring or credit-scoring system assesses it alone, declares conformity, and CE-marks it. **The CE mark on an AI system is, in the common case, the provider's own declaration**, which is exactly how the mark works across EU product law, and exactly what non-specialist readers assume it is not.

**Harmonised standards matter in two ways.** Following one creates a legal presumption that the system meets the requirements the standard covers. For biometrics, they also decide whether self-assessment is available at all. The first reference was published in October 2026: EN 18286:2026, on quality management systems. It does not cover the technical requirements for the AI system itself, such as data quality or accuracy.

**The Act gives its own reason for this design.** Recital 125 limits third-party assessment "at least in an initial phase", citing the current experience of professional certifiers and the different nature of the risks. Article 43(6) lets the Commission extend the notified-body route to points 2 to 8 later, taking into account how well internal control works and whether notified bodies have enough capacity.

**The dates have moved.** Regulation (EU) 2026/1744 postponed the high-risk requirements to 2 December 2027 for Annex III systems and 2 August 2028 for Annex I products. It also states that containing high-risk AI does not by itself force a product maker to choose a third-party assessment, and it moved machinery out of this group and under its own regulation.

**Two boundaries worth holding.** Conformity assessment is about the **provider** placing a system on the market; it is not the deployer-side obligation ([FRIA](fundamental-rights-impact-assessment.md), [algorithmic impact assessment](algorithmic-impact-assessment.md)). And it certifies conformity **at a point in time**, so a substantially modified system must be assessed again, and modification can also make the modifier the provider ([supply chain risk](supply-chain-risk-ai.md)).

---

## Plain-language version

Before certain AI systems can be sold in the EU, someone has to certify they meet the legal requirements. That process is conformity assessment, and it ends with a **CE mark**, the same mark you see on a kettle or a toy.

Here is the part that surprises almost everyone, and it is worth being precise about.

**A CE mark usually does not mean an independent body checked the product.** For most kinds of high-risk AI, such as systems for hiring, credit or education, the provider checks its own system. The law calls this "internal control" and gives no outside body a role in it.

There are two exceptions. **Biometric systems**, such as remote face recognition, may need a **notified body**, an organization a member state has designated to do independent assessment. The provider can avoid it only by fully applying the official technical standards, once those exist. **AI inside regulated products**, such as medical devices, follows the rules for that product, which often do involve an outside body.

So a company can build a high-risk hiring system, check its own work, sign a declaration, apply the CE mark, and sell it. **That is the law working as designed, not a loophole**. It is how CE marking has always worked across European product law. But "high-risk" and "independently certified" are not the same thing, and people routinely assume they are.

The law presents this as a starting point. The Commission can later require outside assessment for more kinds of systems, after looking at how well self-assessment works and whether there are enough assessors.

Two limits to remember. This is about the **provider** putting a system on the market, separate from the duties that fall on the organization *using* it. And it certifies the system as it was at that moment: change it substantially and it has to be assessed again.

---

## AI literacy notes

1. **CE marking on AI is usually a self-declaration**, not an independent certification.
2. **For most Annex III systems there is no choice of route.** Points 2 to 8 use internal control, with no notified body.
3. **Biometric systems are the exception.** They need a notified body unless harmonised standards or common specifications exist and were fully applied.
4. **AI inside a regulated product follows that product's own procedure**, which may involve a notified body.
5. **The Commission can widen the third-party route later.**
6. **This is a provider obligation**, distinct from deployer-side assessments.
7. **Conformity is certified at a point in time**; substantial modification reopens it.
8. **Modifying a system can make you its provider**, and therefore responsible for its assessment ([supply chain risk](supply-chain-risk-ai.md)).

---

## Governance notes

**Core question:** For each high-risk system we provide or procure, which assessment route was used? And does anyone here know the answer?

**Watch for:**
- CE marking read as evidence of independent assessment, in procurement or in assurance to customers
- A supplier's conformity claim accepted without asking which route was taken
- Self-assessment of a biometric system on standards that were applied only partially, which the Act does not allow
- Substantial modification of a CE-marked system with no reassessment considered ([model version and update](model-version-update.md))
- A deployer assuming the provider's conformity assessment discharges deployer obligations ([FRIA](fundamental-rights-impact-assessment.md))
- Technical documentation assembled for assessment and then not maintained as the system changes
- Fine-tuning or rebranding a third-party system with no thought to provider status ([fine-tuning](fine-tuning.md))
- Conformity treated as the end of a process rather than a state to be maintained

**Practice:**
- **Ask suppliers which point of Annex III or which product law applies, which route was used, and which standards were applied**, and record the answer. This one question separates a real assurance claim from an assumed one
- Keep technical documentation current rather than assembling it once for assessment ([audit trail](audit-trail-ai.md))
- **Assess your own provider status before modifying a CE-marked system**, since modification can transfer the obligation to you
- Track which harmonised standards have been published for your system type. They give a presumption of conformity, and for biometrics they decide which route is open to you
- Separate provider-side conformity from deployer-side assessment in your compliance mapping ([compliance](compliance-ai-systems.md))
- Treat reassessment as triggered by substantial modification, and define in advance what your organization counts as substantial
- **Do not present a CE mark to customers as third-party certification** unless a notified body was in fact involved

**Key accountability owner:** the provider placing the system on the market and, where an organization rebrands or substantially modifies someone else's system, that organization, which may not realize the obligation has moved to it.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High on the mechanism, which comes from the text of the law, and lower on how it will operate in practice.** Article 43's routes and conditions were checked against the published regulation and its 2026 amendment. Legal text is enough support for those claims, so no academic source is added. **Version 1.0 of this entry was wrong on one point:** it said that providers of all Annex III systems could choose between the two routes. That choice exists only for biometric systems. **What is genuinely uncertain is everything downstream of that**: when the remaining harmonised standards will be published, how much notified-body capacity will be available, and how "substantial modification" will be interpreted. The statement about published standards was checked in December 2026 and will go out of date. **Verify current guidance before relying on any route determination for a specific system.**

---

## Related concepts

- [Compliance (AI Systems)](compliance-ai-systems.md) — the wider regime this discharges one obligation within
- [Fundamental Rights Impact Assessment (FRIA)](fundamental-rights-impact-assessment.md) — the deployer-side counterpart, frequently confused with this
- [Algorithmic Impact Assessment](algorithmic-impact-assessment.md) — the generic pre-deployment instrument
- [Supply Chain Risk (AI)](supply-chain-risk-ai.md) — how modifying a system transfers provider obligations
- [Model Card / System Card](model-card-system-card.md) — the technical documentation assessment rests on
- [Audit Trail (AI)](audit-trail-ai.md) — keeping that documentation producible
- [Model Version & Update](model-version-update.md) — the change that can reopen conformity
- [AI Management System (ISO 42001)](ai-management-system-iso-42001.md) — the quality-management system Annex VII assesses
- [Evaluation (AI Systems)](evaluation.md) — the evidence a conformity claim rests on
- [Accountability (AI Systems)](accountability-ai-systems.md) — who signs the declaration
- [Adversarial Examples](adversarial-examples.md) — a threat the EU AI Act names for high-risk systems

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-312 | European Parliament / Council of the EU — *EU AI Act, Article 43: Conformity assessment* (Reg. (EU) 2024/1689, 2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The routes in this entry's table: paragraph 1 for biometrics, paragraph 2 for points 2 to 8 of Annex III (internal control only), paragraph 3 for regulated products, paragraph 4 on substantial modification and paragraph 6 on extending the third-party route. |
| SRC-129 | European Parliament / Council of the EU — *EU Artificial Intelligence Act (Regulation (EU) 2024/1689)* · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The surrounding regime (risk tiers, provider obligations, CE marking and the declaration of conformity) that gives the assessment its consequences, and Recital 125 on why third-party assessment is limited. |
| SRC-497 | European Parliament / Council of the EU — *Regulation (EU) 2026/1744 (Digital Omnibus on AI)*, amending the AI Act (2026) · [link](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) | The new dates for high-risk requirements, and the rewritten Art. 43(3) on AI inside regulated products. |
| SRC-671 | European Commission — *Implementing Decision (EU) 2026/2274 on the harmonised standards for high-risk AI systems* (2026) · [link](https://eur-lex.europa.eu/eli/dec_impl/2026/2274/oj) | The first harmonised standard published for the AI Act, EN 18286:2026 on quality management systems. |
| SRC-169 | ISO/IEC JTC 1/SC 42 — *ISO/IEC 42001:2023 — Information technology — Artificial intelligence — Management system* (2023) · [link](https://www.iso.org/standard/81230.html) | The management-system standard relevant to the Annex VII route, which assesses the quality management system alongside the technical documentation. ⚠️ Paywalled standard. |
| SRC-001 | NIST — *AI Risk Management Framework* · [link](https://www.nist.gov/itl/ai-risk-management-framework) | The non-EU comparison point: a voluntary framework with no conformity mechanism at all, which is what makes the EU's mandatory, marked, declared route distinctive rather than typical. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Keep technical documentation current rather than assembling it once. For biometric systems, the harmonised standards you applied decide which route is open to you. |
| **Organizational** | Ask every supplier which route was used. A CE mark is usually the provider's own declaration, and presenting it as third-party certification is a claim you cannot support. |
| **Client-facing** | Explains precisely what a CE mark on an AI system does and does not mean, without implying anyone acted improperly. |
| **LLM-native** | Substantially modifying or rebranding a CE-marked system can make you its provider, and therefore responsible for its conformity. |

---

*Last updated: v1.1 · December 2026*
