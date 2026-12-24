<!--meta
category: System Architecture
short: Intelligence and control are separate layers, and governance lives in the harness
aliases: [agent harness, scaffolding, the layer around the model, control layer, harness engineering]
tags: [Architecture, Agents]
established: emerging
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Harness Paradigm

# Harness Paradigm

> **Term status — Emerging.** In active use and genuinely useful, but not yet settled, and definitions still vary between sources. Read the Confidence level before relying on the term in a formal document.

## One-line essence
Intelligence and control are separate layers, and governance lives in the harness, not the model.

---

## Technical definition

The harness paradigm describes the architectural separation between a language model (the intelligence layer) and the surrounding infrastructure that makes it operational and governable (the control layer). The harness encompasses everything that mediates between the model and the world: tool access, permission systems, memory management, context injection, output routing, logging, and human-in-the-loop checkpoints.

In this paradigm, the model is not the system. It is a component of the system. Its capabilities are defined by what the harness permits it to access and do. A model with no harness is a raw capability; a model with a well-designed harness is a governed system.

Key harness components:

- **System prompt:** baseline context and behavioral constraints defined before any user interaction
- **Tool contracts:** explicit definitions of what external actions the model can invoke, with what parameters, and under what conditions
- **Permission model:** role- and context-based rules governing what the system can access or modify
- **Memory layer:** management of what the model retains, for how long, and across which sessions
- **Routing layer:** logic that determines which model, which prompt variant, or which workflow handles a given input
- **Logging and audit:** structured records of model inputs, outputs, and tool calls for review and accountability

**Harness engineering** is the corresponding practice: treating that scaffolding as a first-class engineering artifact rather than incidental glue. Its working formulation is *agent = model + harness*, set out by Vivek Trivedy of LangChain in March 2026, and the claim that follows is that much of the gap between what a model can do and what it is observed doing is a harness gap rather than a capability gap, so a capable model with a poorly built harness can be outperformed by a weaker model with a well-built one (Osmani). Böckeler's formulation for coding agents names the two control surfaces the discipline works with: *guides*, feedforward controls that steer before the agent acts, and *sensors*, feedback controls that observe after.

**The term dates from February 2026, and no single person coined it.** Mitchell Hashimoto used it on 5 February for the habit of engineering a fix whenever an agent makes a mistake, so that it never makes that mistake again, and said he knew of no established name for it. On 11 February OpenAI put the phrase in the title of an engineering post about a product built with no hand-written code. On 17 February Trivedy wrote about it as the work of tuning the tooling around a model, and Böckeler published her first memo on it the same day. Osmani's essay (May 2026) credits Trivedy with coining the term, but the dated posts show two earlier uses.

The distinction matters: the harness paradigm is the architectural claim (intelligence and control are separate layers), while harness engineering is the practice of designing, versioning, and iterating that control layer over time.

**A source-code study of eleven coding agents gives the anatomy an empirical base.** Barbaste et al. (2026) read the code of eleven production coding harnesses, including Claude Code, Codex CLI, Gemini CLI, OpenHands and Aider, and found the same seven subsystems in every one: the agent loop, the connection to the model, tools and actions, memory and context, safety and permissions, orchestration of sub-agents, and extension points such as hooks, skills and plugins. Two absences held across about four million lines of code. None of the systems uses a general-purpose agent framework, and none retrieves code with vector embeddings. Comparing the same systems three months apart, the authors also saw convergence turn into imitation, with one vendor's hook vocabulary copied verbatim by another, and behavioral rules moving out of prompt text into configuration. ⚠️ A consultancy preprint that reads code rather than running it, with counts dated to July 2026 releases (see Confidence level).

**The effect has been measured with the model held constant.** In a peer-reviewed study, Yang et al. (NeurIPS, 2024) gave GPT-4 Turbo two ways to work on 300 real software problems. With an ordinary command line it solved 11.0% of them. With commands and feedback designed for a language model it solved 18.0%. The gain is not always in success. A 2026 workshop paper ran two models in three open-source harnesses on 50 tasks. Success rates for the same model differed by at most 8 percentage points, mostly within the margin of error, while the tokens used per solved task differed by up to 40 times.

**The harness does not shrink as models improve. It moves, and the parts it leaves behind are a maintenance liability.** Practitioners building long-running agents describe the cycle explicitly: find where the model is weak, fill the gap with scaffolding, let the next model generation absorb that capability, then **delete that part of the harness**. Their own worked example is the useful half. Components built to force a context reset between sessions, and to decompose work into sprints, were *necessary* for one model generation and *removed* for the next, which held a long continuous build coherently on its own.

