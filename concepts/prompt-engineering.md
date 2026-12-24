<!--meta
category: Interaction & Design
short: Structuring inputs to consistently elicit useful, accurate, and safe model outputs
aliases: [prompting, prompt design, how to write prompts, prompt patterns, prompt craft]
tags: [Prompting]
established: established
-->
[Applied AI Concepts](../README.md) › [Interaction & Design](../glossary/categories.md#interaction--design) › Prompt Engineering

# Prompt Engineering

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Structuring inputs to consistently elicit useful, accurate, and safe model outputs.

---

## Technical definition

Prompt engineering is the practice of designing and refining the instructions, examples, and framing provided to a language model in order to produce outputs that are more accurate, relevant, consistent, and appropriate for a given task. It operates at the level of individual interactions, meaning how a request is phrased, sequenced, and structured.

Core techniques:

- **Role assignment:** establishing a persona or functional context for the model ("You are a careful legal reviewer...")
- **Few-shot examples:** providing sample inputs and outputs to demonstrate the expected pattern before the actual request
- **Chain-of-thought prompting:** instructing the model to reason step-by-step before producing a conclusion, which improves accuracy mainly on math and logic
- **Constraint specification:** explicitly stating format, length, tone, or exclusions to reduce variance in outputs
- **Decomposition:** breaking a complex task into a sequence of smaller, more manageable prompts rather than requesting everything at once

Prompt engineering is task-level work. It shapes a single interaction. It is distinct from, and operates within, the broader environment defined by context engineering.

**Two of these techniques do less than their reputation suggests.** Zheng et al. (2024) tried 162 roles on 2,410 factual questions with four families of open models. Adding a role did not improve accuracy overall, and which role helped was close to random. Roles may still be useful for tone, format or point of view, which the study did not test. Sprague et al. (ICLR 2025) reviewed more than 100 papers and ran their own tests on 14 models. Asking for step-by-step reasoning helped with math, logic and symbolic tasks. On everything else the average gain was under one percentage point, from 56.1 to 56.8.

**Formatting that carries no meaning can still move a score a long way.** Sclar et al. (ICLR 2024) varied only how few-shot prompts were laid out, such as field names, separators, spacing and letter casing, while keeping their content fixed. Several widely used open models proved extremely sensitive, with accuracy on one task differing by up to 76 points for LLaMA-2-13B across formats. The sensitivity persisted with larger models, more examples and instruction tuning. How well a format worked for one model only weakly predicted how well it worked for another, so comparing models on a single fixed format can favor one by accident. The authors recommend reporting a range of results across plausible formats instead of one number.

---

## Plain-language version

Prompt engineering is the skill of asking well.

The same underlying question, phrased differently, can produce dramatically different results from the same model. Prompt engineering is the practice of understanding *why* that happens and using that understanding deliberately, to get more useful outputs, more consistently, with less back-and-forth.

It is not about finding magic phrases. It is about understanding enough about how language models process instructions to structure your requests in ways that play to their strengths and compensate for their weaknesses.

The skill compounds with use: patterns that work get reused, patterns that fail get refined, and over time you develop a working vocabulary for any given task type.

---

## AI literacy notes

Prompt engineering is the most accessible entry point into effective AI use, but it is also frequently over-indexed as the primary lever. Two calibrations matter:

1. **Prompt engineering operates within context engineering.** A prompt can only work with the context it runs inside. A well-written prompt in a poorly designed context can do worse than an ordinary prompt in a well-designed one. Understanding this relationship prevents practitioners from optimizing the wrong layer.
2. **Prompt engineering is not a substitute for system design.** Techniques that work well for individual interactions do not automatically generalize to production systems. What works in a single session may be brittle at scale, across users, or under adversarial conditions. System-level reliability requires harness-layer controls, not better prompts.

That said, prompt engineering is a genuine high-leverage skill at the practitioner level, and the place where AI literacy becomes immediately actionable for most people.

---

## Governance notes

**Core question:** Are system prompts versioned, owned, and change-reviewed like any other production configuration, or treated as informal setup?

**Watch for:**
- System prompts deployed without version control: no history of what changed, when, or why. An unversioned system prompt cannot be audited.
- Prompt optimization applied to problems that live at the context or harness layer. Iterating on phrasing when the issue is information architecture or access control is optimizing the wrong lever.
- A technique adopted because it is widely recommended, with no test on your own task
- A model comparison or prompt change judged on one prompt format, when an equally reasonable format could reverse the result
- Adversarial input scenarios not assessed: production prompts tested only under cooperative conditions, leaving injection and manipulation vectors unexamined.

**Practice:**
- Version and change-review system prompts before production deployment. Treat prompt changes the same as configuration changes, so they are staged, reviewed, and logged.
- When comparing models or prompt versions, test several plausible formats and report the spread, not a single score
- Separate the prompt engineering task (what does the model need to be told?) from the harness configuration task (what is the model allowed to do?). These are different questions answered at different layers.

**Key accountability owner:** System prompt owner, the role responsible for authoring, versioning, and reviewing the baseline instructions that govern model behavior in production.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High that wording and format change results, medium on any single technique.** Prompt engineering is a recognized practice with well-known core techniques, listed here from vendor documentation. Independent tests support some uses of them and not others. The persona and step-by-step studies are peer-reviewed. The first used only open models, both predate the newest ones, and models that reason by default may need less prompting to do so. **The formatting-sensitivity finding added in v1.2 is peer-reviewed** (ICLR 2024) and was measured on open models in few-shot settings. The size of the effect will differ for current models, though the authors found it did not disappear with scale.

---

## Related concepts

- [Context Engineering](context-engineering.md) — context engineering defines the environment; prompt engineering operates within it. The distinction matters: improving prompts has diminishing returns if the context is poorly designed
- [Harness Paradigm](harness-paradigm.md) — system prompts are a harness-layer component; prompt engineering techniques inform their design
- [System Prompt](system-prompt.md) — the persistent, baseline prompt layer that precedes user interaction; authored using prompt engineering principles
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — constraints encoded in the system prompt and harness layer to bound model behavior regardless of user prompt variation
- [Vibe Coding](vibe-coding.md) — the same skill of stating intent, applied to building software

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-013 | Anthropic — *Prompt engineering overview* (documentation, 2024) · [link](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) | Official taxonomy of prompt engineering techniques: role assignment, few-shot examples, chain-of-thought prompting, constraint specification. Authoritative naming conventions for the core techniques listed in the technical definition. |
| SRC-530 | Sclar, M.; Choi, Y.; Tsvetkov, Y.; Suhr, A. — *Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design or: How I learned to start worrying about prompt formatting* (ICLR 2024) · [link](https://arxiv.org/abs/2310.11324) | Meaning-preserving format changes move few-shot accuracy by up to 76 points (LLaMA-2-13B); sensitivity persists with size, shots and instruction tuning; best formats correlate weakly across models; FormatSpread reports a range. |
| SRC-679 | Zheng, M.; Pei, J.; Logeswaran, L.; Lee, M.; Jurgens, D. — *When "A Helpful Assistant" Is Not Really Helpful: Personas in System Prompts Do Not Improve Performances of Large Language Models* (Findings of EMNLP, 2024) · [link](https://aclanthology.org/2024.findings-emnlp.888/) | Assigning a role did not improve accuracy on factual questions. Four open model families. Partly funded by LG AI Research. |
| SRC-680 | Sprague, Z.; Yin, F.; Rodriguez, J. D. et al. — *To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning* (ICLR, 2025) · [link](https://arxiv.org/abs/2409.12183) | Where step-by-step prompting helps and where it barely does, from a review of over 100 papers and tests on 14 models. |
| SRC-014 | OpenAI — *Prompt engineering* (documentation, 2023) · [link](https://platform.openai.com/docs/guides/prompt-engineering) | Official guide covering system messages, role assignment, formatting, and few-shot patterns. Second authoritative reference corroborating the technique taxonomy. |
| SRC-011 | Karpathy, Andrej — *"Context engineering is the delicate art and science…"* (X post, 2025) · [link](https://x.com/karpathy/status/1937902205765607626) | Canonical distinction between prompt engineering (short task instructions) and context engineering (designing the full information environment), which grounds the claim that prompt engineering is a distinct, narrower discipline. |
| SRC-012 | LangChain — *Context Engineering for Agents* (2025) · [link](https://blog.langchain.com/context-engineering-for-agents/) | Practitioner framing distinguishing context engineering from prompt engineering at the system level; argues runtime context construction matters more than prompt wording at production scale. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Practical skill for workflow design, system prompt authoring, and evaluation pipeline construction. Most useful when understood in relation to context engineering. |
| **Organizational** | A practical starting point for an organization's AI literacy program, as long as it doesn't stop there. |
| **Client-facing** | The entry point for most people's AI skill development. Tangible, learnable, immediately applicable, and a gateway to understanding why context and system design matter. |
| **LLM-native** | Foundation skill, but deliberately not the ceiling. This wiki's design philosophy assumes practitioners have moved beyond prompt-level optimization toward context and system design. |

---

*Last updated: v1.3 · December 2026*
