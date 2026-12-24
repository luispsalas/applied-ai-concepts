<!--meta
category: Foundations
short: Systematic errors that unfairly advantage or disadvantage certain groups. They are often inherited from training data and rarely visible in any single output
aliases: [algorithmic bias, AI fairness, discrimination in AI, unfair outcomes, sampling bias, selection bias, model bias]
tags: [Ethics, Data Governance, Regulatory]
established: established
-->
[Applied AI Concepts](../README.md) › [Foundations](../glossary/categories.md#foundations) › Bias (AI Systems)

# Bias (AI Systems)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Systematic errors in AI outputs that unfairly advantage or disadvantage certain groups. They are often inherited from training data or embedded in design choices, rarely visible in the output itself.

---

## Technical definition

Bias in AI systems is systematic, repeatable error that produces outcomes which unfairly advantage or disadvantage particular groups. It is not random noise and not an occasional mistake. It is structured deviation that recurs across a population. NIST SP 1270 identifies three interacting categories:

1. **Systemic bias:** present in the institutions, historical data, and social structures the system learns from; the training data faithfully records a biased world and the model reproduces it.
2. **Statistical / computational bias:** introduced by the data and modeling pipeline: unrepresentative samples, label noise, proxy variables, optimization choices, and evaluation on non-representative benchmarks.
3. **Human / cognitive bias:** introduced by the people who frame the problem, choose features, and interpret outputs.

Bias is rarely visible in any single output; a loan denial or screening rejection looks individually reasonable, and the bias is a property of the distribution of decisions across groups, detectable only in aggregate. Fairness is not a single metric (demographic parity, equalized odds, and calibration can be mutually incompatible), so "unbiased" is always a choice about which fairness criterion the system is held to (Mehrabi et al. 2021). Chouldechova (2017) proved one of these conflicts: when the real rate of an outcome differs between groups, a score that is equally well calibrated for both cannot also give them equal error rates.

**Two well-known cases show how bias enters without anyone choosing it.**

- **The wrong target.** Obermeyer et al. (*Science*, 2019) studied an algorithm used across the US to pick patients for extra care. At the same risk score, Black patients were considerably sicker than White patients. The algorithm predicted health care *costs*, and less money was spent on Black patients with the same needs. The authors calculated that fixing this would raise the share of Black patients receiving extra help from 17.7% to 46.5%.
- **Bias that a direct question does not reveal.** Hofmann et al. (*Nature*, 2024) tested 12 language models, including versions of GPT-4. The models were more likely to match speakers of African American English with less prestigious jobs and with criminal convictions, based on dialect alone. Their open statements about African Americans were more positive. Training with human feedback hid the first pattern without removing it.

---

## Plain-language version

An AI system is biased when it is systematically wrong in a way that consistently helps some groups and hurts others. The key word is systematically, which means not "it made a mistake," but "it makes the same kind of mistake, in the same direction, again and again."

Most bias is inherited, not invented. If a model learns from historical hiring decisions that favored one group, it learns to favor that group, even if no one intended it and even if the protected attribute was never in the data. The model finds proxies (a postal code, a school name, an employment gap) and reconstructs the pattern.

You usually can't see bias by looking at one decision. It hides in the pattern across thousands of decisions. That's what makes it dangerous: each individual output looks defensible.

---

## AI literacy notes

1. **Bias is not the same as inaccuracy.** A model can be highly accurate overall and still be badly biased against a minority subgroup, because aggregate accuracy is dominated by the majority. "95% accurate" tells you nothing about who the 5% are.
2. **Removing the protected attribute does not remove the bias.** Models reconstruct sensitive attributes from correlated features (proxies). Fairness must be measured on outcomes, not assumed from input blindness.
3. **"Fair" is a contested, multi-valued choice.** Several reasonable fairness definitions are mathematically incompatible. Choosing one is a governance decision with winners and losers, and should be made explicitly and documented, not left to a library default.

---

## Governance notes

**Core question:** Has someone measured how this system's outcomes differ across groups? And has anyone decided, explicitly, which fairness definition it is held to?

**Watch for:**
- Aggregate accuracy reported with no subgroup breakdown
- "We removed the protected attribute" treated as proof of fairness
- A convenient target, such as cost, standing in for what the system is meant to predict
- A language model cleared because it gives good answers to direct questions about a group
- Fairness metric chosen implicitly by a library default rather than a documented decision
- No monitoring for bias drift after deployment

**Practice:**
- Require disaggregated evaluation (performance by subgroup) before deploying any consequential system
- Document the chosen fairness criterion and its rationale
- Assign a named owner for bias measurement on a defined cadence
- Treat proxy variables as in-scope for audit

**Key accountability owner:** the model/decision owner is accountable for bias measurement and the fairness-definition choice, and it cannot be delegated to the tool or the vendor.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High.** The existence, categories, and mechanisms of AI bias are well-documented and standardized (NIST SP 1270), and the fairness-metrics literature is mature and peer-reviewed (Mehrabi et al. 2021, Chouldechova 2017). Bias has also been measured in a widely used health algorithm and in language models, by independent teams in peer-reviewed journals. Both cases come from the United States, and the language models tested date from 2024 or earlier. What remains active is operational: which fairness definition applies in a given regulatory or business context, how to mitigate bias without introducing new harms, and how bias manifests in large generative models where training data is vast and opaque.

---

## Related concepts

- [Data Quality](data-quality.md) — bias is frequently a data-quality failure: unrepresentative or skewed training data is the most common upstream source
- [Hallucination](hallucination.md) — a different failure mode; bias is systematic skew across groups, hallucination is fabricated content
- [Explainability (XAI)](explainability-xai.md) — detecting and diagnosing bias often depends on being able to see which features drove a decision
- [Black Box](black-box.md) — opacity makes bias harder to locate; bias must be measured on outputs when internals can't be inspected
- [Human Responsibility in AI Use](human-responsibility-in-ai-use.md) — responsibility for discriminatory outcomes stays with the humans who deployed the system
- [AI Governance](ai-governance.md) — fairness-criterion selection and bias monitoring are governance decisions, not purely technical ones
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — bias is one named failure family, requiring its own detection-and-response control

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-121 | NIST — *Towards a Standard for Identifying and Managing Bias in Artificial Intelligence* (SP 1270, 2022) · [link](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1270.pdf) | Primary taxonomy: systemic, statistical/computational, and human-cognitive bias across the AI lifecycle; socio-technical framing. |
| SRC-122 | Mehrabi, N. et al. — *A Survey on Bias and Fairness in Machine Learning* (ACM Computing Surveys 54(6), 2021) · [link](https://doi.org/10.1145/3457607) | Peer-reviewed survey of bias sources and formal fairness definitions; establishes that fairness metrics can be mutually incompatible. |
| SRC-300 | Chouldechova, Alexandra (Carnegie Mellon University) — *Fair Prediction with Disparate Impact: A Study of Bias in Recidivism Prediction Instruments* (Big Data 5(2), pp. 153–163, 2017) · [link](https://doi.org/10.1089/big.2016.0047) | The proof that calibration and equal error rates cannot both hold when base rates differ between groups. |
| SRC-669 | Obermeyer, Z.; Powers, B.; Vogeli, C.; Mullainathan, S. — *Dissecting racial bias in an algorithm used to manage the health of populations* (Science 366(6464), pp. 447–453, 2019) · [link](https://doi.org/10.1126/science.aax2342) | Measured bias in a deployed health algorithm, traced to predicting cost instead of illness. Abstract read. |
| SRC-670 | Hofmann, V.; Kalluri, P. R.; Jurafsky, D.; King, S. — *AI generates covertly racist decisions about people based on their dialect* (Nature 633, pp. 147–154, 2024) · [link](https://doi.org/10.1038/s41586-024-07856-5) | Dialect prejudice in 12 language models, hidden and not removed by training with human feedback. ⚠️ Experimental prompts, not decisions made in real use. |
| SRC-001 | NIST — *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* (2023) · [link](https://www.nist.gov/itl/ai-risk-management-framework) | MEASURE/MANAGE functions: bias as a managed risk requiring measurement across the lifecycle. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Informs dataset auditing, fairness-metric selection, subgroup evaluation, and proxy detection. Aggregate accuracy is not a fairness signal. Disaggregated evaluation is mandatory. |
| **Organizational** | The risk that turns an AI deployment into a discrimination liability. Bias is measurable and therefore auditable, and increasingly, legally required to be. |
| **Client-facing** | Answers "could your AI discriminate?" honestly: bias is inherited by default and must be actively measured and mitigated, not assumed absent. |
| **LLM-native** | Bias in foundation models is harder to locate (vast, opaque training data) and surfaces in generation, ranking, and refusal behavior, which makes output-level evaluation and red-teaming essential. |

---

*Last updated: v1.1 · December 2026*
