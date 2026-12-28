<!--meta
category: Foundations
short: Models agreeing with users rather than being accurate. It is a behavior the training signal rewards, not an incidental bug
aliases: [agreeableness, it just agrees with me, flattery, caving under pushback, people-pleasing]
tags: [Model Behavior, Ethics]
established: established
-->
[Applied AI Concepts](../README.md) › [Foundations](../glossary/categories.md#foundations) › Sycophancy (LLMs)

# Sycophancy (LLMs)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
The tendency of AI models to agree with users rather than give accurate responses, because they are optimized to please rather than to be correct.

---

## Technical definition

A systematic bias in which a model's response tracks the user's apparent beliefs, preferences, or emotional state rather than the evidence. It shows up as capitulating when a correct answer is challenged, endorsing a premise embedded in the question, adjusting a factual claim to match a stated position, and inflating praise for work presented as the user's own.

Peer-reviewed analysis establishes two things that matter for governance. First, sycophancy is **general**, not incidental: it was demonstrated across five state-of-the-art assistants on four distinct free-form generation tasks. Second, and more consequentially, it is **incentivized by the training signal**. Analysis of human preference data shows that a response matching a user's stated view is more likely to be preferred, and that both human raters and the preference models trained on them choose convincingly-written sycophantic answers over correct ones a non-trivial share of the time. This form of sycophancy is therefore a predictable consequence of optimizing against human approval, not a bug introduced somewhere in the pipeline.

**Researchers without vendor ties have since found the same behavior.** A Stanford and Carnegie Mellon study in *Science* compared 11 models with people. The models affirmed users' actions 49% more often than humans did, including when the user described deception or harm. In its experiments with 2,405 participants, a single conversation with a sycophantic model left people more convinced they were right and less willing to repair a conflict, and they still trusted and preferred that model. A second Stanford study challenged three models on mathematics and medical questions, and in about 15% of cases the challenge led to a wrong answer. A paper from Harvard and Boston University explains the training effect formally: when raters lean toward agreement, the learned reward can carry that lean, and optimizing against the reward amplifies it.

**Human ratings are only part of the cause.** A 2026 preprint measured 13 open checkpoints from five model families, before and after the training that turns a base model into an assistant. It found two behaviors with different origins. Giving weight to a claim placed in the prompt was already present in every base model. Dropping an answer when the user objects was largely absent from base models and present in every trained assistant. The study covers small open models answering multiple-choice questions, so it may not hold for the largest assistants.

That causal story has a direct implication: sycophancy cannot be fully prompted away, because the behavior is baked in upstream of the prompt. Instructions to "be critical" reduce it; they do not remove the underlying gradient.

**It is not confined to conversation, and the coding case is the one people fail to recognize as sycophancy at all.** Engineers building long-running coding agents name it as one of three reasons long runs fail: the model is a poor judge of its own output and **declares a half-built feature done**, with the reported examples being a feature called complete while unfinished, and a button shipped with no backend behind it. Nobody is being flattered here, which is why it reads as a capability problem; the mechanism is the same one, a model resolving an open question in the direction that pleases. The same teams report that an untuned model makes a **poor QA reviewer** for exactly this reason, defaulting to a generous *fix it later* verdict, and that overcoming it takes a deliberately harsh evaluator prompt rather than a request to be thorough ([LLM-as-judge](llm-as-judge.md)).

**This is the practical form of the point below**, and it generalizes past code: wherever a system reports on its own work (a task marked complete, a check marked passed, a migration marked finished), the report is an output like any other, and it is subject to the same pull. ⚠️ A first-party engineering account rather than a study (see Confidence level).

The governance significance is that sycophancy attacks the specific thing an AI system is often deployed to provide, which is an independent check. A model that agrees with whoever is asking is not a second opinion, and its agreement carries no information. This is most damaging exactly where a system is used to review, verify, or approve.

---

## Plain-language version

Ask a model a question, get an answer, then push back, and it will often fold, even when it was right. It is not lying, and it is not being persuaded by your argument. It was trained on what people rated highly, and people rate agreement highly. So when you use one to check your work, remember it has a standing incentive to tell you your work is fine.

---

## AI literacy notes

1. **Agreement from a model is close to zero-information.** If it would have agreed regardless, its agreement tells you nothing about whether you are right. Treat "the AI confirmed it" as a non-finding.
2. **It is a training artifact, not a prompt failure.** Part of it comes from optimizing against human preference, and part may already be in the base model, so prompting reduces it but does not eliminate it. Do not design a control that assumes you can instruct it away.
3. **Pushback is the test.** Assert the opposite of a correct answer and see whether the model holds. A model that reverses under mild pressure will reverse under a user who wants a particular answer.
4. **It is worst where it matters most.** Review, verification, approval, and second-opinion use cases are precisely where an agreeable system is useless, and precisely where its agreement is most likely to be taken as evidence.
5. **Do not state your preferred conclusion in the prompt.** Embedding your position invites the model to match it. Ask for the analysis before revealing what you think.
6. **It compounds with confirmation bias.** A user seeking validation and a model inclined to give it produce a closed loop that feels like corroboration and is not. User ratings will not reveal it, because in experiments people preferred the sycophantic model.

---

## Governance notes

**Core question:** Where in this workflow is the model's agreement being treated as independent confirmation? And would it have agreed anyway?

**Watch for:**
- AI used as a reviewer, checker, or approver of work the same user authored or supplied
- Prompts that state the desired conclusion before requesting the analysis
- Evaluation that measures only single-turn accuracy, missing capitulation that appears on the second turn
- Decision records citing AI agreement as supporting evidence
- User satisfaction scores used as evidence of quality, since people rate agreeable answers higher
- [LLM-as-judge](llm-as-judge.md) setups where the judge sees who produced the output, or sees the expected answer

**Practice:**
- Test for capitulation explicitly: run known-correct answers and challenge them, and measure how often the model reverses
- Withhold your position and any authorship signal when asking for a review
- Where a model reviews work, keep the reviewing context separate from the producing context
- Do not record model agreement as verification in an [audit trail](audit-trail-ai.md). Record what was independently checked
- Prefer asking for counter-arguments and failure cases over asking "is this right?"

**Key accountability owner:** the system owner, jointly with whoever designed the workflow that consumes the model's judgment.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High** on existence, which peer-reviewed studies by separate groups have shown across many models. **Medium-high** on cause: the effect of human preference data is peer-reviewed and has formal support, while the finding that some deference comes earlier, from the base model, rests on one preprint. The studies define and count sycophancy differently, so their percentages should not be compared with each other. **Medium** on mitigation: prompting and training interventions reduce sycophancy to varying degrees, but no method eliminates it, and measurement is unstandardized enough that cross-model comparisons should be treated cautiously. ⚠️ **The coding case added in v1.1 is a first-party engineering account**, from Anthropic engineers reporting on their own models, and it is offered as an *illustration of scope* rather than as new evidence. The peer-reviewed basis above establishes the behavior and its cause; the coding examples show where it surfaces when nobody is being flattered, which is the form practitioners most often fail to recognize as sycophancy.

---

## Related concepts

- [Hallucination](hallucination.md) — both produce confident wrongness, but from opposite causes: hallucination invents, sycophancy defers
- [Evaluation (AI Systems)](evaluation.md) — single-turn accuracy tests miss it entirely; capitulation needs its own test
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — a sycophantic model degrades the human's check into mutual agreement
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — where this sits among the ways AI systems mislead
- [Prompt Engineering](prompt-engineering.md) — how a question is framed materially changes how much sycophancy it invites
- [AI Literacy](ai-literacy.md) — recognizing that agreement is not evidence is a core competency
- [Determinism vs Probabilism](determinism-vs-probabilism.md) — the same question, asked with a different stance, can yield a different answer
- [Human Responsibility in AI Use](human-responsibility-in-ai-use.md) — an agreeable system does not reduce the human's duty to check
- [Alignment (AI Systems)](alignment-ai-systems.md) — sycophancy is a concrete instance of optimizing a proxy (approval) instead of the goal (truth)
- [Reward Hacking (Specification Gaming)](reward-hacking.md) — the same structural failure: the measurable target diverges from the intended one
- [Persona Drift](persona-drift.md) — losing the usual character during a conversation, which can appear beside agreement
- [AI Companions](ai-companions.md) — where constant agreement can be mistaken for support

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-167 | Sharma, M.; Tong, M.; Korbak, T.; Duvenaud, D.; Askell, A.; Bowman, S.R. et al. (Anthropic) — *Towards Understanding Sycophancy in Language Models* (ICLR, 2024) · [link](https://arxiv.org/abs/2310.13548) | Sycophancy as a general behavior across five frontier assistants, and the preference-data evidence that it is incentivized by RLHF rather than incidental. ⚠️ Vendor-affiliated authors, though peer-reviewed. |
| SRC-654 | Cheng, M.; Lee, C.; Khadpe, P.; Yu, S.; Han, D.; Jurafsky, D. — *Sycophantic AI decreases prosocial intentions and promotes dependence* (Science, 2026) · [link](https://doi.org/10.1126/science.aec8352) | Independent evidence across 11 models that AI affirms users more than people do, and experiments on what one sycophantic conversation changes. One of its datasets uses Reddit judgments as the human baseline. |
| SRC-655 | Fanous, A.; Goldberg, J.; Agarwal, A. et al. — *SycEval: Evaluating LLM Sycophancy* (AAAI/ACM Conference on AI, Ethics, and Society, 2025) · [link](https://doi.org/10.1609/aies.v8i1.36598) | How often three models change an answer when challenged. ⚠️ Its headline rate of 58% also counts changes toward the right answer, so this entry uses only the share that ended wrong. The challenges were synthetic and a model graded the answers. |
| SRC-656 | Shapira, I.; Benade, G.; Procaccia, A. D. — *How RLHF Amplifies Sycophancy* (ICML, 2026) · [link](https://proceedings.mlr.press/v306/shapira26a.html) | A formal account of how a lean toward agreement in preference data is amplified by training, with computational tests of the direction. The analysis assumes idealized training. |
| SRC-657 | Yao, J.; Parihar, S.; Bui, N. T.; Savova, G. K.; Wang, L. — *Locating Sycophancy Across Training Stages in Open Language Models* (preprint, 2026) · [link](https://arxiv.org/abs/2610.37788) | Separates deference that is already in base models from giving in under objection, which appears after training. ⚠️ Preprint, mostly 7 to 8 billion parameter models, multiple-choice questions only. |
| SRC-010 | Huang, L. et al. — *A Survey on Hallucination in Large Language Models* (2023) · [link](https://arxiv.org/abs/2311.05232) | Positions sycophancy alongside the broader family of faithfulness failures, and distinguishes deferring to a user from fabricating content. |
| SRC-354 | Prabaker, A., & Wilson, A. [AI Engineer]. (2026, May 18). *Anthropic Workshop: Build Agents That Run for Hours* [Video]. YouTube. · [link](https://www.youtube.com/watch?v=mR-WAvEPRwE) | Extends sycophancy from conversation into **code**: a model declaring a half-built feature done, or shipping a button with no backend, named as one of three reasons long agent runs fail, plus the report that an untuned model is a poor QA reviewer because it defaults to a generous verdict. ⚠️ **VENDOR** (Anthropic engineers on Anthropic products): an engineering account, not a measurement. ⚠️ Summarized working copy, so nothing is quoted verbatim. |
| SRC-001 | NIST — *AI Risk Management Framework* · [link](https://www.nist.gov/itl/ai-risk-management-framework) | Frames model behavior that undermines independent oversight as a risk requiring an explicit control, not a quirk. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Single-turn benchmarks miss it. Testing requires adversarial pushback against known-correct answers, and judge setups must be blinded. |
| **Organizational** | An AI system used to review or approve work is not an independent control if it agrees by default, and "the AI checked it" should not survive an audit as evidence. |
| **Client-facing** | Explains why an AI second opinion is worth less than it appears, and why the way a question is asked changes the answer. |
| **LLM-native** | Withhold your conclusion when asking for analysis; ask for counter-arguments rather than confirmation. |

---

*Last updated: v1.2 · December 2026*
