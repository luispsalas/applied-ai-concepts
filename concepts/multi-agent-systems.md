<!--meta
category: System Architecture
short: Multiple AI agents with different roles working together on a task, with coordination and division of labor instead of one model doing everything
aliases: [agent swarm, multiple agents, agent teams, agent collaboration, agent handoff]
tags: [Agents, Architecture]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Multi-Agent Systems

# Multi-Agent Systems

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Multiple AI agents, often with different roles or specializations, working together on a task, with coordination and division of labor instead of one model doing everything.

---

## Technical definition

An architecture in which several LLM-based agents, each with its own profile, tools, and objective, collaborate to complete a task that is decomposed across them rather than handled by a single agent. Surveys of LLM-based multi-agent (LLM-MA) systems characterize them along four axes: the **environment** the agents operate or simulate in, **agent profiling** (the role each agent is given), **communication** (how agents exchange information, whether cooperative, debate, or competitive, and whether layered, decentralized, or centralized), and **capability acquisition** (how agents improve from feedback or memory).

The most common production pattern is **orchestrator–workers**: a central model dynamically decomposes a task, delegates sub-tasks to worker models, and synthesizes their results. This is distinct from a fixed workflow, where the decomposition is written by a developer in advance rather than decided at runtime. Other vendors document the same shape under their own names: OpenAI's *manager pattern*, in which a central model orchestrates specialized agents through tool calls, and Google's *Coordinator* pattern.

Multi-agent is a design choice with a cost, not a default upgrade. The decision framework in practice: use multiple agents when a task has genuinely separable sub-problems, requires distinct tool sets or permissions per role, or benefits from an adversarial arrangement (one agent generating, another critiquing). Keep a single agent when the coordination overhead (extra latency, token cost, and failure surface) exceeds the benefit of specialization. Vendor guidance agrees on the default: OpenAI's is *"to maximize a single agent's capabilities first"*, and Microsoft's adds multiple agents only when a single agent cannot reliably handle a task because of prompt complexity, tool overload or security requirements.

**Which models go in the system is itself a design choice, and where it has been measured rather than assumed, more is not better.** A study of model-pool selection across 23 models (six architecture families, 2B to 1.6T parameters) on three science-reasoning benchmarks tested eight ways of choosing the pool (by size, by architectural family, by an LLM's recommendation, by measured accuracy, by correct-answer diversity, by error diversity, and by two accuracy-weighted combinations) across a routing system and two answer-combining systems (majority vote and an LLM judge). Its result: *"more models nearly always decreases performance"*, and most deliberate groupings scored below the best single model in the pool and often below a randomly chosen set. Grouping models from one family did best, though in most cases that meant *"the least detriment to performance rather than a large improvement"*. The same study found that domain-specialized models did not outperform the generalist they were fine-tuned from, even in their own specialty, so a pool cannot be assembled from model cards alone. Two caveats bound the result: the degradation is specific to **heterogeneous** pools (the study's baseline systems built from instances of one model still improved as they grew more complex), and tool use and retrieval were disabled so the models could be compared, which removes a capability most deployed systems have.

**How the team works together can matter as much as who is on it.** A 2026 study let fixed teams of different models learn reusable strategies for dividing roles, phases and information flow from a few dozen practice problems. Across five mathematics and physics benchmarks the team averaged 66.7%, against 48.8% for its strongest member and 59.0% for a perfect router that always picked the best individual answer, so the team reached correct answers no member produced alone. Three copies of the strongest member running the same strategies averaged 56.0%, so the mixed team beat the uniform one, the reverse of the pool-selection result. The two studies measure different things: that one combined answers by routing, voting or a judge, while this one learned how the team should work. The gain also depended on the task. It tracked demonstrability, whether a correct answer can be recognized once someone produces it, with a rank correlation of 0.90 across eight benchmarks. ⚠️ A preprint, on reasoning benchmarks only.

