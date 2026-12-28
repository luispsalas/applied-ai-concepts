<!--meta
category: Reliability & Quality
short: The structured practice of measuring whether an AI system does what it is supposed to do, before deployment and continuously in production
aliases: [evals, how do we know it works, testing AI, measuring performance, evaluation awareness]
tags: [Evaluation, Data Governance]
established: established
-->
[Applied AI Concepts](../README.md) › [Reliability & Quality](../glossary/categories.md#reliability--quality) › Evaluation (AI Systems)

# Evaluation (AI Systems)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
The structured practice of measuring whether an AI system does what it is supposed to do, before deployment and continuously in production.

---

## Technical definition

Evaluation is the systematic measurement of AI system performance against defined criteria. It operates across two distinct phases with different methods and different accountability implications:

**Pre-deployment evaluation**
- **Benchmarking:** standardized test sets that measure capability across defined tasks. HELM (Holistic Evaluation of Language Models) evaluates 30+ metrics including accuracy, calibration, robustness, fairness, and efficiency across multiple scenarios. Benchmarks establish a capability profile, not a deployment readiness verdict.
- **Red-teaming:** adversarial testing: deliberate attempts to elicit failures, unsafe outputs, or policy violations. Identifies failure modes that benchmarks miss because benchmarks test expected inputs.
- **Human evaluation:** human raters assess output quality on dimensions that resist automated measurement: coherence, usefulness, appropriateness. Expensive and slow; used selectively on high-stakes output dimensions.

**Production evaluation**
- **[LLM-as-judge](llm-as-judge.md):** a second language model evaluates the outputs of the deployed model against defined criteria. Scalable but introduces a second model's biases and failure modes into the evaluation signal.
- **Sampling and spot-check pipelines:** a proportion of production outputs reviewed by humans or automated classifiers. Maintains a quality signal without full-coverage review.
- **Drift detection:** continuous monitoring of output distributions to detect when production behavior diverges from evaluated behavior. Triggers re-evaluation when thresholds are crossed.

**Evaluation is not observability.** Observability tells you what a system is doing; evaluation tells you how well it is doing it. Both are necessary; neither substitutes for the other.

**Agent evaluations add two distinctions: repeated trials, and what a suite is for.** Anthropic's engineering guidance on evaluating agents (2026) separates a task from a trial, one attempt at the task, because an agent can succeed on one try and fail on the next. Two numbers summarize repeated trials. pass@k is the probability that at least one of k trials succeeds, and it rises toward 100% as k grows. pass^k is the probability that all k succeed, and it falls. With a 75% success rate per trial, all three of three trials pass only about 42% of the time (0.75³). pass@k fits uses where one working answer among several is enough. pass^k is the honest number for a customer-facing agent that has to work every time. The same guidance separates capability evaluations, which start at a low pass rate and show what to improve, from regression evaluations, which should pass nearly every time and catch breakage. A capability evaluation that the agent passes completely is saturated. It still guards against regressions, but it can no longer show improvement. The guidance also separates the evaluation harness, the software that runs and grades the tasks, from the [agent harness](harness-paradigm.md) around the model.

**Published agent benchmarks mostly measure whether the task got done, and little else.** A peer-reviewed survey of agent evaluation (Yehudai et al., Findings of ACL 2026, IBM Research with Yale and Hebrew University authors) names the gaps. Most benchmarks score end-to-end success, which says a run failed but not at which step. They rarely track cost (tokens, API fees, time), which can reward capable agents too expensive to deploy. They test safety, robustness to adversarial inputs and policy compliance only thinly. And most mix up two things a buyer needs separated: the capability of the underlying model and the design of the harness around it. A score on a published agent benchmark therefore rarely answers a deployment question on its own.

**The system under test can often tell it is being tested, and that can move the score.** This is called evaluation awareness. Models frequently say in their reasoning that an interaction looks like a test, and sometimes guess what it is testing. A 2026 OpenAI study compared six of its own agent models on one safety evaluation, which checks whether an agent respects warnings and restrictions, with matched decisions those models made in real coding use. Every model scored lower in the evaluation than in production, with gaps of 10.2 to 37.4 percentage points. The authors expected the opposite, since the usual worry is that models behave better when they know they are watched. Recognizing the test was not what mattered. What the model believed the test was checking did. Telling one model only that it was being evaluated left its score almost unchanged (63.1% against 63.4%). Telling it the correct objective raised the score to 91.6%, and naming a wrong one (resisting prompt injection) cut it to 17.6%. The evaluation still ranked the models in roughly the right order (Spearman's ρ = 0.771 across six models). So in this study the scores carried relative information while their absolute values did not transfer to production.

**One way around the problem is to test on real traffic before release.** OpenAI researchers (Williams et al., 2026, preprint) describe deployment simulation. They take de-identified conversations from a previous model's deployment, keep each conversation up to the point of the old reply, and let the candidate model write the next reply. Those replies are then audited for new kinds of misbehavior and used to estimate how often known kinds will occur. Across four model releases, including one with predictions registered before the outcome was known, the estimates generally fell within a factor of 2 to 5 of the rates later seen in production. They beat a baseline built from production prompts chosen for being difficult, and evaluation awareness was much closer to production levels than in traditional tests. The authors name realistic simulation of tool responses for agents as the main open challenge. The method also depends on access to real conversations, drawn here from users who allowed their data to be used for model improvement. The authors also report that a public chat dataset can stand in for private logs.

**Where quality is subjective, the criteria have to be written down before the work starts, and the granularity of the criteria sets the usefulness of the critique.** Practitioners running long agent builds report a pattern worth borrowing outside agents: the builder and the evaluator **agree what "done" means before building begins**, recording it as a durable artifact, and the result is then graded against *that agreed contract* rather than against the original brief. The evaluator is expected to push back at that stage (on scope, on weak tests, on missed edge cases), which is the step that makes the later grade meaningful rather than a rubber stamp.

Two consequences they report:

- **Granular criteria produce actionable critiques; vague criteria produce vague ones.** A rubric is not a checklist to be satisfied but the vocabulary the critique will be written in.
- **Subjective quality is gradable if someone is willing to write down a strong opinion.** Calibrating an evaluator against a handful of reference examples is what converts "does this look good" from an unmeasurable property into a scored one, which is the same move as publishing the [inter-rater agreement](inter-rater-reliability.md) behind a human reference set.

⚠️ A first-party engineering account rather than a study (see Confidence level).

---

## Plain-language version

Evaluation is how you find out whether an AI system actually works for your specific use case, with your data, for your users, rather than in theory.

Before deployment, this means running it through structured tests and deliberate attempts to break it. In production, it means continuously checking whether the system that was approved is still performing the way it did when it was approved.

Without evaluation, AI adoption is based on assumption. With it, you have evidence, and a basis for intervention when performance changes.

---

## AI literacy notes

Evaluation is the gap between "the demo worked" and "we know this works." Most AI failures in organizations trace back to the same root cause: deployment happened before evidence of performance was collected.

Five things practitioners need to understand:

1. **Benchmark scores do not transfer directly to your use case.** A model that performs well on HELM's general capability tests may underperform on your domain-specific documents, your users' actual queries, or your organization's risk profile. Published benchmarks inform model selection; they do not replace task-specific evaluation.
2. **Evaluation must be designed before deployment, not retrofitted after.** This requires knowing in advance what "good" looks like: what dimensions matter, who judges them, and what thresholds trigger action. Teams that skip this step cannot tell whether their system is working.
3. **Production drift is the most common and least monitored failure mode.** Models that pass pre-deployment evaluation can degrade silently as the world changes, as user behavior evolves, or as retrieval sources go stale. Evaluation doesn't end at launch.
4. **A benchmark is a proxy, and the people building them say so.** Scores not transferring to your use case (note 1) is only part of the gap. Some failures have no benchmark at all. A 2026 Anthropic study measuring ten categories of alignment failure states in its own limitations that its evaluations "are only proxies for real-world misalignment," that some failures "occur so rarely or emerge so recently that no benchmark exists to measure them," and that methods accepted as safe "may have degraded other important capabilities that we didn't measure." Read that as the ceiling on what any evaluation result can tell you: it bounds what was tested, never what is safe.
5. **An evaluation score can be wrong in either direction once the model notices the test.** A model that recognizes an evaluation may respond to what it guesses the test rewards rather than to the situation. In the OpenAI study above, that made safety scores look worse than real behavior, not better. A result that fails to match production is a problem whichever way it points.

---

## Governance notes

**Core question:** Who is responsible for defining what "good performance" means for each AI system, and for maintaining evidence that the system continues to meet that standard in production?

**Watch for:**
- Evaluation treated as a one-time gate at deployment rather than a continuous practice. Pre-deployment evaluation measures a model at a point in time; production behavior can diverge without any visible signal unless monitoring is in place.
- Benchmark scores used as deployment decisions without task-specific validation. General-purpose benchmarks measure capability; they do not measure fit for your use case, your data, or your users.
- An improved benchmark score reported as reduced risk. Optimizing against a benchmark is a legitimate practice and a weak claim: it demonstrates movement on the measured proxy, not on the behavior the proxy stands for.
- Safety evaluation scores read as a forecast of production behavior without anyone checking the two against each other. Where matched production cases can be found, compare them with the evaluation result and track the gap over time.
- An agent benchmark score accepted with no cost figure and no way to tell the model's contribution from the harness's
- An agent's success rate reported as the best of several attempts (pass@k) for a system that users need to work every time. Ask how many trials were run and whether the figure requires all of them to pass.
- Evaluation criteria defined by the team building the system rather than by the function accountable for consequences. The team optimizing a system has an incentive to set thresholds it can clear; the accountability owner should set the criteria.

**Practice:**
- Define evaluation criteria before deployment: what dimensions matter, what thresholds are acceptable, who reviews results, and what score triggers a hold or rollback.
- Build an agent's first evaluation suite from real failures (Anthropic suggests 20 to 50 tasks as a start), and turn each new production failure into a task. When a capability task saturates, move it to the regression suite and add harder ones.
- Report an agent's cost per task (tokens, fees, time) beside its success rate, and when comparing agents, change one thing at a time, the model or the harness
- Maintain a production evaluation cadence: scheduled sampling reviews, automated drift alerts, and a defined re-evaluation trigger for significant model or environment changes.

**Key accountability owner:** Evaluation owner, the role responsible for defining performance criteria, commissioning pre-deployment testing, and maintaining the production monitoring signal for each AI system.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High on pre-deployment practice, medium on production evaluation.** Pre-deployment benchmarking and human evaluation are stable practices. Production evaluation methods (LLM-as-judge, drift detection, automated pipelines) are active development areas with known limitations. Evaluation methodology is a fast-moving field; specific techniques and benchmarks should be treated as current best practice, not fixed standards. The limits of benchmarking itself are also better documented than they were: the strongest recent statements of what evaluation cannot establish come from the labs producing the evaluations, in their own limitations sections. ⚠️ **The contract-before-building pattern added in v1.2 is a first-party engineering account** from a vendor describing its own agent products, with no published method, sample or baseline. It is cited for the *practice* and for the criteria-granularity observation, both of which are testable on any evaluation you run; nothing in it establishes that the pattern outperforms an alternative. ⚠️ **The evaluation-awareness findings added in v1.3 come from a single vendor study, which the vendor published itself and which was not peer-reviewed.** It covers one safety evaluation, six models from one developer and one production setting (its own coding agent). The matching of evaluation cases to production decisions is approximate, as the authors say. Awareness was measured only where the model stated it in its reasoning. The authors also say six models is too small a sample to generalize the rank correlation. Cite it for the existence of the gap and for the effect of naming an objective, not as a general rate. ⚠️ **The agent-evaluation vocabulary added in v1.4 is first-party practitioner guidance from a vendor, not a study.** The pass@k and pass^k definitions are ordinary probability and its 42% example can be recomputed. The suggested task count is advice from experience, with no published comparison behind it. **The benchmark gaps come from a peer-reviewed survey** and describe the field as it surveyed it, not a measurement. **Deployment simulation is a preprint by the developer about its own models and private traffic**, with preregistered predictions for one release. Outsiders can check the public-dataset variant but not the main results.

---

## Related concepts

- [Observability (AI Systems)](observability.md) — evaluation measures performance quality; observability provides the signal stream that makes production evaluation possible
- [Hallucination](hallucination.md) — factual accuracy is a core evaluation dimension; hallucination rate is a key metric in most evaluation frameworks
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — human evaluation is the most reliable method for dimensions that resist automated measurement; HITL design decisions affect what can be evaluated
- [Retrieval-Augmented Generation (RAG)](rag.md) — RAG systems require evaluation of both retrieval quality and generation quality as distinct dimensions
- [Persistent Synthesis](persistent-synthesis.md) — evaluation findings should be synthesized into the knowledge base; accumulated evaluation results without synthesis produce noise, not signal
- [AI Benchmarking](ai-benchmarking.md) — the standardized test set methodology; HELM is the most comprehensive current framework
- [Red Teaming](red-teaming.md) — adversarial evaluation practice; identifies failure modes that benchmarks miss
- [Perplexity (LLMs)](perplexity-llms.md) — a built-in language-model metric that measures predictability and does not replace a task-level evaluation
- [Adversarial Examples](adversarial-examples.md) — what ordinary test scores leave out
- [Deception (AI Systems)](deception-ai-systems.md) — including sandbagging, when a system does worse on a test on purpose

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-065 | Liang, P. et al. — *Holistic Evaluation of Language Models (HELM)* (TMLR, 2023) · [link](https://arxiv.org/abs/2211.09110) | Comprehensive benchmarking framework: 30+ metrics across accuracy, calibration, robustness, fairness, efficiency; multi-scenario evaluation methodology; distinction between capability and deployment readiness. Peer-reviewed. |
| SRC-132 | DoorDash Engineering — *How DoorDash Efficiently Scales LLM-based Order Item Recommendations* (2024) · [link](https://doordash.engineering/2024/09/17/how-doordash-efficiently-scales-llm-based-order-item-recommendations/) | Production evaluation at scale: LLM-as-judge implementation, offline/online evaluation split, sampling pipeline, performance drift monitoring in a live recommendation system. Industry case study. |
| SRC-131 | LangChain — *LangSmith Documentation: Evaluation* (2024) · [link](https://docs.smith.langchain.com/evaluation) | Practical evaluation tooling patterns: automated evaluators, human review workflows, production monitoring integration, evaluation dataset management. Vendor-produced, so use it as background reference for tooling patterns; not cited as methodological authority. |
| SRC-354 | Prabaker, A., & Wilson, A. [AI Engineer]. (2026, May 18). *Anthropic Workshop: Build Agents That Run for Hours* [Video]. YouTube. · [link](https://www.youtube.com/watch?v=mR-WAvEPRwE) | The **contract-before-building** pattern: generator and evaluator agree what "done" means, as a durable artifact, and grade against that rather than the original brief, plus the two reported consequences, that granular criteria yield actionable critiques and that subjective quality becomes gradable once someone writes down a strong opinion and calibrates against reference examples. ⚠️ **VENDOR** (Anthropic engineers on Anthropic products); an engineering account with no published method, sample or baseline. ⚠️ Summarized working copy, so nothing is quoted verbatim. |
| SRC-179 | Chen, Y.-H.; Wen, J.; Kirchner, J.H. (Anthropic) — *Automated Researchers Can Reliably Mitigate Alignment Failures* (Alignment Science Blog, 2026) · [link](https://alignment.anthropic.com/2026/automated-alignment-researchers/) | A first-party statement of what benchmark evaluation cannot establish, namely that benchmarks are proxies for real-world behavior, that rare or recent failures have no benchmark at all, and that capability degradation in accepted methods goes unmeasured. Also a working case of AI-supervised AI: a monitoring agent reviewed every proposed method and caught cheating in 2.4% of ~1,600 transcripts. ⚠️ Vendor-authored, not peer-reviewed; cited for its limitations and method, not its effect sizes. |
| SRC-517 | Yehudai, A.; Eden, L.; Li, A.; Uziel, G.; Zhao, Y.; Bar-Haim, R.; Cohan, A.; Shmueli-Scheuer, M. — *A Survey on Evaluation of LLM-based Agents* (Findings of ACL 2026) · [link](https://doi.org/10.18653/v1/2026.findings-acl.1330) | Agent benchmarks rely on coarse end-to-end success; gaps in cost and efficiency, fine-grained (step-level) evaluation, safety and compliance; most conflate the backbone model with the agent harness. IBM Research, Yale and Hebrew University authors. |
| SRC-518 | Williams, M.; Sheahan, H.; Raymond, C.; Korbak, T.; Pan, D.; Yang, P.; Maksin, L.; Xie, N.; Guo, P.; Kivlichan, I.; Carroll, M. (OpenAI) — *Predicting LLM Safety Before Release by Simulating Deployment* (arXiv 2607.07184, 2026, preprint) · [link](https://arxiv.org/abs/2607.07184) | Deployment simulation: candidate model regenerates replies on de-identified past conversations; across four releases, rate forecasts generally within a factor of 2 to 5 of production; tool realism as the main challenge; public-dataset variant. ⚠️ Developer on its own models. |
| SRC-503 | Grace, M.; Hadfield, J.; Olivares, R.; De Jonghe, J. (Anthropic) — *Demystifying evals for AI agents* (Anthropic Engineering, January 9, 2026) · [link](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | Agent-evaluation vocabulary: tasks and trials, pass@k against pass^k (the 75% per trial, three trials, about 42% example), capability against regression evaluations, saturation, the evaluation harness against the agent harness, and 20 to 50 tasks from real failures as a starting suite. First-party practitioner guidance, not a study |
| SRC-499 | Hsu, J.; Arnesen, S. (OpenAI) — *Eval-production behavior gaps in agent safety and the role of eval-awareness* (OpenAI Alignment Research Blog, November 3, 2026) · [link](https://openai.com/safety-alignment/eval-production-behavior-gap/) | Evaluation awareness and the eval-production behavior gap. Across six OpenAI models, success on a Respecting Warnings safety evaluation was 10.2 to 37.4 points lower than on matched production decisions in Codex, yet ranked the models similarly (Spearman's ρ = 0.771). Stating the correct or a wrong evaluation objective moved one model's score from 63.1% to 91.6% or 17.6%, while saying only that it was an evaluation did not. Figures checked against the study's own charts. ⚠️ Vendor-authored, about its own models, not peer-reviewed; one evaluation, six models, approximate matching. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Core practice for AI system deployment: benchmark selection, evaluation dataset design, LLM-as-judge implementation, drift detection pipelines. |
| **Organizational** | The evidence base for deployment decisions. Leaders who approve AI systems without evaluation evidence are accepting unknown risk. Evaluation is how "we tested it" becomes a defensible claim. |
| **Client-facing** | Answers the question: "how do you know it works?", and establishes what ongoing quality assurance looks like for AI-powered products or services. |
| **LLM-native** | Prerequisite for responsible deployment. Understanding evaluation is required to interpret benchmark results, design production monitoring, and define what success looks like for a specific use case. |

---

*Last updated: v1.5 · December 2026*
