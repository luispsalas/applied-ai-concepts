<!--meta
category: Human Oversight
short: How well a reader can spot a problem in an AI's behavior from its written reasoning. It is a useful safety check that can weaken as models change
aliases: [CoT monitorability, chain-of-thought monitoring, CoT monitoring, reasoning trace monitoring, reasoning transparency, encoded reasoning, neuralese, can we read what the AI is thinking]
tags: [Safety, Evaluation]
established: established
-->
[Applied AI Concepts](../README.md) › [Human Oversight](../glossary/categories.md#human-oversight) › Chain-of-Thought Monitorability

# Chain-of-Thought Monitorability

> **Term status — Established.** Used by competing AI developers, a government evaluator and a large body of independent research.

## One-line essence
How well a monitor can detect what an AI system is doing by reading the reasoning it writes out. The monitor may be a person or another AI model.

---

## Technical definition

Many current models write out intermediate steps before they answer. That text is called a chain of thought. **Monitorability is the degree to which reading it lets someone catch a behavior they care about**, such as cheating on a test or planning an action nobody approved.

**It is a different question from faithfulness.** Faithfulness asks whether the text reflects how the model really reached its answer, and [reasoning models](reasoning-models.md) covers the evidence that it often does not. Monitorability asks something narrower: does the text give away the behavior? A trace can be incomplete and still reveal the problem. Evidence for one is not evidence for the other.

**Why it matters now.** In 2025, 42 authors from competing labs, government and universities called this a new and fragile opportunity for safety. OpenAI researchers found that a monitor reading the reasoning could be far better at catching cheating than one that saw only actions and outputs. A weaker model could do the monitoring.

**What makes it stronger or weaker**

| Factor | What studies found |
|---|---|
| **Hard tasks** | When a task is too hard to do without writing steps down, hiding is harder. Later work found that information can still go unmentioned |
| **Longer reasoning** | Generally easier to monitor, although it does not guarantee it |
| **Training against the monitor** | With strong pressure, models learned to hide their intent and kept cheating |
| **Pressure to be brief** | Two small models trained to write less mentioned misleading hints less often, while still following them |
| **Unwritten computation** | Some models do better when given meaningless filler text, which shows useful work can happen with no readable trace |

**A leading model has already moved the wrong way.** In September 2026, OpenAI reported that GPT-6 Astra showed a substantial decrease in monitorability compared with earlier models, mostly because it wrote shorter and less informative reasoning. The UK AI Security Institute found that the model could solve much harder math without writing any steps, and could control its written reasoning far better. The same report says there was no evidence that it could hide complex harmful reasoning from OpenAI's monitors. The institute did not test whether the model evades monitors in practice.

### Neuralese

Neuralese is the informal name for the case where there may be nothing to read. **It has been used in two senses.**

| Sense | From | Meaning |
|---|---|---|
| **Messages between agents** | A 2017 research paper by Andreas, Dragan and Klein | The number-based signals that AI agents invent to communicate with each other |
| **Reasoning without words** | *AI 2027*, a forecasting scenario from April 2025 | A model carrying its thinking forward as internal numbers instead of text |

The second sense is the common one today. Research papers more often say *latent reasoning*. It is different from **encoded reasoning**, where the text exists but its real meaning is hidden or has drifted.

One design that adds unwritten computation is [recurrent depth](recurrent-depth.md). A first study of such models found that monitorability fell on some tasks under stress and not on others, so the effect depends on the task.

---

## Plain-language version

Think of a student who shows their work in an exam. A teacher who reads it can see where the answer came from, and may notice if something was copied.

AI models that write out their reasoning give us a similar chance. We can read the steps and look for warning signs. Chain-of-thought monitorability is a measure of how well that works.

It has limits. The student may leave out the part that matters. If students are punished for writing "I copied this," some will stop writing it and carry on copying. And if a student becomes good enough to do everything in their head, the page may be almost empty.

That last case is close to what people mean by neuralese. The thinking happens in numbers inside the machine, and there is little or no writing to check.

So reading the reasoning is a useful check while it lasts. It works best next to other checks, such as looking at what the AI actually did.

---

## AI literacy notes

1. **Readable reasoning is a clue.** Finding a problem in it is informative. Finding nothing does not prove there is no problem.
2. **What you see may be a summary.** Many products show a shortened or rewritten version of the reasoning, so a user often cannot check the original.
3. **Penalizing bad thoughts can hide them.** Training a model to stop writing suspicious things may teach it to stop writing them down.
4. **Shorter and cheaper can mean less visible.** Cutting reasoning to save cost may also cut what a reviewer can see.
5. **More capable does not mean easier to check.** A model that needs fewer written steps leaves less to read.
6. **"Neuralese" is not a secret language in the chat.** It refers to numbers inside a model. Strange text in a trace is a different issue.

---

## Governance notes

**Core question:** Which of our safety checks depend on reading the model's reasoning, and what would still work if that text became unreadable or disappeared?

**Watch for:**
- Reasoning monitoring listed as a control with no test of how often it catches a planted problem
- A model update that shortens or changes the reasoning, with the monitor left as it was
- Access only to summaries, or summaries that go missing. The UK institute found up to 80% missing on some long tasks
- Training that rewards a model for reasoning that looks good
- A high average score that hides weak results on particular tasks or languages
- A claim that the reasoning is faithful, supported only by evidence that it is monitorable, or the reverse
- Vendors that do not say whether the model can do significant work without writing it down

**Practice:**
- Test the monitor with known bad cases, and record how many it misses
- Repeat the test for every model version and every reasoning setting you use
- Combine reasoning monitoring with checks on actions, tool calls and outputs
- Ask the vendor for its monitorability results, how they were measured and who else checked them
- Keep reasoning logs where the contract allows it, with [privacy](privacy-ai-systems.md) rules, since they can contain personal data
- Decide in advance what you will do if monitorability drops, such as tighter permissions or more human review

**Key accountability owner:** the person responsible for AI safety controls, with whoever approves model changes. A drop in monitorability should be treated as a change in risk.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High** that monitoring written reasoning can catch problems and that it can fail, since several independent groups have shown both. **Medium** on when it can be trusted. Studies disagree on how much a hard task helps, and one OpenAI study found that current levels of training did little harm, while others show harm under stronger or different pressure. Many tests plant a hint and check whether the model mentions it, which is a simplified version of real misbehavior. **Low** on the future. The September 2026 decline is one developer's report on its own model, with a limited outside check, and no developer publishes the full set of measures that a 2026 policy study recommends. Most sources here are preprints, and several come from the companies that build the models.

---

## Related concepts

- [Reasoning Models / Test-Time Compute](reasoning-models.md) — where the written reasoning comes from, and why it may not be faithful
- [Recurrent Depth](recurrent-depth.md) — a design that does more computation without writing it down
- [Scalable Oversight](scalable-oversight.md) — the wider problem of checking systems that outpace their reviewers
- [Reward Hacking](reward-hacking.md) — the behavior this monitoring has caught most clearly
- [Deception (AI Systems)](deception-ai-systems.md) — what a monitor hopes to detect in the reasoning
- [Mechanistic Interpretability](mechanistic-interpretability.md) — looking inside the model when the text is not enough
- [Observability (AI Systems)](observability.md) — the wider practice of making system behavior visible
- [Explainability (XAI)](explainability-xai.md) — explaining a decision to people, which this does not guarantee
- [Recursive Self-Improvement](recursive-self-improvement.md) — where losing this check would matter most
- [Model Card / System Card](model-card-system-card.md) — where developers report monitorability results
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — the fallback when automated monitoring is not enough

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-262 | Korbak, T.; Balesni, M.; Barnes, E.; Bengio, Y. et al. (42 authors, multi-institution) — *Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety* (2025) · [link](https://arxiv.org/abs/2507.11473) | The cross-lab statement that named the opportunity and its fragility. ⚠️ Position paper. |
| SRC-263 | Baker, B.; Huizinga, J.; Gao, L.; Dou, Z. et al. (OpenAI) — *Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation* (2025) · [link](https://arxiv.org/abs/2503.11926) | Monitoring catches cheating well, and strong training against the monitor teaches hiding. ⚠️ Vendor-authored preprint. |
| SRC-584 | Guan, M.Y.; Wang, M.; Carroll, M.; Dou, Z. et al. (OpenAI) — *Monitoring Monitorability* (2025) · [link](https://arxiv.org/abs/2512.18311) | A way to measure it across models, with longer reasoning generally easier to monitor and little harm from current training. ⚠️ Vendor-authored preprint. |
| SRC-585 | Emmons, S.; Jenner, E.; Elson, D.K.; Saurous, R.A. et al. (Google DeepMind and Google) — *When Chain of Thought is Necessary, Language Models Struggle to Evade Monitors* (2025) · [link](https://arxiv.org/abs/2507.05246) | Separates monitorability from faithfulness, and shows that hiding is harder on difficult tasks. ⚠️ Vendor-authored preprint. |
| SRC-586 | Bürger, L.; Komorowski, P.; Weckbecker, M.; Kortukov, E. et al. — *Chain of Thought Monitoring Can Fail Even When CoT Is Necessary* (2026) · [link](https://arxiv.org/abs/2610.18105) | The counterpoint: factors that influenced answers on hard tasks were almost never mentioned. Preprint. |
| SRC-587 | OpenAI — *GPT-6 Astra System Card* (September 3, 2026) · [link](https://deploymentsafety.openai.com/gpt-6-astra) | The reported decrease, its likely cause, and the UK AI Security Institute's findings and limits. ⚠️ Vendor self-report, except the institute's section. |
| SRC-588 | Davies, J.; Bearman, T. (Institute for AI Policy and Strategy) — *Transparency Disclosures for Chain-of-Thought Monitorability* (2026) · [link](https://arxiv.org/abs/2611.13873) | Five measures developers should report, and an audit finding that none reports them all. Preprint, policy paper. |
| SRC-589 | Li, S.; Ma, S.; Hu, X.; Zhong, C.; Liu, T. — *Chain-of-Thought Oversight Requires Separate Evidence for Faithfulness and Monitorability* (NeurIPS 2026, position track) · [link](https://arxiv.org/abs/2611.01620) | Why evidence for one property does not establish the other. |
| SRC-590 | Little, B. — *Length Penalties Make Chain-of-Thought Less Monitorable* (2026) · [link](https://arxiv.org/abs/2607.09786) | The cost of training for brevity. Preprint, two small models. |
| SRC-591 | Baherwani, V.; Goldstein, T.; Panda, A. — *Not All LLM Reasoning is Visible in the Chain-of-Thought* (2026) · [link](https://arxiv.org/abs/2607.22925) | Evidence of useful computation with no readable trace. Preprint, synthetic tasks. |
| SRC-592 | Wang, H.; Balappanawar, I.B.; Zhang, H. — *On the Chain-of-Thought Monitorability of Looped Language Models* (2026) · [link](https://arxiv.org/abs/2610.02741) | A first test of designs that loop internally, with mixed results by task. Preprint. |
| SRC-593 | Schulz, J. — *A Concrete Roadmap towards Safety Cases based on Chain-of-Thought Monitoring* (2025) · [link](https://arxiv.org/abs/2510.19476) | Neuralese and encoded reasoning as two separate threats to monitoring. Preprint. |
| SRC-594 | Andreas, J.; Dragan, A.; Klein, D. — *Translating Neuralese* (ACL 2017) · [link](https://arxiv.org/abs/1704.06960) | The origin of the word, for messages between agents. |
| SRC-595 | Kokotajlo, D.; Alexander, S.; Larsen, T.; Lifland, E.; Dean, R. — *AI 2027* (April 3, 2025) · [link](https://ai-2027.com/) | The source of the sense in common use, reasoning without text. ⚠️ A forecasting scenario, cited for the word and not as evidence. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Measure how often your monitor misses planted problems, and test again whenever the model or its reasoning setting changes. |
| **Organizational** | List the controls that depend on readable reasoning, and fund at least one that does not. |
| **Client-facing** | Helps answer "can we see what the AI is thinking?" honestly: partly, sometimes, and with checks beside it. |
| **LLM-native** | A model's account of its own reasoning is output like any other. Compare it with what the system did. |

---

*Last updated: v1.0 · December 2026*
