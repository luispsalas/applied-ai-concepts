<!--meta
category: System Architecture
short: The behind-the-scenes instructions that set how an AI behaves before you interact with it. It is a soft control, not a hard boundary
aliases: [system message, instructions before the chat, preamble, system instructions, hidden prompt]
tags: [Prompting, Architecture, Security]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › System Prompt

# System Prompt

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
The behind-the-scenes instructions that set up how an AI behaves before you start talking to it, like a job description the AI reads first. Changing it changes the AI's behavior.

---

## Technical definition

A system prompt is the standing set of instructions supplied to a language model before any user input, establishing role, task framing, tone, constraints, and available context for the session. It is distinct from the user prompt (the turn-by-turn input) and is authored using prompt-engineering technique (SRC-013); in context terms it is the baseline layer of engineered context the model always receives (SRC-069). Architecturally it is a harness component (one of the "guides" that steer behavior before the model acts, SRC-018), not a property of the model: the same model behaves differently under different system prompts. It is also a soft control, not a hard boundary: a system prompt shapes behavior probabilistically and can be undermined by adversarial user input (see [Prompt Injection](prompt-injection.md)), which is why it complements rather than replaces enforced controls like the permission model and guardrails.

**Vendors now write down whose instructions win.** OpenAI's Model Spec gives instructions different levels of authority. OpenAI's own rules come first, then the developer's, then the user's. Some defaults can be changed by a user, and others only by the developer. Its developer documentation applies the same order, with developer instructions taking priority over user messages. This describes how the model is trained to behave. Training makes the order likely to hold and does not enforce it.

**How often the order holds has been measured, and it depends on the model.** Two peer-reviewed studies tested what happens when a higher-priority instruction, such as the system prompt, conflicts with a lower one. In the first, which also covered chat history and tool results, GPT-4o fell from about 92% to 70% when instructions conflicted, and the best open model reached 48%. In the second, which set system prompts against user requests, six models followed simple formatting rules 75% to 91% of the time when nothing conflicted, but followed the higher-priority instruction only 10% to 46% of the time on average when something did. Those tests used models from 2024. A 2026 preprint covering 32 model configurations found the system prompt winning about 85% of conflicts with a user on average. It is a different test, so the higher figure does not prove progress on its own. Its overall scores ranged from 33% to 98%, so the result for one model says little about another.

**Published examples suggest that most system prompts are operating instructions.** A study of 407 leaked, reconstructed or published system prompts from 62 vendors found that most of the text dealt with tools and procedures, and only about 5% with safety policy. It also found that prompts grew and changed by thousands of words between releases, which its authors treat as a maintenance problem. Most of those texts were extracted by outsiders and cannot be confirmed as genuine.

---

## Plain-language version

Before you type anything, the AI has usually already been given a set of instructions you never see, called its system prompt. Think of it as the job description and house rules handed to a new hire before their first shift: "You are a support assistant for this company, be concise, never discuss pricing, here is what you have access to." Change that briefing and the same underlying AI behaves like a different assistant. It is powerful (it sets the whole tone and scope), but it is guidance, not a lock: a clever or malicious user can sometimes talk the model out of following it, which is why it is paired with harder safeguards.

---

## AI literacy notes

1. **A lot of "the AI's personality" actually lives in the system prompt.** Behavior you might attribute to the model is often the system prompt talking. Two products on the same model can feel completely different because of it.
2. **It is a control surface, and therefore a governance artifact.** Because changing it changes behavior, it should be versioned, owned, and change-reviewed like any production configuration (see [Harness Paradigm](harness-paradigm.md)), not edited casually.
3. **It is a soft control, not a boundary.** A system prompt steers; it does not enforce. Anything that must not happen (data access, irreversible actions) needs a hard control (a permission model or guardrail), because system-prompt instructions can be overridden by prompt injection, and sometimes by an ordinary request that conflicts with them.
4. **It counts as context.** Everything in the system prompt consumes the context budget and competes with user input and retrieved content, so longer is not always better.

---

## Governance notes

**Core question:** Is the system prompt treated as a governed, versioned artifact? And does anything critical depend on it that shouldn't?

**Watch for:**
- System prompts edited in production without versioning or review
- Security or policy rules placed only in the system prompt (a soft control) instead of enforced by permission model/guardrails
- Prompt sprawl that quietly consumes the context budget

**Practice:**
- Version and change-review the system prompt like code
- Put must-not-happen rules in hard controls, not just the prompt
- Test the system prompt against prompt-injection attempts
- Test it against ordinary conflicts too: ask for something the prompt forbids, measure how often it holds, and repeat the test when the model changes ([model version and update](model-version-update.md))

