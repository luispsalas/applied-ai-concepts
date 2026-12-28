<!--meta
category: Knowledge & Memory
short: How an AI remembers, covering what it keeps in a conversation, what carries over to future sessions, and what it reuses as learned skill
aliases: [does it remember me, conversation history, persistence, session memory, long-term memory, agent memory, cross-session memory, what does the agent remember]
tags: [Architecture, Privacy]
established: established
-->
[Applied AI Concepts](../README.md) › [Knowledge & Memory](../glossary/categories.md#knowledge--memory) › Memory (AI Systems)

# Memory (AI Systems)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
How an AI remembers things, including what it keeps during a conversation, what carries over to future sessions, and what it can reuse as a learned skill.

---

## Technical definition

Mechanisms by which an AI system retains and reuses information beyond a single model call. The survey literature distinguishes in-trial memory (within a task or session, which is the context window) from cross-trial memory (persisting across sessions), and analyzes memory by its sources, forms, and operations, meaning what is stored, in what representation, and how it is written, read, and forgotten (Zhang et al.).

In practice this spans in-context/session memory, persistent memory (files, databases, learned preferences), and externalized state (file-system-as-memory patterns). Memory failure is a leading cause of enterprise agent failure (systems that don't retain learning repeat their errors), and unmanaged memory growth also degrades retrieval precision without a management layer. Distinct from a knowledge base (curated reference content): memory is accumulated operational state.

**Keeping the raw history and searching it plainly is a strong baseline.** Bao et al. (2026, preprint) compared a deliberately simple design against memory systems that rewrite, summarize, organize or update what they store. The simple design keeps the conversation as it happened and retrieves passages from it with ordinary search and reranking. Across four long-conversation benchmarks it ranked first in six of seven benchmark and model settings, ahead of the strongest complex system by 0.13 to 5.53 points. The authors' explanation is coverage. Rewritten stores lose details, and the links between facts that an answer has to be derived from, and even full access to a rewritten store left a gap against the raw evidence. They also name the trade-off. Raw history raises storage and privacy concerns, so the design that answers best here is also the one that retains the most.

**A test that shows memory helping may be measuring a defect.** Son et al. (2026, preprint, accepted as a workshop poster at NeurIPS 2026, with authors from UCLA, the University of Wisconsin and HCLTech America) tested a persistent memory tier in a multi-agent system. Measured correctly, it used extra working memory and produced no detectable change in accuracy. Getting there took four corrections, and three of them had each produced an apparent benefit. The memory component wrote records that nothing ever read. A re-run of the benchmark retrieved the system's own answers from the earlier run. The memory-off arm differed in more than memory, and one parsing step fixed in only one arm produced a 37-point apparent win on its own. And the run-to-run noise was larger than every effect the team had been prepared to report. The authors argue the null result is expected. Benchmarks that score each question on its own give memory nothing useful to recall, so memory has to be tested on tasks where earlier sessions matter.

---

## Plain-language version

Memory is what the AI keeps: what it holds during one conversation, what carries over to the next, and what it learns about how you work. Without memory it starts from zero every time; with it, corrections compound into something useful, but errors and sensitive data can compound the same way.

---

## AI literacy notes

1. **The context window is not memory.** In-session recall is ephemeral and degrades as the window fills (context rot). Anything that must survive the session needs an explicit persistence mechanism.
2. **Persistent memory is where privacy risk concentrates.** What is remembered, for how long, and who can see it are governance questions, not implementation details.
3. **Memory compounds errors as easily as learning.** A wrong "lesson" persists until corrected. Externalized memory (files, logs, state documents) is inspectable and auditable; hidden memory is neither.

---

## Governance notes

**Core question:** What is this system allowed to remember? And who can inspect or erase it?

**Watch for:**
- Sensitive data persisting in memory beyond its lawful or intended lifetime
- Wrong "learnings" compounding across sessions
- Memory stores that sit outside the audit trail
- A memory feature justified by a test with and without it, with no evidence that the memory was actually read during the test, or tested only on benchmarks that score each question on its own

**Practice:**
- Define retention and erasure rules per memory type
- Keep persistent memory in inspectable, versioned stores
- **Compare any memory design against keeping the raw history with plain retrieval**, and weigh what the raw store retains against the retention and erasure rules
- Before trusting a memory test, confirm that the component ran (count its reads), that runs did not share stored records, and that the two arms differ in memory alone

**Key accountability owner:** the system owner, with privacy officer sign-off.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium.** Rapidly evolving architecture area; a reference survey (Zhang et al. 2024) is consolidating the space (in-trial vs cross-trial; sources/forms/operations), but patterns are far from standardized. **The findings added in v1.1 are preprints from academic teams.** The raw-history result covers offline conversation benchmarks only, as its authors state. The ablation study covers one system built by one team, and its four conditions are offered as general aims, not measured frequencies.

---

## Related concepts

- [Context Engineering](context-engineering.md) — deciding what enters the window each turn is memory management in practice
- [Knowledge Base](knowledge-base.md) — the sibling store: curated reference content vs accumulated operational state
- [Persistent Synthesis](persistent-synthesis.md) — the discipline of making cross-session memory compound instead of accumulate
- [Audit Trail (AI)](audit-trail-ai.md) — memory stores belong inside the auditable record, not outside it
- [Retrieval-Augmented Generation (RAG)](rag.md) — retrieval quality degrades as unmanaged memory grows
- [AI Companions](ai-companions.md) — systems that use memory to sustain a personal relationship

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-137 | Zhang, Z. et al. — *A Survey on the Memory Mechanism of Large Language Model based Agents* (arXiv, 2024; preprint) · [link](https://arxiv.org/abs/2404.13501) | Reference survey: in-trial vs cross-trial memory; memory sources, forms, and operations; evaluation methods. |
| SRC-050 | Xu, X. et al. — *Everything is Context: Agentic File System Abstraction for Context Engineering* (CSIRO/ArcBlock, 2025) · [link](https://arxiv.org/abs/2512.05470) | Externalized file-system state as agent memory. |
| SRC-079 | Plumb, T. — *Enterprise AI Agents Keep Failing Because They Forget What They Learned* (VentureBeat, 2026) · [link](https://venturebeat.com/orchestration/enterprise-ai-agents-keep-failing-because-they-forget-what-they-learned) | Memory loss as a leading enterprise agent failure mode. |
| SRC-519 | Bao, Z.; Zhang, S.; Zhang, H.; Lou, S.; Wen, M.; Luo, M. — *Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought* (arXiv 2610.30755, 2026, preprint) · [link](https://arxiv.org/abs/2610.30755) | Raw-history retrieval with reranking ranks first in six of seven benchmark and model settings across LoCoMo, LongMemEval, MEME and MemoryAgentBench, by 0.13 to 5.53 points; transformed stores lose evidence even with full access; storage and privacy trade-off stated. |
| SRC-520 | Son, H.; Han, K.; Koh, J.; Dai, X.; Xu, W.; Cheng, G. — *Persistent Memory in Multi-Agent LLM Inference: What It Costs, What It Buys, and When You Can Tell* (arXiv 2610.07782, 2026, preprint; NeurIPS 2026 ML for Systems workshop poster) · [link](https://arxiv.org/abs/2610.07782) | A persistent memory tier adds peak cache and no detectable accuracy change once four measurement defects are corrected (component never read, runs contaminating each other, arms differing in more than memory, effects below run-to-run noise); conditions for a valid memory ablation. |
| SRC-064 | Alexander, E.P. — *Your RAG Gets Confidently Wrong as Memory Grows* (Towards Data Science, 2026) · [link](https://towardsdatascience.com/your-rag-gets-confidently-wrong-as-memory-grows-i-built-the-memory-layer-that-stops-it/) | Unmanaged memory growth degrades accuracy; the case for a memory-management layer. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Memory architecture (session vs persistent vs externalized) and retention/erasure rules are design decisions with governance consequences. |
| **Organizational** | Where AI privacy exposure concentrates: what systems remember about people and processes must be inventoried and owned. |
| **Client-facing** | Answers "what does it remember about me?", and whether that memory can be inspected and erased. |
| **LLM-native** | The difference between a tool and a collaborator: memory is what lets corrections compound, for better and worse. |

---

*Last updated: v1.1 · December 2026*