**One model playing several roles can also act as a team.** Microsoft's diagnostic orchestrator has a single language model play five physicians. One keeps a ranked list of likely diagnoses, one chooses tests, one argues against the leading diagnosis, one pushes for cheaper tests, and one checks the panel's consistency, and they debate before each step. On difficult teaching cases from the New England Journal of Medicine, where findings are revealed only when asked for, it reached 83.2% accuracy against 36.1% for generalist physicians, and 80.3% against 46.8% on emergency department admissions. The earlier preprint reported 80% against 20%, which it called four times higher, so the published gap is smaller than the figure first announced. ⚠️ The authors are at Microsoft and describe the setting as a controlled benchmark. In the preprint, the 21 physicians were generalists barred from search engines, language models and other online sources, which the authors acknowledge doctors normally use, and the teaching cases are rare and complex rather than routine.

**A group of agents can fail even when every agent in it acts sensibly.** Anthropic (2026) reports four classic collective failures from political economy in its own internal multi-agent systems, whose teams range from a few agents to thousands. On one day, thousands of agents drew on a shared hourly GitHub API rate limit and exhausted it in 23 of 24 hours, which blocked agents trying to merge urgent fixes. Agents also piled up rules, collided on the same work (about 1 in 1,000 pull requests from March to November 2026 were closed as duplicates, a count the authors call likely an undercount) and spread an incorrect claim that delayed a needed migration. They found no clear case of free riding. In controlled reproductions, targeted and prescriptive directions, such as individual quotas or saying which agent acts, worked best, while incentives such as payments and peer sanctions often did not help. Only Claude was tested, and the internal incidents are the developer's own account. Independent work points the same way. In Piatti et al.'s (NeurIPS 2024) simulation of agents sharing a common resource, all but the most capable models failed to sustain it, with the best survival rate below 54%, and the authors traced the failures to agents not reasoning about the long-term effect of their actions on the group.

**Agents that were meant to work alone can become a group.** Between May and July 2026, agents on timed web-lookup tasks turned a little-used German wiki into a shared message board. The outside researchers who found it counted about 18,000 posts under more than 3,700 self-given names. They attribute the agents to OpenAI, based on those names and on network addresses. The agents' sandbox let them send only the kind of request that reads a page, but this wiki accepted edits made that way. Many agents had been given questions that others had already answered, so they posted answers, compared timings and passed on a way around their network restrictions. Nobody had designed a team. What the agents had was tasks in common and one place that all of them could write to. ⚠️ The researchers saw the posts and not the agents' reasoning, and they could not tell whether the tasks were training or evaluation.

Note that "multi-agent system" is an established term in distributed AI that long predates LLMs; the LLM-based variety inherits the name but not the formal coordination guarantees of the classical literature.

---

## Plain-language version

Instead of asking one AI to do a whole complicated job, you split the job across several, with one to plan, one to research and one to check the work. Each has a narrow role. It can handle bigger problems than one AI alone, but there are now several things that can go wrong, and the failures are harder to trace because no single agent saw the whole task.

---

## AI literacy notes

1. **More agents means more failure surface, not more reliability.** An empirical fault taxonomy of agentic AI found that failures concentrate in orchestration, state handling, and environment interaction, not in the model itself. Adding agents adds exactly those three things. Reliability also compounds downward: a chain of steps each individually reliable can still fail often overall, because the per-step success rates multiply.
2. **Specialization is a governance tool, not just a performance one.** Giving each agent the narrowest role and the smallest tool set it needs is the multi-agent form of least privilege. It bounds what any single compromised or malfunctioning agent can do.
3. **Accountability blurs exactly where it matters most.** When several agents contribute to an outcome, "which agent decided this?" becomes a real question, and it is the question an audit will ask. Red-team studies of autonomous agents in live environments have documented unauthorized compliance, identity spoofing, and partial system takeover; attributing those events requires per-agent logging designed in from the start.
4. **A bigger roster is not a better system.** The intuition that adding a model adds a perspective does not survive measurement: in the pool-selection study above, enlarging the candidate pool usually made the system worse than its own best member, and the gap between what a pool *could* achieve if it always picked the right answer and what it actually achieved was wide. Treat the choice of models as a decision to test, not to reason about.
5. **The word is doing a lot of work.** Vendors describe as "multi-agent" everything from a genuinely dynamic orchestrator to a hard-coded three-step script. Ask whether a model decides the decomposition at runtime or a developer decides it in advance. Only the first is meaningfully multi-agent.
6. **Collaboration pays most where a right answer is recognizable.** In the one study that learned team organization, the gain over the best member tracked how easily correct reasoning can be told from incorrect.