**That makes a harness component dated to a model generation**, and it reframes what a harness review is for. The obvious failure is not having built the scaffolding; **the less obvious one is keeping it after the gap it patched has closed**, paying its cost and constraining the model with a workaround for a weakness it no longer has. ⚠️ Treat this as an engineering account rather than a measured finding: it is a first-party report from a vendor describing its own products (see Confidence level).

**On live websites, many failures happened in the harness, not the model.** Han (2026) built a web agent for a competition in which agents operate real sites to find a verifiable answer, and placed second. The report breaks every step into a round trip with four stages. The model's reply is parsed into an action, the action takes effect on the page, the result is reported back, and the model is shown what it needs to see next. A mismatch in screen coordinates put every click at three quarters of its intended position. Clicks on dropdown menus, inside embedded frames and in text boxes failed silently, and control tokens the model generated were typed into search boxes in 4.9% of task runs. Fixing those stages, with the same model throughout, raised the official score from 31.0 to 57.0 across four submissions. The author's advice is to check that the model's decisions reach the page, and that the page's response reaches the model, before blaming the model. ⚠️ A competition report on one model, with component evidence from small task sets and one run per official score, as the author states (see Confidence level).

---

## Plain-language version

Think of the model as an engine and the harness as everything else in the vehicle: the steering, the brakes, the instruments, the rules about who can drive and where.

A powerful engine with no controls is not a safe vehicle. The engine's power doesn't determine whether the vehicle is safe. The design of the controls does.

The same logic applies to AI systems. A capable model deployed without a well-designed harness is not a governed system. The harness is where you answer the questions that actually matter for responsible deployment: What can this system do? Who authorized it? What can it not touch? What happens when it fails? Who reviews the outputs?

---

## AI literacy notes

The harness paradigm resolves a common confusion in AI governance: treating the model as the governance object. Model selection (which AI to use) and model governance (how it is controlled and accountable) are separate concerns. Organizations that focus governance attention on model choice while leaving the harness undefined have addressed the less consequential of the two.

Four implications:

1. **Governance is an architecture decision.** Policies that are not implemented in the harness are not enforced. They are aspirations. If a rule about data access isn't encoded in the permission layer, it doesn't exist operationally.
2. **Capability ≠ permission.** A model that *can* do something is not the same as a model that *should* be allowed to do it in a given context. The harness is where that distinction is made real.
3. **Harness design requires domain knowledge.** Effective harness configuration requires understanding the use case, the risk profile, and the data landscape, not just the model's technical specifications. This is a human governance task.
4. **The harness is where accountability lives.** Logging, audit trails, and HITL checkpoints are harness-layer decisions. A system without a harness cannot be audited.
5. **Harness engineering is failure-driven, not anticipatory.** The discipline's characteristic method is a ratchet: constraints are added once a real failure has been observed, so each rule in the configuration is traceable to a specific thing that went wrong (Osmani, restating Hashimoto's original definition). This makes the harness a living artifact that accumulates institutional memory about how the system fails, which is precisely why it needs versioning and change review rather than ad-hoc edits.

---

## Governance notes

**Core question:** Who owns the harness configuration, and is it governed like a production artifact?

**Watch for:**
- Governance attention focused on model selection while harness configuration remains informal or undefined. The model doesn't enforce policies. The harness does.
- Capability treated as permission by default: if the model can access a tool or data source, it does, because no one specified otherwise.
- System prompts and permission models that are not versioned, not owned, and not subject to change review.
- Agents compared by model name alone, with the harness and the cost per solved task left out
- An agent failure attributed to the model without checking whether its actions reached the system and the results came back intact
- Constraints added speculatively and never revisited, so no one can say which rule prevents which failure, and the configuration accretes instead of ratcheting.

**Practice:**
- Treat harness configuration (permission model, tool contracts, system prompt, logging setup) as a governed artifact: versioned, owned, and change-reviewed the same way as any production configuration.
- Separate capability assessment ("can it do X?") from permission design ("should it be allowed to, for whom, under what conditions?"). These are different questions answered by different people.
- **Test the round trip, not only the model.** Confirm that each action the model chooses is executed as intended and that what comes back is reported accurately, and log both sides so a failure can be placed
- Tie each harness constraint to the observed failure that motivated it, so the control layer accumulates reviewable institutional memory instead of undocumented accretion.

