<!--meta
category: Reliability & Quality
short: Using one language model to grade another's output. It is the only way to evaluate at volume, with documented biases including a preference for its own writing
aliases: [LLM as a judge, model graded evaluation, AI grading AI, automated evaluation, model as evaluator, auto-eval, judge model]
tags: [Evaluation, AI Literacy]
established: established
-->
[Applied AI Concepts](../README.md) › [Reliability & Quality](../glossary/categories.md#reliability--quality) › LLM-as-Judge

# LLM-as-Judge

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Using a language model to grade another model's output. It is the only evaluation method that scales to production volume, and one whose known biases mean its agreement with you is not the same as its correctness.

---

## Technical definition

A judge model is given a task, one or more candidate outputs, and a rubric, and returns a score or a preference. It substitutes for human raters in the places where human rating is too slow or too expensive, such as regression testing, A/B comparison, production monitoring, and preference data collection.

**The case for it is empirical, not merely practical.** Zheng et al. (NeurIPS 2023) found that strong judges *"can match both controlled and crowdsourced human preferences well, achieving over 80% agreement, the same level of agreement between humans."* That last clause is the load-bearing one: **the judge disagrees with humans about as often as humans disagree with each other**, which is the standard any human process is already held to.

**The same paper names the failure modes, and they are systematic rather than random**, which matters, because random error averages out across a large evaluation set and systematic error does not:

| Bias | What it does |
|---|---|
| **Position** | Prefers a candidate based on where it appears in the prompt |
| **Verbosity** | Prefers longer answers, independent of quality |
| **Self-enhancement** | Prefers output resembling its own |
| **Limited reasoning** | Grades poorly on tasks it cannot itself perform |

**Self-enhancement bias is the one with governance consequences.** If the judge and the system under test come from the same model family, the evaluation is structurally predisposed toward passing. That is not a subtle effect to be corrected for; it is a conflict of interest built into the setup.

**The structural countermeasure is a panel of judges from different model families, and in testing it beat the single strong judge.** Verga et al. (2024) built a *Panel of LLM evaluators* (PoLL) from three smaller models drawn from three disparate model families. Scores were aggregated by majority vote for binary correct/incorrect judgments and by averaging for 1–5 ratings. Across three judge settings and six datasets, the panel had the highest agreement with human annotators (Cohen's κ), ranked chatbot models closer to the crowd-sourced Chatbot Arena ordering than a single GPT-4 judge did, and cost over seven times less. Three of its findings bear directly on how a single judge fails:

- **Self-preference, measured.** Scoring against human annotators, *"the highest positive delta for each individual model being scored occurs when it is judged by itself."* The panel had the smallest spread in scores.
- **The judge choice changes the answer.** On one QA dataset, *"rankings of model performance change drastically depending on which LLM is used as the judge"*, so a leaderboard built on one judge partly reports that judge.
- **The strongest model was not the best judge.** GPT-4, the most capable judge tested, was the weakest on the QA evaluations and shifted with minor prompt changes, and the authors report *"there is not a single 'best' judge across all settings."*

⚠️ Three settings and a few panel compositions only, explicitly not tested on math or reasoning evaluation. All nine authors are from Cohere, one of whose models sits on the panel (see Confidence level).

**Different families still make the same mistakes.** Kim et al. (ICML 2025) compared the errors of more than 350 models. On one leaderboard of multiple-choice questions, two models that were both wrong picked the same wrong answer about 60% of the time, where choosing among the three wrong options at random would give one in three. Sharing a provider or an architecture raised the overlap, and so did accuracy: larger, more accurate models made correlated errors even across providers and architectures. In their judge experiment, a judge inflated the scores of models weaker than itself, because it marks a wrong answer as right when it gives the same one, under-scored models stronger than itself, and inflated models from its own provider. The authors advise calibrating each pairing of judge and graded model against ground truth. So a cross-family panel still reduces self-preference, and its agreement says less than its number of members suggests. ⚠️ Shown on multiple-choice questions, where the judge's own answer is its reference, not on free-form grading.

**Re-running the comparison with another provider's judge is a weaker check than it looks.** Han and Kim (2026, preprint) tested that habit in a preregistered study. Five judge models from three providers re-judged 4,000 Chatbot Arena battles that also carry a human vote, covering nine systems and 33 pairs of them. Agreement with the human vote was low for single verdicts (median Cohen's κ of 0.22), and the ranking of systems changed with the judge (Kendall's τ against the human ranking from 0.17 to 0.89). Requiring two cheap judges from different providers to agree raised precision by 0.10, but that gain came from filtering out one poorly aligned judge. When that judge was one of the pair, a conclusion survived for only 35% of comparisons. The judges' disagreements with the human vote also coincided far more often than independent errors would. The authors note that a single human vote per battle cannot separate shared judge bias from voter noise.

**A judge does not have to write its verdict out.** A 2026 benchmark tested a commercial classifier model that answers typed questions about an input (yes or no, pick one, or a score) with a probability for each answer, in place of a generative judge producing text. Asked one generic question per item, it ranked ten kinds of alignment failure, among them sycophancy, jailbreaks, deception and prompt injection, with a median AUROC of 0.886 across benchmarks and no task-specific training. It matched the reference scorer's agreement with human labels and cost 63 times less than the LLM judges it was compared with. Its probabilities were useful for routing: keeping the half of decisions whose probabilities sat furthest from 50% raised median accuracy from 0.793 to 0.933, so the remainder can go to a generative judge or a person.

⚠️ A preprint under review, by academic authors evaluating one version of a closed product, in English, against small target models. Most of its largest gains came from input fields that already encode the label (see Confidence level).

**Its confidence can decide which verdicts to keep.** A study from Carnegie Mellon (Li et al., 2026, preprint) used that probability judge as a first pass and escalated its uncertain verdicts to a reasoning judge. Where a verdict can be read off the text (ordinary preference, safety, factuality checked against evidence), it came within three points of GPT-6 at 0.36% of the fee. Where a verdict has to be worked out (math, code, logic, expert knowledge), it trailed by 7 to 28 points, and its confidence was lower on exactly those cases. With the confidence threshold fixed before testing, the cascade escalated 31% of 1,610 held-out pairs and was 0.9 points more accurate than GPT-6 alone at 41% of its fee. Routing broke down on answers styled to mislead and on prose with no reference answer, where every judge tested was close to chance yet confident.

⚠️ Two preprints. The cascade study evaluates one version of a closed commercial model through its API, so it can describe how the model behaves but not why. Han and Kim used Chatbot Arena data with one human vote per battle.

**There is a structural reason the pattern works at all, and it is worth stating because it also tells you how to build the judge.** Practitioners report that **tuning a standalone critic to be harsh is tractable, while tuning a builder to critique its own work is not**. The everyday version is that judging a meal is easier than cooking one. That asymmetry is the pattern's actual foundation: the judge is not merely a cheaper rater, it is a *different job* that the same model does better when it is not also the author. Three practices follow from it, all reported from production use:

- **Keep the roles genuinely separate**, with distinct system prompts and distinct context windows, not one model asked to switch hats.
- **Do not feed the judge the generator's traces.** Judging the output and reading the author's reasoning are different tasks, and mixing the two streams muddies the verdict.
- **Expect the untuned model to be a poor critic.** Out of the box it is reported as too generous (the *fix it later* verdict), which is [sycophancy](sycophancy-llms.md) wearing a QA hat, and is the specific thing the judge's system prompt has to overcome.

⚠️ These are engineering observations from a vendor describing its own products, not measured results (see Confidence level).

**The deeper limit: agreement is concordance, not correctness.** An 80% agreement rate says the judge and the humans reach the same verdict, not that either is right. Where both share a blind spot (a plausible-sounding wrong answer, a confidently-argued falsehood), the metric rises while quality does not. And the judge cannot reliably grade what it cannot do, which is precisely the case ([scalable oversight](scalable-oversight.md)) where automated review is most wanted.

---

## Plain-language version

Checking AI output by hand works until there is too much of it. The obvious fix is to have another AI do the marking, and it works better than you might expect: in one study, a strong judge model agreed with human raters about 80% of the time, which is roughly how often two humans agree with each other.

But the mistakes it makes are not random, and that is the problem. Random errors cancel out over a large test set. These do not, because they lean consistently in one direction:

- It favors whichever answer it sees first
- It favors longer answers
- **It favors writing that resembles its own**
- It marks badly on anything it could not do itself

The third one deserves attention. If you use a model to grade output from the same family of models, you have built something predisposed to approve. It looks like an independent check and is not.

And there is a limit underneath all of it. Agreeing with people is not the same as being right. If the judge and the humans share the same blind spot (a confident, well-written, wrong answer), the score goes up and the quality does not.

---

## AI literacy notes

1. **Agreement is not correctness.** An 80% agreement rate measures concordance with human raters; it says nothing about whether either was right.
2. **The biases are systematic, so scale does not cancel them.** More evaluation examples reduce noise, not a consistent lean.
3. **Self-enhancement bias makes same-family judging a conflict of interest**, not a minor correction.
4. **Verbosity bias rewards length**, so a system optimized against a judge drifts toward longer output regardless of value.
5. **Position bias is testable and cheap to control.** Swap the order and see whether the verdict follows the position.
6. **A judge cannot grade what it cannot do**, which is exactly the hard case automated review is wanted for.
7. **A rubric is part of the instrument.** Vague criteria produce plausible scores with no defined meaning.
8. **A panel of judges from different model families outperformed a single strong judge** in the one systematic comparison cited here, and it did so more cheaply.
9. **Which judge you pick can reorder a leaderboard.** A ranking produced by one judge is partly a property of that judge.
10. **Judges drift with model versions.** A score series that spans a provider update is not one series ([model version & update](model-version-update.md)).
11. **Different model families do not guarantee independent errors.** The more capable models become, the more often they make the same mistakes, so a panel's agreement can reflect a shared blind spot.

---

## Governance notes

**Core question:** What does our judge's score actually license us to say? And would we notice if it were systematically wrong in the direction we like?

**Watch for:**
- Judge and system-under-test drawn from the same model family, with no acknowledgement of self-enhancement bias
- A model or vendor selection decided by a single judge's ranking, when a different judge could reorder it
- A judge's conclusion treated as confirmed because a second provider's judge agreed, when judges tend to share their mistakes
- Judge agreement with humans reported as accuracy ([confidence vs accuracy](confidence-vs-accuracy.md))
- No held-out human-rated sample, so there is nothing to detect judge drift against
- A judge used as a quality *gate* on tasks its own capability does not cover ([scalable oversight](scalable-oversight.md))
- Automated scores in a governance artifact presented as an independent control
- Candidate order held constant across a comparison, leaving position bias uncontrolled
- Judge model or prompt changed mid-series, breaking comparability without a version record
- Systems tuned against the judge until they optimize for the metric rather than the goal ([reward hacking](reward-hacking.md))

**Practice:**
- **Use a different model family for the judge than for the system under test**, and say so in the evaluation record
- **Where the verdict carries weight, use a panel of judges from different model families and aggregate their scores**, rather than trusting one large judge; it reduced self-preference and cost less in the cited comparison
- **Calibrate each judge against items with known answers for each model it grades**, because its bias depends on whether that model is weaker, stronger or from the same provider
- **Randomize or swap candidate order** and check the verdict does not follow position, the cheapest bias control available
- Keep a standing human-rated sample and re-measure judge–human agreement periodically; a judge that has drifted looks identical to one that has not
- Control for length, or measure whether the judge's preference tracks it
- State the rubric explicitly and version it alongside the judge model and prompt ([audit trail](audit-trail-ai.md))
- **Do not use a judge as the final gate on anything a human could not adjudicate**, because that is the substitution [scalable oversight](scalable-oversight.md) warns about
- Report judge scores as evidence for a claim, alongside what would falsify it
- **Route by confidence where the judge provides one.** Send the least confident verdicts to a stronger judge or a person, and check that the confidence is calibrated before trusting the threshold ([confidence vs accuracy](confidence-vs-accuracy.md)). Set the threshold on your own labeled sample before use, and expect it to fail on adversarially styled answers and on tasks where the verdict must be derived

**Key accountability owner:** whoever owns the evaluation evidence for the system, because a judge is an instrument, and the person relying on a measurement owns the question of whether the instrument is calibrated.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-High.** Both halves come from the same peer-reviewed NeurIPS paper, which is unusually clean: the method's value and its named failure modes were established together rather than the caveats arriving later. **The scope limit matters more than the confidence rating:** the 80% agreement figure is for strong judges on general chat-quality comparison, and does not transfer to domain-specific, safety-critical or expert-level grading, where the judge's own capability is the binding constraint. Mitigations for position and verbosity bias are practical and tested; **no reliable mitigation exists for the case where judge and reviewed system share a blind spot**, which is the failure most likely to matter and the least likely to be visible in the metric. ⚠️ **The asymmetry argument added in v1.1 is a practitioner account, not a measurement**, from Anthropic engineers describing their own production setup. It is a persuasive *reason* the pattern works and is consistent with the peer-reviewed agreement results above, but no error rate is attached to it; the three practices that follow are reported experience rather than controlled comparisons. ⚠️ **The panel-of-judges finding added in v1.2 is a preprint by vendor authors**: all nine authors are from Cohere, and a Cohere model is one of the three panel members. The self-preference measurement and the judge-dependent rankings are the reasons it is cited; the headline advantage covers three evaluation settings and was not tested on math or reasoning. ⚠️ **The typed-classifier result added in v1.3 is a preprint**, by independent academic authors evaluating a closed commercial model in early access. It covers one model version, and the model's training method is unpublished. **The correlated-errors result added in v1.4 is peer-reviewed** (ICML 2025) and measures the shared blind spot this section calls unmitigated, on multiple-choice tasks only. **The cross-provider and cascade results added in v1.5 are preprints.** The first is preregistered and reports where its own hypothesis failed. The second tests one closed product, with blinded human adjudication. Both measure 2026 judges, so read them for the direction of the effect.

---

## Related concepts

- [Evaluation (AI Systems)](evaluation.md) — the practice this is a method within
- [Scalable Oversight](scalable-oversight.md) — the general problem, and the circularity this instance inherits
- [Automation Bias](automation-bias.md) — why an automated score gets accepted more readily than it should
- [Confidence vs Accuracy](confidence-vs-accuracy.md) — agreement and correctness are separate claims
- [Reward Hacking (Specification Gaming)](reward-hacking.md) — what happens when a system is optimized against the judge
- [Sycophancy (LLMs)](sycophancy-llms.md) — the same agreeableness pressure, on the generating side
- [Model Version & Update](model-version-update.md) — a judge is a dependency, and score series break across versions
- [Data Leakage (Model Evaluation)](data-leakage-model-evaluation.md) — the other way an evaluation number stops meaning what it says
- [Audit Trail (AI Systems)](audit-trail-ai.md) — judge model, prompt and rubric belong in the record

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-242 | Zheng, L.; Chiang, W.-L.; Sheng, Y.; Zhuang, S.; Wu, Z.; Lin, Z.; Xing, E.P.; Zhang, H.; Gonzalez, J.E.; Stoica, I. — *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (NeurIPS Datasets & Benchmarks, 2023) · [link](https://arxiv.org/abs/2306.05685) | Both halves: strong judges achieve "over 80% agreement, the same level of agreement between humans", and the four named biases (position, verbosity, self-enhancement, and limited reasoning ability). |
| SRC-220 | Bowman, S.R.; Hyun, J.; Perez, E. et al. (Anthropic) — *Measuring Progress on Scalable Oversight for Large Language Models* (2022) · [link](https://arxiv.org/abs/2211.03540) | The circularity this method inherits: where a human could not adjudicate the output, an automated judge relocates the trust question rather than answering it. ⚠️ Vendor-authored preprint. |
| SRC-174 | Goddard, K.; Roudsari, A.; Wyatt, J.C. — *Automation bias: a systematic review of frequency, effect mediators, and mitigators* (JAMIA, 2012) · [link](https://doi.org/10.1136/amiajnl-2011-000089) | Why a judge's score is accepted more readily than a human rater's, and degrades rather than informs the reviewer's own judgment. |
| SRC-354 | Prabaker, A., & Wilson, A. [AI Engineer]. (2026, May 18). *Anthropic Workshop: Build Agents That Run for Hours* [Video]. YouTube. · [link](https://www.youtube.com/watch?v=mR-WAvEPRwE) | The **asymmetry argument** for why the judge pattern works (tuning a standalone critic to be harsh is tractable while tuning a builder to self-critique is not), plus three production practices that follow: separate context windows and system prompts, withholding the generator's traces from the judge, and treating the untuned model's generosity bias as the thing the judge prompt must overcome. ⚠️ **VENDOR** (Anthropic engineers on Anthropic products): an engineering account, not a measurement, and no agreement rates or error bars are reported. ⚠️ Summarized working copy, so nothing is quoted verbatim. |
| SRC-369 | Verga, P.; Hofstätter, S.; Althammer, S.; Su, Y.; Piktus, A.; Arkhangorodsky, A.; Xu, M.; White, N.; Lewis, P. (Cohere) — *Replacing Judges with Juries: Evaluating LLM Generations with a Panel of Diverse Models* (2024) · [link](https://arxiv.org/abs/2404.18796) | The **panel-of-judges** countermeasure: three smaller judges from disparate model families, aggregated by majority vote or average, had the highest agreement with human annotators, less intra-model bias and over seven times lower cost than a single GPT-4 judge. Also the direct measurement that each judge's largest upward deviation came when scoring its own model, and that rankings changed drastically with the choice of judge. ⚠️ **Preprint by vendor authors** (all Cohere, with a Cohere model on the panel); three evaluation settings, not math or reasoning. Read in full. |
| SRC-515 | Han, S.; Kim, M. (CEO Business School) — *Swapping the Judge Changes the Ranking: A Preregistered Study of Cross-Provider Replication in LLM-Judged System Comparisons* (arXiv 2611.04090, 2026, preprint) · [link](https://arxiv.org/abs/2611.04090) | Five judges from three providers on 4,000 Chatbot Arena battles: median κ 0.22 with the human vote, ranking τ 0.17 to 0.89; two-provider agreement adds 0.10 precision only by filtering one poor judge; disagreements co-occur beyond independence. |
| SRC-516 | Li, Y.; Miao, Y.; Krishnan, R.; Padman, R. (Carnegie Mellon University) — *JEV-as-a-Judge: Accept When Confident, Escalate When Unsure* (arXiv 2609.26550, 2026, preprint) · [link](https://arxiv.org/abs/2609.26550) | Confidence-gated cascade: within three points of GPT-6 on read-off verdicts at 0.36% of its fee, 7 to 28 points behind on derived ones; frozen threshold escalates 31% of 1,610 pairs, 0.9 points above GPT-6 at 41% of its fee; fails on style-adversarial pairs and reference-free prose. |
| SRC-398 | Guo, R.; Liu, Y.; Deng, G.; Li, Y.; Zhao, L.; Wu, Y.; Chen, S.; Zhang, Y.; Zhang, L.Y. — *Just Ask Jev: Reinforcement Learning for Calibrated Decisions as a Zero-Shot Detector of AI Alignment Failures* (2026) · [link](https://arxiv.org/abs/2609.29429) | A judge that returns probabilities for typed questions instead of text: median AUROC 0.886 on ten alignment failures, agreement with human labels matching the reference scorer, 63 times cheaper, and confidence usable for routing. ⚠️ Preprint; one version of a closed product. |
| SRC-065 | Liang, P. et al. (Stanford CRFM) — *Holistic Evaluation of Language Models (HELM)* (TMLR, 2023) · [link](https://arxiv.org/abs/2211.09110) | Multi-metric, multi-scenario evaluation as the surrounding practice, in which a judge supplies one metric among several, not a verdict. |
| SRC-491 | Kim, E.; Garg, A.; Peng, K.; Garg, N. — *Correlated Errors in Large Language Models* (ICML, 2025) · [link](https://proceedings.mlr.press/v267/kim25e.html) | Error correlation across more than 350 models: about 60% shared wrong answers on HELM against 1/3 by chance, rising with accuracy even across providers; a judge inflates weaker and same-provider models and under-rates stronger ones. ⚠️ Multiple-choice tasks; judge uses its own answer as reference. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Use a different model family than the system under test, randomize candidate order, version the judge model, prompt and rubric together, and keep a human-rated sample to detect drift. |
| **Organizational** | A judge score is an instrument reading, not an independent control. Same-family judging is a conflict of interest, and agreement with humans is not accuracy. |
| **Client-facing** | Explains how quality is checked at volume, and what human review still covers. |
| **LLM-native** | The biases are systematic, so scale does not cancel them, and self-enhancement bias means a model family grading itself is predisposed to pass. |

---

*Last updated: v1.5 · December 2026*
