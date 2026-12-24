<!--meta
category: Foundations
short: Running a trained model to produce an output. It is the phase that carries almost all of a system's lifetime cost, latency and governance surface, and the one most often left out of AI budgets
aliases: [model inference, serving, running the model, prediction, inference time, test-time, deployment cost, why is the API bill so high, prompt caching, prefix caching, KV cache, speculative decoding, speculative sampling]
tags: [AI Literacy, Architecture]
established: established
-->
[Applied AI Concepts](../README.md) › [Foundations](../glossary/categories.md#foundations) › Inference

# Inference

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
The process of running a trained AI model to generate outputs, as distinct from training. Most production AI use is inference.

---

## Technical definition

Inference is the execution phase: a trained model's parameters are held fixed and used to compute an output for a given input. It is the counterpart to training, where the parameters themselves change. **Everything a deployed model does for a user is inference.**

**The economics are the reverse of the intuition most people carry.** Training is a large, bounded, one-time expense. Inference is a small per-request expense repeated indefinitely, and for any system with real usage it dominates the total. Hoffmann et al. (2022) made the direction of this trade explicit at the design stage: because a model is trained once and served many times, it can be rational to train a smaller model on far more data than compute-optimality alone suggests, specifically to lower the inference cost that follows ([small language models](small-language-models.md)).

**For generative models, inference is sequential and that shapes everything downstream.** Output is produced one token at a time, each conditioned on all preceding ones. Latency therefore scales with output length rather than being fixed per request, and the intermediate state (the KV cache) grows with the conversation. Kwon et al. (SOSP 2023) showed that memory management of that cache was the binding constraint on serving throughput. Their PagedAttention scheme, borrowing virtual-memory paging from operating systems, improved throughput 2–4× at equal latency. **The relevant point for a non-specialist is that "how many users can we serve" was answered by memory layout, not by model quality.**

**Reading the prompt and writing the answer are two different jobs.** A textbook account divides inference into two phases (Xiao & Zhu, 2025). In prefilling, the whole input is processed at once, in parallel, to build the model's working state for it (the KV cache). In decoding, the answer is generated one token at a time from that state, and each new token has to look back over everything stored so far. The book classifies prefilling as limited by computation and decoding as limited by memory access, and notes that decoding is usually the more expensive of the two. A long prompt and a long answer therefore cost time in different ways: the input is read in parallel, while every output token waits for the one before it.

**Prompt caching reuses work the model has already done.** When a new request starts with the same text as an earlier one, the provider can reload the stored working state for that part and process only what is new. The reply starts sooner, providers usually charge less for the reused part, and the answer is computed as it would have been without the cache. The match has to run from the first word, so one change near the beginning loses everything after it. Stable material such as instructions and reference documents therefore belongs at the start, with the user's question at the end.

**A shared cache can reveal what other people sent.** A cached prompt gets a faster reply, so anyone who can measure the delay can test whether a given text was sent recently. Gu et al. (ICML 2025) checked 17 providers in September and October 2024. They found caching at eight, and at seven of those the cache was shared among all customers. At least five providers made changes after being told. In December 2026 the documentation of both Anthropic and OpenAI said that caches are not shared between organizations. The authors tried to reconstruct whole prompts this way and could not, though they do not rule it out. The boundary to ask about is who shares a cache with you, and an intermediary can move it ([AI gateway](ai-gateway.md)).

**Speculative decoding makes a large model faster by letting a small one guess ahead.** The small model drafts several tokens and the large model checks them together, which takes about as long as producing one. Correct guesses are kept, and the first wrong one is replaced by the large model's own choice. In its strict form this leaves the large model's output probabilities unchanged, and Leviathan et al. (ICML 2023) measured answers two to three times faster. The cost is extra computation, because rejected guesses are thrown away, so it helps only where there is computing capacity to spare. The same paper describes a looser setting that accepts near misses for more speed, and there the guarantee weakens.

**Inference is not deterministic by default, and often not deterministic even when asked to be.** Sampling introduces variation by design ([temperature](temperature-llms.md)), but He (2025) shows that identical requests can produce different outputs even at temperature zero, because batching and kernel non-determinism make a result depend on what *other* requests happened to be processed alongside it. **Reproducibility is a property of the serving stack, not only of the model or its settings** ([determinism vs probabilism](determinism-vs-probabilism.md)).

**Compute spent at inference now buys capability, which changes the trade.** Snell et al. (2024) found that allocating additional test-time compute can outperform scaling model parameters for some problems, which is the basis of [reasoning models](reasoning-models.md). Cost per request stops being a fixed property of the model and becomes a dial someone chooses, usually without a policy governing it.

---

## Plain-language version

There are two very different things people mean by "running AI." Training is building the model, which is enormously expensive and done rarely. Inference is *using* it: you send a question, it computes an answer. Every time anyone uses the system, that is inference.

Most of the public conversation is about training costs. Most of the actual bill is inference, because it happens every time, forever. A model is trained once and used millions of times, so a design that is slightly cheaper to run beats one that was slightly cheaper to build, almost always.

Text models produce their answers one piece at a time, each piece depending on everything written before it. That is why a long answer takes longer than a short one, and why speed is about output length rather than question difficulty. It also means the system is holding a growing pile of working memory for every conversation in progress, and managing that memory well, rather than having a better model, is often what determines how many people you can serve at once.

Providers use two shortcuts to make this faster. One is remembering: if many requests begin with the same long instructions, the system keeps its notes on that part and starts from there. The other is having a quick assistant draft the next few words, which the expert then approves or corrects.

Remembering has a side effect. If the notes are shared between customers, a surprisingly fast reply can tell you that somebody else recently sent the same text. Large providers now say they keep each organization's notes apart.

Two things surprise people. First, the same question can produce different answers even with the randomness setting turned off, because the answer can depend on what other requests were being processed at the same moment. Reproducibility is a property of the plumbing, not just the settings. Second, you can now spend more computing time per question to get a better answer. That makes cost per answer a choice somebody makes, which means it is a decision that ought to have an owner.

---

## AI literacy notes

1. **Training is the one-time cost; inference is the forever cost.** For any system with real usage, inference dominates the total.
2. **This inverts model selection.** A smaller model that is cheaper to serve often beats a larger one that scored better, once lifetime cost is counted.
3. **Latency scales with output length**, not with question difficulty, which is why streaming exists and why verbose prompting is expensive twice over. The prompt is read in parallel; the answer is written one token at a time.
4. **Throughput is a memory-management problem** as much as a model problem; serving capacity is an infrastructure decision.
5. **Temperature zero does not guarantee identical outputs.** Batching effects in the serving stack can change results between otherwise identical requests.
6. **Reproducibility must be established at the stack level** if anything depends on it, as in audit, regression testing and regulated decisions.
7. **Spending more compute per request can raise quality**, so cost per answer is now a dial rather than a constant, and dials need owners.
8. **Every inference call is where the governance surface actually is**, including the logging, the [prompt injection](prompt-injection.md) exposure, and the data leaving the boundary. Training-time controls do not cover it.
9. **A faster reply can carry information.** Response time can show that the same text was processed recently, which matters when the cache is shared with strangers.
10. **Faster does not have to mean worse.** Prompt caching and strict speculative decoding speed up the same model. Switching to a smaller model is a different choice, and it can change the answers.

---

## Governance notes

**Core question:** Who owns the per-request cost and latency of this system, and where is the decision recorded that set them at their current level?

**Watch for:**
- A budget built around a training or licensing figure with no lifetime inference projection
- Cost per request drifting upward as prompts, [context](context-ai-systems.md) and reasoning depth grow, with no ceiling and no review
- Reproducibility assumed from a temperature setting rather than verified against the serving stack
- Regression tests or audits that rely on identical outputs from identical inputs without that having been established
- Model choice made on benchmark scores alone, with serving cost treated as an afterthought ([AI benchmarking](ai-benchmarking.md))
- No per-request logging, so the only record of what the system did is the user's own screen ([audit trail](audit-trail-ai.md))
- Unbounded retries or agent loops, where a failure mode is expensive rather than merely wrong ([multi-agent systems](multi-agent-systems.md))
- A provider or intermediary that cannot say who shares a prompt cache with you, or how long cached state is kept
- A speed improvement announced without saying whether the model's outputs stay the same
- Sensitive data crossing a boundary at inference time that training-time governance never examined ([privacy](privacy-ai-systems.md))

**Practice:**
- **Project lifetime inference cost before selecting a model**, not after, and re-project when prompt or reasoning depth changes
- Set and monitor ceilings on tokens, retries and reasoning depth per request; treat raising one as a change with an approver
- **Verify reproducibility empirically** if anything downstream depends on it, rather than inferring it from settings
- Log inputs, outputs and configuration per call, including model version ([model version and update](model-version-update.md))
- Measure latency at the percentile users experience, not the mean, and against output length
- Evaluate candidate models on cost-at-quality rather than quality alone ([evaluation](evaluation.md))
- Ask each provider how prompt caches are separated (by user, workspace or organization) and when they expire, and record the answer
- Put stable text first and variable text last, and track how much of each prompt is served from the cache
- Treat the inference boundary as the primary data-governance perimeter, because it is where content actually leaves

**Key accountability owner:** whoever owns the serving budget, because per-request cost, latency and retry policy are all set there, and each is a quality and governance decision arriving disguised as an infrastructure one.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High.** The training/inference distinction is textbook, and the specific claims here (the serving-throughput result, the non-determinism finding, the test-time compute trade, the inference-aware training argument) each come from a named peer-reviewed or lab-published source. The two-phase account of prefilling and decoding comes from a self-published textbook and is cited as explanation of a widely described mechanism, not as a finding. **Where confidence drops is on numbers rather than mechanisms:** the ratio of lifetime inference cost to training cost is highly system-specific, providers publish little, and this entry deliberately states the direction of the trade rather than a multiple. Serving-stack behavior also moves quickly. The specific memory-management result is from 2023 and the field has not stood still, so treat particular throughput figures as dated while the underlying constraint remains. **The non-determinism point is the one most often disputed in practice** and is the most worth verifying in your own stack rather than accepting from any source, including this one.

**High on how caching and speculative decoding work, lower on today's exposure.** Both rest on peer-reviewed papers. The audit of shared caches dates from late 2024 and several providers have changed since. The statements about current separation come from the providers' own documentation and were not tested independently here. The speed figure for speculative decoding comes from one older model, and results vary with the task and the hardware.

---

## Related concepts

- [Pre-training](pre-training.md) — the phase this one is defined against
- [Fine-tuning](fine-tuning.md) — the other way parameters change, also not inference
- [Reasoning Models](reasoning-models.md) — where additional inference compute is spent deliberately
- [Temperature (LLMs)](temperature-llms.md) — the sampling control applied at this phase
- [Determinism vs Probabilism](determinism-vs-probabilism.md) — why identical inputs need not give identical outputs
- [Small Language Models (SLMs)](small-language-models.md) — the argument that serving cost should drive model choice
- [Local LLMs](local-llms.md) — moving this phase inside your own boundary
- [Scalability (AI Systems)](scalability-ai-systems.md) — what happens to all of this under load
- [Context Window](context-window.md) — the working state whose size drives cost and latency
- [Tokenization](tokenization.md) — the unit both cost and latency are counted in
- [AI Gateway](ai-gateway.md) — where requests are routed between models, and where cache separation can be lost
- [Data Leakage (AI Systems)](data-leakage-ai-systems.md) — the wider family that cache timing belongs to

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-247 | Kwon, W.; Li, Z.; Zhuang, S.; Sheng, Y.; Zheng, L.; Yu, C.H.; Gonzalez, J.E.; Zhang, H.; Stoica, I. (UC Berkeley et al.) — *Efficient Memory Management for Large Language Model Serving with PagedAttention* (SOSP, 2023) · [link](https://arxiv.org/abs/2309.06180) | Establishes KV-cache memory management as the binding constraint on serving throughput; 2–4× throughput improvement at equal latency, showing capacity as an infrastructure rather than a model property. |
| SRC-145 | He, Horace (Thinking Machines Lab) — *Defeating Nondeterminism in LLM Inference* (2025) · [link](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/) | Identifies batch-dependent kernel non-determinism as a cause of varying output at temperature zero, the basis for treating reproducibility as a serving-stack property. |
| SRC-155 | Snell, C.; Lee, J.; Xu, K.; Kumar, A. (UC Berkeley / Google DeepMind) — *Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters* (2024) · [link](https://arxiv.org/abs/2408.03314) | Evidence that inference-time compute can substitute for parameter scale, making cost per request a deliberate quality dial. |
| SRC-228 | Hoffmann, J.; Borgeaud, S.; Mensch, A.; Buchatskaya, E.; Cai, T.; Rutherford, E.; Sifre, L. et al. (DeepMind) — *Training Compute-Optimal Large Language Models* (2022) · [link](https://arxiv.org/abs/2203.15556) | The compute-allocation frame behind the inference-aware design argument: a model trained once and served many times justifies trading training cost for lower serving cost. |
| SRC-464 | Xiao, Tong; Zhu, Jingbo (NLP Lab, Northeastern University & NiuTrans Research) — *Foundations of Large Language Models* (textbook, arXiv 2501.09223, v4, 2025–2026) · [link](https://arxiv.org/abs/2501.09223) | Textbook account of the two phases of inference: prefilling processes the input in parallel and is compute-bound; decoding generates tokens one at a time from the KV cache, is memory-bound and usually costs more. Cited for explanation, not as a primary finding. |
| SRC-142 | Zhao, W.X.; Zhou, K.; Li, J. et al. (Renmin University of China + multi-institution) — *A Survey of Large Language Models* (2023) · [link](https://arxiv.org/abs/2303.18223) | Survey treatment of the training/inference division and autoregressive decoding as the source of sequential latency. |
| SRC-647 | Gu, C.; Li, X. L.; Kuditipudi, R.; Liang, P.; Hashimoto, T. (Stanford University) — *Auditing Prompt Caching in Language Model APIs* (ICML, 2025) · [link](https://proceedings.mlr.press/v267/gu25b.html) | How prompt caching works, and an audit that found caches shared among all customers at seven of 17 providers. ⚠️ Tested in September and October 2024. At least five providers changed afterwards. |
| SRC-648 | Leviathan, Y.; Kalman, M.; Matias, Y. (Google Research) — *Fast Inference from Transformers via Speculative Decoding* (ICML, 2023) · [link](https://proceedings.mlr.press/v202/leviathan23a.html) | The method, its guarantee that output probabilities stay the same, the measured speedup, and its cost in extra computation. ⚠️ Speed measured on one model, T5-XXL. |
| SRC-649 | Anthropic — *Prompt caching* (Claude Platform documentation, read December 2026) · [link](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | States that organizations never share caches. ⚠️ Vendor documentation, cited only for the stated policy. |
| SRC-650 | OpenAI — *Prompt caching* (API documentation, read December 2026) · [link](https://developers.openai.com/api/docs/guides/prompt-caching) | States that caches are not shared across organizations. ⚠️ Vendor documentation, cited only for the stated policy. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Project lifetime serving cost before choosing a model, cap tokens and retries per request, and verify reproducibility against your stack rather than assuming it from a temperature setting. |
| **Organizational** | The recurring bill and the governance perimeter both live here, not in training. A per-request cost with no owner is a budget line that grows on its own. |
| **Client-facing** | Explains why response time tracks answer length, why costs scale with use rather than with purchase, and why "the same question twice" can differ. |
| **LLM-native** | Training is bounded and one-time; inference is unbounded and forever. Compute spent at this phase now buys capability, which makes cost per answer a decision rather than a constant. |

---

*Last updated: v1.2 · December 2026*