**Key accountability owner:** Harness owner, the role or team responsible for configuring, versioning, and reviewing the control layer that sits between the model and the world.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-High.** The paradigm is well-established in production AI engineering (2023–present), and *harness engineering* was named in practitioner writing in February 2026 and treated as a discipline within months (Hashimoto; OpenAI; Trivedy; Böckeler; Osmani), with a single-author academic treatment of harness components and a source-level study of eleven production systems, both preprints. That the harness changes results with the same model is supported by one peer-reviewed study and one workshop paper. Both concern coding agents, and neither shows that the harness matters more than the model. Its application to governance and organizational design is newer and still developing. ⚠️ **The co-evolution claim added in v1.4 is a first-party engineering account**, from Anthropic engineers describing their own harness around their own models, at a third-party conference. It is cited for the *practice pattern* (build scaffolding for a gap, delete it when the gap closes) and for their worked example of components they removed; **the run-length and cost figures in the same talk are self-reported with no published method and are not cited here.** Treat the pattern as a hypothesis worth testing on your own stack rather than as a measured result. ⚠️ **The eleven-system study added in v1.5 is a consultancy preprint** that reads source code rather than measuring behavior. Its Claude Code analysis rests on an unofficial source snapshot, and all its counts date to July 2026 releases, so cite it for structure rather than for current inventory. The dates of first use added in v1.6 come from the posts themselves. An earlier use elsewhere cannot be ruled out, and the OpenAI and LangChain posts are vendor accounts cited only for when and how they used the term. **The web-agent report added in v1.7 is a single-author competition report**, on one model with no same-model baseline on the hidden test set. It shows that harness defects can dominate a score, not how often they do.

---

## Related concepts