**Key accountability owner:** the harness/system owner.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High on what it is, medium on how reliably it is followed.** The concept and its use are stable across deployed LLM systems, and terminology varies by vendor ("system prompt", "system message", "developer message") while referring to the same layer. That a system prompt can lose to a conflicting instruction is supported by peer-reviewed tests from separate groups. How often it does changes quickly with each model generation, the figures come from different tests that should not be compared directly, and the most recent one is a preprint.

---

## Related concepts

- [Prompt Engineering](prompt-engineering.md) — the discipline used to author an effective system prompt
- [Context Engineering](context-engineering.md) — the system prompt is the baseline layer of a model's engineered context
- [Harness Paradigm](harness-paradigm.md) — the system prompt is a harness-layer control (a "guide"), owned and versioned at the system level
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — the hard controls that back up a system prompt, since the prompt only steers
- [Prompt Injection](prompt-injection.md) — the adversarial input that can override system-prompt instructions
- [Permission Model (AI)](permission-model-ai.md) — the enforced access control that must carry any must-not-happen rule, not the system prompt
- [Persona Drift](persona-drift.md) — why a persona set here may not last through a conversation
- [AI Companions](ai-companions.md) — products whose character is usually set here

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-662 | Zhang, Z.; Li, S.; Zhang, Z. et al. — *IHEval: Evaluating Language Models on Following the Instruction Hierarchy* (NAACL, 2025) · [link](https://aclanthology.org/2025.naacl-long.425/) | Measured drop when instructions of different priority conflict. Several authors were at Amazon, and no Amazon model is quoted here. 2024 models. |
| SRC-663 | Geng, Y.; Li, H.; Mu, H. et al. — *Control Illusion: The Failure of Instruction Hierarchies in Large Language Models* (AAAI, 2026) · [link](https://doi.org/10.1609/aaai.v40i36.40339) | University study of six models: separating system and user prompts does not create a reliable order of priority. Single-turn tests with simple formatting rules. |
| SRC-664 | McCauley, C.; Kan, Z.; Martin, J. — *IH-Benchmark: A Conflict-Centered Benchmark for Instruction-Hierarchy Robustness in Large Language Models* (preprint, 2026) · [link](https://arxiv.org/abs/2607.25987) | Newer models: about 85% average compliance for system over user, with a wide spread. ⚠️ Preprint from HiddenLayer, an AI security company, and partly graded by models. |
| SRC-665 | Patsakis, C.; Argyropoulos, V.; Alepis, E. — *Configuration, Not Conscience: A Large-Scale Empirical Study of LLM System Prompts* (accepted at ICTAI, 2026) · [link](https://arxiv.org/abs/2609.31575) | What 407 system prompts contain, and how much they change. ⚠️ Mostly leaked texts of unconfirmed accuracy, so the authors call their figures directional. |
| SRC-013 | Anthropic — *Prompt engineering overview* (2024) · [link](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) | The system prompt as role/instruction layer and its authoring technique. |
| SRC-069 | Anthropic — *Effective Context Engineering for AI Agents* (2025) · [link](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | The system prompt as the baseline layer of engineered context the model always receives. |
| SRC-018 | Böckeler, B. — *Harness engineering for coding agent users* (martinfowler.com, 2026) · [link](https://martinfowler.com/articles/harness-engineering.html) | The system prompt as a harness-layer "guide" (feedforward control), owned and versioned at the system layer, not the model. |
| SRC-480 | OpenAI — *OpenAI Model Spec* (version of October 29, 2026) · [link](https://model-spec.openai.com/2026-10-29.html) | The order of authority between OpenAI, developers and users, and which defaults each can override. ⚠️ Vendor statement of intended behavior, not evidence of how the models behave. |
| SRC-014 | OpenAI — *Prompt engineering* (documentation, 2023) · [link](https://platform.openai.com/docs/guides/prompt-engineering) | Developer instructions take priority over user messages in the API. ⚠️ Vendor documentation. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | A versioned configuration artifact: authored with prompt-engineering technique, owned, and change-reviewed like code. |
| **Organizational** | Where much of a product's behavior and policy actually lives. Govern it, and don't rely on it for hard rules. |
| **Client-facing** | Explains why the same underlying model behaves as a tailored assistant, and why that tailoring is guidance, not a guarantee. |
| **LLM-native** | The baseline context layer; a soft steering control that pairs with hard controls (permissions, guardrails). |

---

*Last updated: v1.2 · December 2026*