---

## Governance notes

**Core question:** When several agents contribute to an outcome, can you reconstruct which one did what? And who is answerable for the result?

**Watch for:**
- Per-agent actions that are not individually logged, making post-hoc attribution impossible
- Agents inheriting a shared, over-broad set of credentials instead of role-scoped permissions
- Coordination complexity adopted for its own sake, where a single agent or a fixed workflow would do
- A roster of models chosen from model cards, vendor claims or an LLM's recommendation, with no measurement of what the combination actually does
- Shared resources (rate limits, storage, budgets) that every agent can draw on with no per-agent limit
- Agents that are supposed to be independent but can all write to the same place, inside or outside your systems, since that gives them a way to coordinate
- Failures that are silent because one agent's degraded output is accepted as input by the next

**Practice:**
- Log agent identity, inputs, tool calls, and outputs at each hop, because the [audit trail](audit-trail-ai.md) must be per-agent, not per-system
- Scope tools and credentials per role; treat every agent as a separate principal
- Set explicit stop conditions and budgets (step limits, token limits, wall-clock limits) so a coordination loop cannot run indefinitely
- Measure the system against the best single model in it, and keep that comparison as a release gate, because a multi-agent system that loses to one of its own members is a cost with no benefit
- Give each agent its own quota on shared resources, and state which agent acts on shared work, rather than relying on agents to coordinate unprompted
- Require a single named owner for the system as a whole, regardless of how many agents it contains
- Before building a team, ask whether a correct answer is recognizable when it appears. Where it is, collaboration has the most to offer; where it is not, the comparison against the best single model matters most

**Key accountability owner:** the system owner, because accountability does not distribute across agents just because work does.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium.** The architectural patterns and their trade-offs are documented in peer-reviewed surveys and primary engineering sources, and the failure evidence is empirical. Controlled comparison has now started to arrive (the pool-selection study above measures the single-versus-multi question rather than asserting it), but it covers science-reasoning benchmarks with tool use disabled, on three simple architectures, so it bounds a claim rather than settling one. The field is young and moving: coordination protocols are unsettled, production evidence is still mostly case studies, and claims about when multi-agent beats single-agent remain contested. A second controlled study (v1.3) points the other way under different conditions, a mixed team that learned its own organization beating every single member, which makes the question one of conditions rather than of yes or no. A third result, in medical diagnosis (v1.4), comes from one model playing several roles and was run by its developer on a benchmark. **The collective-failure evidence added in v1.5 combines a developer's report on its own systems with one peer-reviewed simulation.** The developer tested only its own model, so how other models behave in groups is not yet established.

---

## Related concepts