- [Context Engineering](context-engineering.md) — context engineering shapes the inputs the harness delivers to the model
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — HITL checkpoints are a harness-layer design decision
- [Hallucination](hallucination.md) — grounding and verification controls are implemented at the harness layer
- [AI Agent](ai-agent.md) — autonomous agents require especially deliberate harness design, as they act across multiple steps with real-world consequences
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — guardrails are harness-layer controls: Böckeler's guides and sensors are the feedforward and feedback halves
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — the ratchet runs on observed failures; each documented failure mode is a candidate harness constraint
- [Memory (AI Systems)](memory-ai-systems.md) — the memory layer is a harness component, and what the system retains is a harness design decision
- [Permission Model (AI)](permission-model-ai.md) — the access control component of the harness
- [System Prompt](system-prompt.md) — the baseline context layer; the most visible harness component for end users
- [Vibe Coding](vibe-coding.md) — what people build with coding agents, and how much of it gets reviewed

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-522 | Han, Jiangang — *WebFovea: When the Model Is Right but the Click Is Wrong — Reliable Round Trips for Vision-Based Web Agents on Live Websites* (arXiv 2610.03036, 2026, technical report) · [link](https://arxiv.org/abs/2610.03036) | Four-stage round trip (parsing, execution, feedback, observation); harness defects on live sites (clicks at 3/4 of intended coordinates, silent failures on dropdowns, iframes and text boxes, chat-template tokens in 4.9% of episodes); same model, score 31.0 to 57.0 from harness changes; stated limits. |
| SRC-683 | Yang, J.; Jimenez, C. E.; Wettig, A.; Lieret, K.; Yao, S.; Narasimhan, K.; Press, O. (Princeton University) — *SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering* (NeurIPS, 2024) · [link](https://arxiv.org/abs/2405.15793) | The same model solving more tasks when its tools are designed for it. Peer-reviewed. ⚠️ Models from 2024. |
| SRC-684 | Vats, N.; Golev, O. — *The Scaffold Effect in Coding Agents: Harness Choice as a Hidden Variable in Coding-Agent Evaluation* (ICML workshop on Deep Learning for Code, 2026) · [link](https://icml.cc/virtual/2026/82739) | Harness choice changing cost by up to 40 times while success rates stayed close. ⚠️ Workshop poster, 50 tasks, two models. Abstract read. |
| SRC-018 | Böckeler, Birgitta — *Harness engineering for coding agent users* (martinfowler.com, 2026) · [link](https://martinfowler.com/articles/harness-engineering.html) | Authoritative definition of the harness as the infrastructure surrounding the model. Introduces guides (feedforward controls that steer before the agent acts) vs sensors (feedback controls that observe after). Direct grounding for the core claim that intelligence and control are separate architectural layers. |
| SRC-019 | Hu Wei — *Architectural Design Decisions in AI Agent Harnesses* (arXiv:2604.18071, 2026) · [link](https://arxiv.org/html/2604.18071v1) | Systematic academic treatment of harness components: state/persistence, security/governance, orchestration/tool use, memory, observability, and evals. A single-author preprint grounding the harness component list in the technical definition. |
| SRC-071 | Osmani, Addy — *Agent Harness Engineering* (O'Reilly Radar, 2026) · [link](https://www.oreilly.com/radar/agent-harness-engineering/) | A synthesis (May 2026) of harness engineering as a discipline and of the *agent = model + harness* formulation, which it credits to Trivedy: the observed gap between model capability and system behavior is largely a harness gap. Source for the failure-driven ratchet, in which constraints are earned from observed failures and each rule is traceable to a specific thing that went wrong. |
| SRC-103 | Model Context Protocol — *What is the Model Context Protocol (MCP)?* (official documentation, 2024) · [link](https://modelcontextprotocol.io/docs/getting-started/intro) | MCP as the standardization layer for tool interfaces: an open standard ("a USB-C port for AI applications") giving AI applications a uniform way to connect to external tools and data sources, so integrations are build-once / integrate-everywhere. It grounds the claim that tool contracts are converging on a shared interface standard. |
| SRC-354 | Prabaker, A., & Wilson, A. [AI Engineer]. (2026, May 18). *Anthropic Workshop: Build Agents That Run for Hours* [Video]. YouTube. · [link](https://www.youtube.com/watch?v=mR-WAvEPRwE) | Practitioner account of harness/model **co-evolution**: the cycle of finding a model gap, filling it with scaffolding, training the model on it and then removing that part of the harness, with the worked example of context-reset and sprint-decomposition components that were necessary for one model generation and deliberately deleted for the next. ⚠️ **VENDOR** (Anthropic engineers on Anthropic products, presented at a third-party conference): an engineering account, not a measurement. Every run-length and cost figure in the talk is self-reported with no published method. ⚠️ The wiki's working copy is a summary, not a verbatim transcript, so nothing here is quoted. |
| SRC-486 | Barbaste, P.; Darrigol, T.; Vu, G.; Wiltberger, T. (Wavestone AI Lab) — *Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents. A Source-Code Study of Eleven Systems* (arXiv:2609.00006, 2026) · [link](https://arxiv.org/abs/2609.00006) | The seven-subsystem anatomy observed in eleven production coding harnesses, the absence of agent frameworks and of vector retrieval over code, and the quarter-on-quarter shift toward imitation and configuration. ⚠️ Preprint; source reading, not runtime measurement; counts dated to July 2026. |
| SRC-493 | Hashimoto, Mitchell — *My AI Adoption Journey* (mitchellh.com, Feb 5 2026) · [link](https://mitchellh.com/writing/my-ai-adoption-journey) | Earliest dated use of "harness engineering" found, defined as engineering a fix whenever an agent makes a mistake so it never recurs, with the author noting he knew no established term. |
| SRC-494 | Lopopolo, Ryan (OpenAI) — *Harness engineering: leveraging Codex in an agent-first world* (Feb 11 2026) · [link](https://openai.com/index/harness-engineering/) | The term in an engineering post title six days later. ⚠️ Vendor account of its own tool, cited only for the date and use of the term. |
| SRC-495 | Trivedy, Vivek (LangChain) — *Improving Deep Agents with harness engineering* (Feb 17 2026) · [link](https://www.langchain.com/blog/improving-deep-agents-with-harness-engineering) | The post often credited with coining the term; defines it as building tooling around the model for goals such as performance, cost and latency. ⚠️ Vendor post; its benchmark claim is self-reported. |
| SRC-496 | Trivedy, Vivek (LangChain) — *The Anatomy of an Agent Harness* (Mar 10 2026) · [link](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness) | The *Agent = Model + Harness* formulation and its breakdown of harness parts. ⚠️ Vendor post, cited for the formulation only. |
| SRC-118 | Sutter, Michal — *Claude Code Guide 2026: 25 Features with Examples + Demo* (MarkTechPost, 2026) · [link](https://www.marktechpost.com/2026/06/14/claude-code-guide-2026-25-features-with-examples-demo/) | Third-party analysis of a deployed agentic system's harness-layer primitives: persistent context (CLAUDE.md), reusable behaviors (skills), subagent delegation, hooks, and MCP server integrations. Illustrates that governance and control are harness-layer design choices in a concrete, production system, not model-level properties. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Core architectural frame for any AI system deployment. Defines the design space for governance implementation, including logging, permissions, tool contracts and routing. |
| **Organizational** | Reframes the governance question: not "which model is safe?" but "how is this system controlled?" Shifts accountability from the vendor to the deployer. |
| **Client-facing** | Explains why two organizations using the same AI model can produce very different outcomes, and why implementation decisions matter as much as model choice. |
| **LLM-native** | The paradigm that clarifies the relationship between model capability and system governance. Every other governance concept in this wiki is implemented at the harness layer. |

---

*Last updated: v1.8 · December 2026*
