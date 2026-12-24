<!--meta
category: Foundations
short: Spending more compute by looping a model's own layers rather than by writing more tokens. It adds capability without extra parameters, and some of the thinking happens where nobody can read it
aliases: [looped transformer, depth-recurrent, latent reasoning, weight-tied layers, recurrent block, thinking without tokens, reasoning with no trace]
tags: [Model Behavior, Safety, Architecture]
established: emerging
-->
[Applied AI Concepts](../README.md) › [Foundations](../glossary/categories.md#foundations) › Recurrent Depth

# Recurrent Depth

> **Term status — Emerging.** Real and in use, but definitions still vary between sources. See the confidence level for what is unsettled.

## One-line essence
An architecture that adds reasoning effort by looping information through the same layers instead of by generating more text. It gives more depth without more parameters, and the added computation leaves no readable trace of its own.

---

## Technical definition

A conventional transformer passes input through a fixed stack of distinct layers once per token. A recurrent-depth model instead **iterates a single weight-tied block**, unrolling it to a chosen depth at inference. Geiping et al. (NeurIPS 2025) state the mechanism directly: the model works by *iterating a recurrent block, thereby unrolling to arbitrary depth at test-time*, and they position it explicitly against the mainstream approach, which scales compute by producing more tokens.

**Two properties follow, and both matter.** Effective depth is decoupled from parameter count, so more computation can be spent without a larger model. And the additional computation happens **in latent space**, not in emitted text.

**The second property is the one with consequences.** The authors note the approach *does not require any specialized training data, can work with small context windows, and can capture types of reasoning that are not easily represented in words.* Their proof of concept was a 3.5-billion-parameter model trained on 800 billion tokens, which improved with additional test-time compute on reasoning tasks.

**This is a different way of buying the same thing.** [Reasoning models](reasoning-models.md) scale test-time compute by generating more tokens, a visible chain of thought. Recurrent depth scales it by iterating internally. Both spend compute at inference to improve answers ([inference](inference.md)); they differ in whether the extra spending leaves an artifact. A model can do both, looping internally while it also writes out a chain of thought.

**And that difference is where the governance weight sits.** The corpus already records that a chain-of-thought trace **can misrepresent** the computation that produced an answer, and that is measured, not hypothetical. Recurrent depth adds a second concern: **the looping itself leaves nothing to read.** If the model also writes out its reasoning, that text can still be monitored, but it may leave out work done inside the loops. If it writes none, oversight that reads the reasoning has nothing to work with. What remains then is the output, and [mechanistic interpretability](mechanistic-interpretability.md), which is a research program rather than an audit tool.

**The first tests show a partial loss.** Wang, Balappanawar and Zhang (2026, preprint) varied the number of loops in two small looped models that write out their reasoning. With more loops, and with the model told to hide a hint it had been given, a monitor reading the text caught less on three of eight tasks. The other five stayed fairly stable. Compared with similar models that do not loop, the looped ones were not consistently harder to monitor. The authors conclude that looping alone does not necessarily reduce [monitorability](chain-of-thought-monitorability.md). They also note that their main test covers one family of models, so larger systems may behave differently.

**Naming is genuinely unsettled.** *Recurrent depth*, *looped transformer*, and *depth-recurrent* all name this mechanism; the popular press mostly uses the second. Independent adoption exists, with Tur et al. (2026) applying *Recurrent-Depth VLA* to vision-language-action models, but the vocabulary has not converged.

---

## Plain-language version

When an AI "thinks harder" today, it usually does it by writing more. It talks itself through the problem, and that written-out reasoning is what you see in a chatbot's thinking box.

Recurrent depth does it differently. Instead of writing more, the model runs the same set of internal layers over and over on the same input, refining its internal state before producing anything. It does this extra thinking by looping rather than by talking.

There are real advantages. You get more thinking without a bigger model, so you are not paying for extra parameters. The model can spend more effort on hard questions and less on easy ones. And it does not need specially prepared training examples of reasoning.

Now the catch, and it is a significant one. The written-out reasoning was never a perfect record of what the model actually did, and research has shown those explanations can be misleading. But it was *something*. It could be read, logged, spot-checked, and argued with.

Looping adds thinking that happens as numbers moving inside the network, and that part cannot be read. A looped model can still write out some of its reasoning, so there may be a page to check. The question is how much of the work it shows.

Early tests give a mixed answer. More looping made some hidden behavior harder to spot in the text on certain tasks, and made little difference on others. If a model writes nothing at all, you are left with judging the answer.

That is not an argument against the technique. It is faster and cheaper, and those are real. It is an argument for knowing which trade you are making, because the more a model works out silently, the less its written reasoning can tell you.

---

## AI literacy notes

1. **Thinking without tokens.** Extra computation happens inside the network, not as text you can read.
2. **Depth is decoupled from size.** It gives more effective computation without more parameters.
3. **It can replace written reasoning or sit beside it.** Both aim to spend more effort on a problem, and one model can use both.
4. **A visible trace can be unfaithful, and looped computation cannot be read at all.** These are different problems, and a model can have both.
5. **Monitoring the written reasoning may still work, but it needs testing.** How much looping weakens it has depended on the task.
6. **If a model writes no reasoning, what remains is output judgment and mechanism**, and mechanistic interpretability is not yet an audit tool.
7. **Three names compete** for one mechanism; expect the literature and the press to disagree.
8. **⚠️ Do not repeat as fact that any specific commercial model uses it.** See the confidence level.

---

## Governance notes

**Core question:** If part of this system's reasoning happens in a form nobody can read, what is our evidence that it reasoned acceptably? And is that evidence anything other than "the answer looked right"?

**Watch for:**
- Oversight processes that assume a readable reasoning trace will exist, or will show all of the work ([reasoning models](reasoning-models.md))
- Trace or chain-of-thought monitoring named as a safety control for a looped system without a test of what it misses
- Vendor architecture claims accepted from press reporting rather than from the vendor's own documentation
- Latent reasoning depth treated as a performance dial with no owner, when it changes both cost and behavior ([inference](inference.md))
- Audit and record-keeping obligations planned around storing reasoning traces that may be partial or missing ([audit trail](audit-trail-ai.md), [compliance](compliance-ai-systems.md))
- Claims that invisible reasoning is *safer* because it cannot be manipulated, which is untested and removes evidence either way
- Evaluation that scores only final answers, where part of the process is unobservable ([evaluation](evaluation.md))

**Practice:**
- **Establish which oversight controls depend on a readable trace, and test each one on this system.** Mark it inapplicable if the model writes no reasoning
- Ask suppliers directly how much reasoning is written out and how much is latent, and treat an unanswered question as a material gap
- Strengthen output-side evidence where process evidence is unavailable, through held-out testing, [verification](verification.md) of consequential outputs, [human checkpoints](human-in-the-loop.md) at irreversibility
- Record reasoning depth or compute budget per request as a governed configuration value with an approver
- Do not accept "no trace" as either a safety benefit or a safety failure without evidence; state it as a **change in what can be observed**
- Track [mechanistic interpretability](mechanistic-interpretability.md) as the only non-behavioral evidence route, while treating it as research rather than assurance

**Key accountability owner:** whoever owns the model-selection decision, because the architecture chosen affects how much reasoning can be read, is rarely stated in procurement, and shapes which oversight controls work for the system's lifetime.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-high on the mechanism, low-medium on adoption, and the naming is the reason this is filed as emerging rather than established.** The architecture, its stated properties and the proof-of-concept scale come from peer-reviewed work at a top venue, and independent use by an unrelated group is verifiable. **What is unsettled is vocabulary and uptake:** three names compete for one mechanism, the term is under two years old, and its public salience comes from a news cycle rather than from documented deployment. It is admitted as a real term on evidence, and labeled `emerging` because the label has not converged. **Low on the effect on oversight:** it rests on one 2026 preprint with small open models. Version 1.0 of this entry said looped models leave nothing to read, which was too strong and is corrected here.

**⚠️ One widely-repeated claim is explicitly not endorsed here.** Numerous secondary sources report that a specific frontier commercial model uses recurrent depth. **The developer has not confirmed it.** The claim traces to press reporting; the model's own launch material and system card do not name the architecture, and a September 2026 publication from that developer discussing the model at length, including its compute allocation and safety restrictions, **contains no mention of recurrent depth, looping, or latent reasoning at all.** That is a checked absence, not an inference from silence. Treat the attribution as journalism until the developer states otherwise.

---

## Related concepts

- [Reasoning Models / Test-Time Compute](reasoning-models.md) — the token-emitting way of buying the same thing, and where trace unfaithfulness was measured
- [Inference](inference.md) — the phase where this compute is spent, and the cost dial it creates
- [Mechanistic Interpretability](mechanistic-interpretability.md) — a way to study the part of the reasoning that is never written down
- [Black Box](black-box.md) — the general problem this architecture deepens
- [Explainability (XAI)](explainability-xai.md) — post-hoc explanation, which now has less to work from
- [Scalable Oversight](scalable-oversight.md) — supervising what you cannot fully inspect
- [Large Language Models (LLMs)](large-language-models.md) — the model family this architecture modifies
- [Evaluation](evaluation.md) — output-side evidence, which carries more weight when process evidence is partial
- [Audit Trail (AI)](audit-trail-ai.md) — what can and cannot be recorded about a decision
- [Frontier AI](frontier-ai.md) — where the reported deployments sit, and where the attribution is unconfirmed
- [Chain-of-Thought Monitorability](chain-of-thought-monitorability.md) — how well written reasoning reveals a problem, and what looping may take away

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-254 | Geiping, J.; McLeish, S.; Jain, N.; Kirchenbauer, J.; Singh, S.; Bartoldson, B.R.; Kailkhura, B.; Bhatele, A.; Goldstein, T. — *Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach* (NeurIPS, 2025) · [link](https://arxiv.org/abs/2502.05171) | The originating formulation and this entry's mechanism: iterating a recurrent block to unroll to arbitrary depth at test time, contrasted explicitly with scaling by producing more tokens. Proof of concept at 3.5B parameters / 800B tokens; no specialized training data required. |
| SRC-258 | Tur, Y.; Naghiyev, J.; Fang, H.; Tsai, W.-C.; Duan, J.; Fox, D.; Krishna, R. — *Recurrent-Depth VLA: Implicit Test-Time Compute Scaling of Vision-Language-Action Models via Latent Iterative Reasoning* (2026) · [link](https://arxiv.org/abs/2602.07845) | Independent use of the term by an unrelated group in a different modality, which is the evidence that this is a term of art rather than one lab's vocabulary. |
| SRC-155 | Snell, C.; Lee, J.; Xu, K.; Kumar, A. (UC Berkeley / Google DeepMind) — *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters* (2024) · [link](https://arxiv.org/abs/2408.03314) | The general finding this architecture is one implementation of: inference-time compute can substitute for parameter scale. |
| SRC-240 | Chen, Y.; Benton, J.; Radhakrishnan, A.; Uesato, J.; Denison, C.; Schulman, J. et al. (Anthropic) — *Reasoning Models Don't Always Say What They Think* (2025) · [link](https://arxiv.org/abs/2505.05410) | The measured unfaithfulness of visible reasoning traces, the known problem that unreadable looped computation adds to. |
| SRC-592 | Wang, H.; Balappanawar, I.B.; Zhang, H. — *On the Chain-of-Thought Monitorability of Looped Language Models* (2026) · [link](https://arxiv.org/abs/2610.02741) | The first test of whether looping weakens monitoring of written reasoning: losses on three of eight tasks under stress, and no consistent gap with models that do not loop. Preprint. |
| SRC-253 | OpenAI — *Research acceleration: The view inside OpenAI* (September 6, 2026) · [link](https://openai.com/index/research-acceleration-view-inside-openai/) | Cited for a **checked absence**: this publication discusses the model in question at length, including compute allocation and safety restrictions, and never names recurrent depth, looping or latent reasoning, which supports the entry's refusal to repeat the press attribution. ⚠️ Vendor-authored and self-reported; live URL is behind a bot challenge, archived copy used. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Establish which oversight controls assume a readable trace and test them on this system. Ask suppliers how much reasoning is written out, and treat no answer as a material gap. |
| **Organizational** | How much of a model's reasoning can be read is largely settled at procurement, rarely stated, and shapes which controls work for the system's lifetime. |
| **Client-facing** | Explains why some systems show only part of their working, without overclaiming that either kind is safer. |
| **LLM-native** | It adds thinking by looping, and may also write some of it out. The written part can be unfaithful, and the looped part cannot be read. |

---

*Last updated: v1.1 · December 2026*