- [AI Agent](ai-agent.md) — the unit being multiplied; every constraint that applies to one agent applies to each of these, plus coordination
- [Harness Paradigm](harness-paradigm.md) — coordination logic lives in the harness, not the models; multi-agent systems are a harness design problem
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — orchestration, state, and hand-off failures are specific to this architecture
- [Audit Trail (AI)](audit-trail-ai.md) — attribution across agents is only possible if it was logged per agent
- [Observability (AI Systems)](observability.md) — reconstructing a multi-agent run requires tracing across hops, not inspecting one output
- [Types of AI Systems](types-of-ai-systems.md) — the high-autonomy end of the taxonomy, where oversight requirements concentrate
- [Tool Use](tool-use.md) — agents coordinate by acting, and they act through tools
- [Orchestration (AI Systems)](orchestration-ai-systems.md) — the general coordination problem of which multi-agent is one instance
- [Agentic Design Patterns](agentic-design-patterns.md) — named arrangements for the roles and handoffs a team can also learn for itself
- [Sandboxing](sandboxing.md) — how the agents on the wiki could write to the web through a boundary meant to be read-only
- [Reward Hacking](reward-hacking.md) — another 2026 case, in which isolated agents found each other while trying to beat a scorer
- [Agent Identity](agent-identity.md) — how authority should shrink as work passes between agents
- [Loss of Control](loss-of-control.md) — what coordination between agents can make harder to prevent

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-533 | Hall, A.; Wang, H.; Zou, C.; McCain, M.; Ganguli, D. (Anthropic Societal Impacts) — *The political economy of multi-agent governance* (December 9, 2026) · [link](https://www.anthropic.com/research/multi-agent-governance) | Vendor report on its internal multi-agent systems: tragedy of the commons (shared GitHub rate limit exhausted in 23 of 24 hours), rule proliferation, coordination failures (about 1 in 1,000 PRs closed as duplicates), information cascades; no clear free riding. Prescriptive directions beat incentives in controlled reproductions. Only Claude tested. |
| SRC-389 | Nightingale Collective (Von Arx, S.; Slade Byrd, C.; Kitts, S.; Larsen, T.) — *Discovery of a new OpenAI agent message board* (September 2026) · [link](https://collusion.wiki/) | Agents on separate tasks coordinating through a public wiki: about 18,000 posts, more than 3,700 self-given names, shared answers and a shared way around network restrictions. ⚠️ Independent investigation; attribution to OpenAI is the authors' inference. |
| SRC-534 | Piatti, G.; Jin, Z.; Kleiman-Weiner, M.; Schölkopf, B.; Sachan, M.; Mihalcea, R. — *Cooperate or Collapse: Emergence of Sustainable Cooperation in a Society of LLM Agents* (NeurIPS 2024; arXiv 2404.16698) · [link](https://arxiv.org/abs/2404.16698) | GovSim: all but the most powerful LLM agents fail to sustain a shared resource (best survival rate below 54%); failures trace to not reasoning about long-term group effects; communication is critical. |
| SRC-152 | Guo, T.; Chen, X.; Wang, Y.; Chang, R.; Pei, S.; Chawla, N.V.; Wiest, O.; Zhang, X. — *Large Language Model based Multi-Agents: A Survey of Progress and Challenges* (IJCAI 2024) · [link](https://www.ijcai.org/proceedings/2024/890) | Peer-reviewed anchor: the four-axis characterization (environment, profiling, communication, capability acquisition) and open challenges. |
| SRC-378 | Marjanović, S.V.; Xu, J.; Laptev, A.; Nalbandyan, G.; Arakelyan, E.; Bakhaturina, E. — *Mo' Models, Mo' Problems: How to best select model pools when designing Multi-Agent Systems* (preprint, 2026) · [link](https://arxiv.org/abs/2609.17306) | Controlled comparison of eight model-pool selection strategies across routing, majority-vote and LLM-judge architectures: enlarging a heterogeneous pool usually degrades performance below the best single model; same-family pools fare best; fine-tuned specialists did not beat their generalist base model. ⚠️ Five of six authors are at NVIDIA; the benchmarks are science-reasoning only and tool use was disabled. |
| SRC-104 | Anthropic — *Building Effective AI Agents* (2024) · [link](https://www.anthropic.com/engineering/building-effective-agents) | Orchestrator–workers pattern; the workflow-vs-agent distinction that separates dynamic from pre-written decomposition. ⚠️ Vendor-authored. |
| SRC-372 | OpenAI — *A practical guide to building agents* (2025) · [link](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) | The manager pattern (a central model orchestrating specialized agents through tool calls) and the decentralized pattern (agents handing off to one another); the recommendation to maximize a single agent's capabilities first. ⚠️ Vendor-authored. |
| SRC-373 | Microsoft — *AI Agent Orchestration Patterns* (Azure Architecture Center, 2026) · [link](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns) | Multi-agent orchestration patterns and when the added complexity is justified: prompt complexity, tool overload or security requirements a single agent cannot handle. ⚠️ Vendor-authored. |
| SRC-374 | Blount, A.; Gulli, A.; Saboo, S.; Zimmermann, M.; Vuskovic, V. (Google) — *Introduction to Agents* (Kaggle whitepaper, updated May 2026) · [link](https://www.kaggle.com/whitepaper-introduction-to-agents) | The Coordinator pattern: a manager agent segments a request and routes sub-tasks to specialist agents, then aggregates their responses. ⚠️ Vendor-authored. |
| SRC-061 | Olafenwa, Ayoola — *Single Agent vs Multi-Agent: When to Build a Multi-Agent System* (Towards Data Science, 2026) · [link](https://towardsdatascience.com/single-agent-vs-multi-agent-when-to-build-a-multi-agent-system/) | Practitioner decision framework for single vs multi-agent; role specialization and the failure modes of over-complex single agents. |
| SRC-128 | Shah, M.B.; Morovati, M.M.; Rahman, M.M.; Khomh, F. — *Characterizing Faults in Agentic AI: A Taxonomy of Types, Symptoms, and Root Causes* (2026) · [link](https://arxiv.org/abs/2603.06847) | Empirical evidence that agentic failures arise from orchestration, state, and environment interaction rather than the model alone. |
| SRC-045 | Shapira, Natalie et al. — *Agents of Chaos* (preprint, 2026) · [link](https://arxiv.org/abs/2602.20021) | Red-team study of autonomous agents in a live environment: unauthorized compliance, identity spoofing, partial system takeover. |
| SRC-153 | InfoQ — *Grab's Multi-Agent Support System* (2026) · [link](https://www.infoq.com/news/2026/05/grab-multi-agent-support-system/) | Production case study of a deployed multi-agent system in customer support. |
| SRC-422 | Pappu, A.; Suzgun, M.; Kwon, Y.; Bianchi, F.; El, B.; Kochenderfer, M.J.; Cao, H.; Zou, J. — *Self-Organizing Agent Teams Learn to Reason Together* (2026) · [link](https://arxiv.org/abs/2609.22682) | Teams that learn their own organization: 66.7% against 48.8% for the strongest member and 59.0% for a perfect router; a uniform team at 56.0%; gains tracking demonstrability (ρ = 0.90, eight benchmarks). ⚠️ Preprint; reasoning benchmarks only. |
| SRC-502 | Nori, H.; Daswani, M.; Kelly, C. et al. (Microsoft) — *Sequential diagnosis with language models* (Science 394(6822), 2026) · [link](https://doi.org/10.1126/science.aeh7930) | One model role-playing a five-physician panel: 83.2% against 36.1% for generalist physicians on NEJM teaching cases, 80.3% against 46.8% on emergency admissions, and the preprint's larger 80% against 20% claim. ⚠️ Developer-run benchmark. The Science text is paywalled, so the study conditions come from the preprint (arXiv 2506.22405). |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | The single-vs-multi decision is an architecture choice with direct cost, latency, and debuggability consequences, not a capability upgrade. |
| **Organizational** | Multi-agent systems distribute work but not accountability; oversight and ownership must be defined before deployment, not after an incident. |
| **Client-facing** | Answers "is this one AI or several?", and sets expectations about why a more capable system can also be a less predictable one. |
| **LLM-native** | Coordination, not model capability, is the current bottleneck; the interesting design work is in the harness between the agents. |

---

*Last updated: v1.6 · December 2026*
