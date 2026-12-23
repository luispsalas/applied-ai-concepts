<!--meta
category: Observability & Governance
short: Signed labels and invisible marks on generated content. A positive detection means something, and a negative one does not
aliases: [C2PA, Content Credentials, watermarking, was this made by AI, AI detection, provenance metadata]
tags: [Regulatory, Security, Ethics]
established: established
-->
[Applied AI Concepts](../README.md) › [Observability & Governance](../glossary/categories.md#observability--governance) › Content Provenance & Watermarking (C2PA)

# Content Provenance & Watermarking (C2PA)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Technical standards for labeling and tracing AI-generated content, such as cryptographic metadata (C2PA/Content Credentials) and invisible watermarks that let people verify what's real and what a model made.

---

## Technical definition

Two different mechanisms, routinely conflated, that answer two different questions.

| | |
|---|---|
| **Provenance metadata (C2PA)** | A signed record *attached to* a file: who made it, with what, and what was done to it since. Cryptographically verifiable, human- and machine-readable, and **removable**. |
| **Watermarking** | A statistical signal embedded *in the content itself*, as pixel or token patterns imperceptible to a person. Survives copying and re-encoding better, cannot be read without the detector, and degrades under editing. |

**How C2PA works.** A *Manifest* contains **assertions** (statements about creation, edits, metadata), a **claim** that references them and binds them to the content, and a **claim signature**. *Hard bindings* are cryptographic hashes and fail validation on any byte-level change. *Soft bindings* (fingerprints and invisible watermarks) exist precisely because, in the specification's own words, *"an asset can become separated from its C2PA Manifest due to removal or corruption of asset metadata,"* and to recognize derived assets and renditions. **The two mechanisms are complements, not alternatives**, and the standard already treats them that way.

**The limit that governs how the whole thing should be used, stated by the specification itself:** C2PA *"SHOULD NOT provide value judgments about whether a given set of provenance data is 'good' or 'bad,' merely whether the assertions... can be validated as associated with the underlying asset."* **Validation establishes integrity and attribution. It never establishes that the content is true.** A perfectly signed manifest can accompany a staged photograph, a misleading edit, or an accurate caption on a false premise.

**It is now a legal obligation, not an industry initiative.** The AI Act's transparency duties apply from 2 August 2026, and systems already on the market before that date have until 2 December 2026 to meet the marking duty (Art. 111(4), added in 2026, SRC-497). EU AI Act Art. 50(2) requires providers of systems generating synthetic audio, image, video or text to mark outputs *"in a machine-readable format and detectable as artificially generated or manipulated,"* with solutions that are effective, interoperable, robust and reliable. Art. 50(4) adds a deployer duty to disclose deepfakes (narrowed for artistic, creative and satirical work) and a duty for AI-generated text published on matters of public interest **unless it underwent human editorial review**.

**Detection is not disclosure, and only one of them satisfies Art. 50.** A machine-readable mark answers *did this artifact pass through a generative system?*, which is narrow, objective, machine-checked and per-artifact. A human disclosure statement answers *how was this made, by whom, at which stage, to what degree?* They are complementary and address different audiences, but a voluntary human disclosure **does not discharge the marking obligation**, and conflating the two is a live error in practitioner writing.

**The honest position on effectiveness:** absence of a mark proves nothing. Metadata is strippable (a screenshot removes it), watermarks weaken under paraphrase, translation, cropping and re-encoding, and detection is provider-specific. **A positive detection is meaningful; a negative one is not.**

**Judging one item and measuring a whole population are different uses.** Most criticism of watermarking assumes the first, asking whether a single piece of content is synthetic, where a statistical signal is easy to misread and a negative result says nothing. Susser, Thickstun and Vidan (AIES 2026) argue that the stronger use is the second. Applied across everything a provider generates, even a weak watermark can show how much synthetic content is reaching a platform, a journal or a classroom, much as wastewater testing tracks an infection across a city without testing each person. Statistical evidence suits that question, and it points to system-level responses such as platform policy rather than to accusations against individuals. Text carries a weaker signal than images or audio because word choice leaves less room to embed one, which makes the population-level use matter most for text.

**A population estimate has already been run on real text, without any watermark.** Liang et al. (ICML 2024) estimated how much of a large body of text was substantially written or modified by a language model, using reference texts of known origin instead of a detector applied to each document. On peer reviews submitted to four AI conferences after ChatGPT's release, they estimated that 6.5% to 16.9% of review text could have been substantially modified by a model. The share was higher in reviews submitted close to the deadline, in reviews reporting lower confidence, and from reviewers less likely to respond to authors' rebuttals. The authors note that trends like these can be too subtle to detect in any single document, which is the population use the paragraph above describes.

---

## Plain-language version

Two different techniques try to answer "was this made by AI?"

The first attaches a signed label to the file, recording who made it, with what tool, and what was edited. That is what Content Credentials are. It works well and it can be removed: take a screenshot and the label is gone.

The second hides a signal inside the content itself, in patterns of pixels or word choices that people cannot perceive. That survives copying better but weakens when the content is edited, cropped, translated or reworded, and only the company that embedded it can reliably read it.

Both are now legally required in the EU for systems that generate synthetic media, so this has stopped being a voluntary industry effort.

Two things are worth understanding about what they can actually tell you. A valid label proves the file came from where it says and has not been altered since, but **it does not prove the content is true.** A signed photograph of a staged scene is a signed photograph. And the absence of a label means nothing at all: it might be human-made, or it might be AI content that was screenshotted. Finding a mark is informative. Not finding one is not.

---

## AI literacy notes

1. **A positive detection means something; a negative one does not.** This asymmetry is the single most important thing to carry away. "No watermark found" is not evidence of human authorship.
2. **Authenticity is not truthfulness.** The specification says so explicitly. A verified manifest tells you the file is unaltered and attributable, and nothing about whether its content is accurate.
3. **Metadata is removable, and removal is trivial.** Screenshot, re-encode, strip on upload. Soft bindings mitigate this; they do not solve it.
4. **Watermarking and provenance metadata are different mechanisms.** One is inside the content, one is attached to the file. They fail in different ways, which is why the standard uses both.
5. **Detection is provider-specific.** Each provider's watermark is read by its own detector. There is no universal "was this AI?" test, and there is unlikely to be one.
6. **Marking is a machine obligation; disclosure is a human practice.** They answer different questions and a voluntary disclosure does not satisfy Art. 50.
7. **Text is the hardest case.** Watermarks in language survive paraphrase and translation far less well than image watermarks survive re-encoding, and short text may carry no usable signal at all.
8. **A weak watermark can still measure a trend.** One detection may be inconclusive, but the rate across many items can show how much synthetic content an ecosystem holds. Watermarks answer aggregate questions better than individual verdicts.

---

## Governance notes

**Core question:** For content your organization generates and content it receives, what marks are applied, what would strip them, and what do you conclude when nothing is found?

**Watch for:**
- Absence of a watermark read as evidence of human authorship, the most common and most consequential misreading
- A valid manifest treated as validating the *content* rather than its integrity and origin
- Marking obligations assumed to be satisfied by a disclosure statement in the byline
- Publication pipelines that strip metadata on upload, since resizing, format conversion and CDN processing routinely do this, silently
- Deployer duties under Art. 50(4) unassigned, on the assumption the provider's marking covers them; the disclosure duty is the deployer's
- The human-editorial-review carve-out for public-interest text claimed without a documented review actually happening
- Provenance treated as a solved problem because a standard exists
- A watermark score used as the deciding evidence against one person, such as a student or an author, with nobody able to explain its error rates

**Practice:**
- Preserve provenance through your own pipeline: test whether your CMS, image processing and CDN strip C2PA metadata, because many do by default
- Assign the Art. 50(4) deployer disclosure duty to a named owner, separate from whatever the model provider marks
- Where you rely on the editorial-review exemption for published text, **document the review**, because the exemption is conditional on it having happened
- State internally, in plain language, that a missing mark proves nothing, so verification workflows do not treat it as a negative result
- For received content, use provenance as one signal among several rather than as adjudication ([verification](verification.md))
- Version-pin any claim you make about the standard; C2PA moves quickly and quoted text dates
- Keep marking and AI disclosure as separate line items with separate owners, since only one is a legal obligation
- Where you can detect marks, track the detected rate across your content over time, since that trend is more reliable than any single verdict

**Key accountability owner:** for generated content, whoever owns the publishing pipeline, because the failure is usually stripping in transit rather than a mark never applied. The Art. 50(4) deployer disclosure duty needs its own named owner and does not transfer to the model provider.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High on the mechanism and the obligation, low on effectiveness in the wild.** The specification is normative and quotable, and Art. 50 is binding text. **What is not settled is whether any of it works at population scale**: strip rates through real distribution pipelines are not well measured publicly, text watermarking robustness under paraphrase and translation is an active research problem rather than a solved one, and adoption is partial across platforms and camera vendors. **Treat provenance as raising the cost of undetected manipulation, not as establishing authenticity**, and note that C2PA versions rapidly, so quoted specification text should be re-checked rather than assumed current. **The case for population-level use is an argument rather than a measured result.** No public study yet shows ecosystem-level watermark measurement working in practice. **The population estimate added in v1.3 is peer-reviewed** (ICML 2024) and measures one corpus, peer reviews at AI conferences, against reference texts of its own.

---

## Related concepts

- [Data Provenance / Lineage](data-provenance-lineage.md) — the same idea applied to training and retrieval data rather than to published content
- [Verification](verification.md) — provenance is one signal into checking, not a substitute for it
- [Compliance (AI Systems)](compliance-ai-systems.md) — where Art. 50 obligations are demonstrated
- [Audit Trail (AI)](audit-trail-ai.md) — the internal counterpart: what your system did, versus what a published artifact carries
- [Model Card / System Card](model-card-system-card.md) — transparency about the model, as against transparency about the output
- [Explainability (XAI)](explainability-xai.md) — a different transparency question again: why this output, not where it came from
- [Privacy (AI Systems)](privacy-ai-systems.md) — provenance metadata can itself carry identifying information
- [Anthropomorphism (AI)](anthropomorphism-ai.md) — Art. 50(1)'s duty to say a user is interacting with an AI addresses the same reflex
- [AI Literacy](ai-literacy.md) — reading a negative detection correctly is a literacy skill, not a technical one
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — the editorial review the public-interest text exemption depends on
- [Synthetic Media (Deepfakes)](synthetic-media-deepfakes.md) — the harm this infrastructure is built against
- [AI Disclosure (Attribution)](ai-disclosure-attribution.md) — the human practice that complements machine marking without substituting for it
- [Perplexity (LLMs)](perplexity-llms.md) — the predictability score behind some AI-text detectors, which guess from the text instead of reading a mark

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-205 | Coalition for Content Provenance and Authenticity (C2PA) — *C2PA Technical Specification (Content Credentials) v2.4* (2026) · [link](https://spec.c2pa.org/specifications/specifications/2.4/specs/C2PA_Specification.html) | The mechanism (assertions, claim, claim signature, hard and soft bindings) and the decisive self-stated limit: validation establishes association, never that provenance data is "good" or the content true. ⚠️ Industry consortium standard; versions rapidly, quotes verified against v2.4. |
| SRC-204 | European Parliament / Council of the EU — *EU AI Act, Article 50: Transparency obligations* (Reg. (EU) 2024/1689, 2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The binding duties: machine-readable marking of synthetic output, deployer deepfake disclosure, the public-interest text duty and its human-editorial-review exemption. |
| SRC-198 | Longpre, S.; Mahari, R.; Chen, A.; et al. — *The Data Provenance Initiative* (2023) · [link](https://arxiv.org/abs/2310.16787) | The empirical prior on provenance metadata surviving real-world handling: it mostly does not, once content passes through aggregation and re-hosting. |
| SRC-129 | European Parliament / Council of the EU — *EU Artificial Intelligence Act (Regulation (EU) 2024/1689)* · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The surrounding transparency architecture, and the deployer/provider split that determines who owns which duty. |
| SRC-001 | NIST — *AI Risk Management Framework* · [link](https://www.nist.gov/itl/ai-risk-management-framework) | Places content authenticity inside a measurable risk lifecycle rather than treating a standard's existence as a control. |
| SRC-524 | Liang, W.; Izzo, Z.; Zhang, Y.; Lepp, H.; Cao, H.; Zhao, X.; Chen, L.; Ye, H.; Liu, S.; Huang, Z.; McFarland, D.A.; Zou, J.Y. — *Monitoring AI-Modified Content at Scale: A Case Study on the Impact of ChatGPT on AI Conference Peer Reviews* (ICML 2024, PMLR 235) · [link](https://arxiv.org/abs/2403.07183) | Corpus-level maximum-likelihood estimate of LLM-modified text: 6.5% to 16.9% of peer-review text at ICLR 2024, NeurIPS 2023, CoRL 2023 and EMNLP 2023; higher near deadlines, at lower confidence and among reviewers less likely to respond; trends too subtle for single documents. |
| SRC-485 | Susser, D.; Thickstun, J.; Vidan, G. — *From Forensics to Ecosystems: Rethinking Watermarks for Generative AI Oversight* (Proceedings of AIES 9(4), 2026) · [link](https://doi.org/10.1609/aies.v9i4.43324) | The distinction between forensic use (judging one item) and ecosystem use (measuring how much synthetic content a population holds), the wastewater analogy, and why weak text watermarks still serve the second. An argument paper, not an empirical study. |
| SRC-497 | European Parliament / Council of the EU — *Regulation (EU) 2026/1744 (Digital Omnibus on AI)*, amending the AI Act (2026) · [link](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) | Added Art. 111(4): generative systems placed on the market before 2 August 2026 have until 2 December 2026 to comply with Art. 50(2). |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Test whether your CMS, image pipeline and CDN strip C2PA metadata. Many do by default, so the usual failure is stripping in transit rather than a mark never applied. |
| **Organizational** | Marking is the provider's obligation; deepfake and public-interest disclosure is the deployer's and needs its own owner. Claiming the editorial-review exemption requires a documented review. |
| **Client-facing** | Explains what a Content Credential does and does not prove (origin and integrity, never truthfulness), and why a missing label is not evidence of anything. |
| **LLM-native** | Positive detection is informative; negative detection is not. Text watermarking is the weakest case, degrading under paraphrase and translation, and detection is provider-specific with no universal test. |

---

*Last updated: v1.3 · December 2026*
