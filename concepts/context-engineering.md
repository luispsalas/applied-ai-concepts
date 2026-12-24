<!--meta
category: Interaction & Design
short: Designing what an AI model receives is as important as the model itself
aliases: [context design, what to put in the prompt, context management, assembling context, beyond prompt engineering, Context Framing, how information is presented to the model]
tags: [Prompting, Architecture]
established: established
-->
[Applied AI Concepts](../README.md) › [Interaction & Design](../glossary/categories.md#interaction--design) › Context Engineering

# Context Engineering

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Designing what an AI model receives is as important as the model itself.

---

## Technical definition

Context engineering is the discipline of constructing, structuring, and managing the inputs provided to a language model to maximize the relevance, accuracy, and usefulness of its outputs. It encompasses system prompt authoring, retrieval strategy, memory architecture, information sequencing across multi-turn interactions, and the deliberate exclusion of irrelevant content.

Where prompt engineering focuses on the form of individual instructions, context engineering addresses the full information environment the model operates within, including what is present, what is absent, and in what order things appear.

**Studies support the main idea, and they also set limits on it.**

- **Order matters.** In peer-reviewed tests, models used information best at the beginning or end of a long input and noticeably worse in the middle ([context rot](context-rot.md)).
- **Irrelevant material can do harm.** A peer-reviewed study of question answering found that adding retrieved passages can lower accuracy when the passages are not relevant.
- **Less can be better.** In a Microsoft test of an expense-processing agent, keeping the whole history completed 71% of tasks. Keeping only recent steps with a summary completed about 92% and used far fewer tokens. It is a vendor's preprint about one kind of task.
- **The model still matters, sometimes more.** One preprint ran 9,649 experiments on database queries. The gap between stronger and weaker models was 21 percentage points, larger than the average effect of how the context was formatted or delivered.

**In an organization, context engineering becomes a question of where knowledge lives.** Some tasks come with their context in one place. A change to a software project can draw on the whole codebase, and for code kept in a central repository, as Anthropic's analysis of business API use puts it, *"access to this information is in principle straightforward."* Other tasks need information spread across systems and people, and some of it never written down at all ([tacit knowledge](tacit-knowledge.md)). The same analysis found that more complex tasks came with more supplied context, at strongly diminishing returns, and concluded that deploying AI for complex tasks *"might be constrained more by access to information than on underlying model capabilities."* It is a vendor's reading of its own traffic, built on proxies and hedged. It still moves the question from the prompt to the organization: whether the information a task needs can be gathered at all.

---

## Plain-language version

An AI model can only work with what you give it. Context engineering is the skill of giving it the right information, in the right form, at the right time.

It shifts the question from *"what should I ask?"* to *"what does the model need to know to help me well?"*, and that shift changes everything about how you design AI workflows.

Think of it like briefing a consultant before a meeting. The more precisely you describe the situation, the constraints, and the decision at hand, the more useful their input will be. Context engineering is the practice of building that brief systematically.

---

## AI literacy notes

Context engineering shifts the primary leverage point from the model to the operator. A well-designed context can make up for some model limitations, though not all of them, and a poorly designed one can degrade even a capable model's outputs.

This has two practical implications:

1. **For individuals:** The skill gap between casual AI use and effective AI use is largely a context gap, not a prompt-writing gap.
2. **For organizations:** Deploying AI effectively requires defining what information the system should have access to, in what form, and with what constraints, before thinking about which model to use.

Context engineering is also where governance enters. Decisions about what context an AI system receives, and what it cannot access, are governance decisions with real consequences.

---

## Governance notes

**Core question:** Who controls what information the model receives? And is that control documented?

**Watch for:**
- Context treated as disposable: not logged, not versioned, and therefore not auditable. If you cannot reconstruct what context the model received, you cannot investigate or explain its outputs.
- Sensitive or restricted data entering the context window without access controls. Context construction decisions are data access decisions.
- Deployment planned around model choice while the information the task needs is scattered across systems or held by people, and nobody has checked whether it can be gathered ([value realization](value-realization-ai.md)).
- Context decay: injected information (system prompts, knowledge base entries, policy documents) going stale without detection, presenting outdated content with the same authority as current information.

**Practice:**
- Test changes to context the way you would test a change of model: same tasks, before and after, including a version with less material.
- Log what context was injected per session or request. This is the minimum required for output auditability.
- Before deployment, map where the context a task needs actually lives (systems, documents, people) and how the system will reach it.
- Treat context construction as a governed data access decision: who or what can inject information into the context window should be defined and controlled, not assumed.

**Key accountability owner:** Context owner, the role responsible for defining what information the model is given access to, in what form, and under what access controls.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-High.** The term spread among practitioners in mid-2025, and an academic survey used it within weeks. That order and relevance of context affect results is supported by peer-reviewed studies, although those studies do not use the term. The size of the benefit depends on the task and the model, and the newest comparisons are preprints. The definition itself still comes mostly from practitioners. The organizational claim, that access to information can limit complex deployments, rests on one vendor's hedged analysis of its own traffic and has not been measured independently.

---

## Related concepts

- [Prompt Engineering](prompt-engineering.md) — operates within context; context engineering sets the environment prompt engineering works in
- [Harness Paradigm](harness-paradigm.md) — the harness is the primary mechanism for managing context at the system level
- [Persistent Synthesis](persistent-synthesis.md) — a wiki is itself an exercise in context engineering: structured knowledge as reusable input
- [Retrieval-Augmented Generation (RAG)](rag.md) — a technical pattern for dynamic context injection
- [System Prompt](system-prompt.md) — the baseline layer of engineered context in any deployed model
- [Context Window](context-window.md) — the physical constraint context engineering must work within

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-011 | Karpathy, Andrej — *"Context engineering is the delicate art and science..."* (X post, 2025) · [link](https://x.com/karpathy/status/1937902205765607626) | Canonical definition: "context engineering is the delicate art and science of filling the context window with just the right information for the next step." Draws the key distinction from prompt engineering, in which prompts are short task descriptions and context engineering is the full information environment designed for production systems. |
| SRC-149 | Liu, N.F. et al. — *Lost in the Middle: How Language Models Use Long Contexts* (TACL, 2023) · [link](https://arxiv.org/abs/2307.03172) | Peer-reviewed evidence that the position of information in a long input changes how well a model uses it. |
| SRC-066 | Yoran, O. et al. — *Making Retrieval-Augmented Language Models Robust to Irrelevant Context* (ICLR, 2024) · [link](https://arxiv.org/abs/2310.01558) | Peer-reviewed analysis of when retrieved passages reduce accuracy, across five question-answering benchmarks. |
| SRC-666 | Mei, L.; Yao, J.; Ge, Y. et al. — *A Survey of Context Engineering for Large Language Models* (preprint, July 2025) · [link](https://arxiv.org/abs/2507.13334) | Academic use of the term and a map of its parts, drawn from more than 1,400 papers. ⚠️ Preprint. Abstract and definition read. |
| SRC-667 | McMillan, D. — *Structured Context Engineering for File-Native Agentic Systems* (preprint, 2026) · [link](https://arxiv.org/abs/2602.05447) | A counterweight: across 11 models, the choice of model mattered more than the format or delivery of context. ⚠️ Single-author preprint on database queries only. |
| SRC-668 | Lodha, A.; Pahlavikhah Varnosfaderani, M.; Chakraborty, A.; Mithal, A. (Microsoft) — *Less Context, Better Agents: Efficient Context Engineering for Long-Horizon Tool-Using LLM Agents* (preprint, 2026) · [link](https://arxiv.org/abs/2606.10209) | Trimming and summarizing history beat keeping all of it. ⚠️ Vendor-authored, on the vendor's own product and one type of task. |
| SRC-012 | LangChain — *Context Engineering for Agents* (blog, 2025) · [link](https://blog.langchain.com/context-engineering-for-agents/) | Practitioner framework for context engineering in agentic systems; dynamic context construction at runtime; distinction from prompt engineering at the system design level. |
| SRC-007 | Karpathy, Andrej — *LLM Wiki* (gist, April 2026) · [link](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Synthesis philosophy informing the wiki-as-context-architecture framing; context as a compounding artifact. |
| SRC-433 | Appel, R.; McCrory, P.; Tamkin, A. et al. (Anthropic) — *Anthropic Economic Index report: Uneven geographic and enterprise AI adoption* (2025) · [link](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report) | Organizational evidence that context availability, more than model capability, may limit complex deployments; the contrast between a central code repository and scattered business information. ⚠️ Vendor-authored analysis of its own API traffic, through proxies and hedged. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Core design discipline for any AI system or workflow. Informs system prompt design, memory strategy, retrieval architecture, and harness configuration. |
| **Organizational** | The primary skill gap between "using AI tools" and "deploying AI effectively." Understanding context engineering reframes AI adoption from a tool problem to an information design problem. |
| **Client-facing** | Explains why two people using the same AI tool get very different results, and what can be done about it. |
| **LLM-native** | Foundation concept. Every other concept in this wiki is downstream of context quality. |

---

*Last updated: v1.3 · December 2026*
