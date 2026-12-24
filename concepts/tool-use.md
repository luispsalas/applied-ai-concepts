<!--meta
category: System Architecture
short: How an AI model acts on the world rather than just describing it, by calling external functions, APIs, and data sources
aliases: [function calling, tool calling, API calls from AI, actions, MCP tools, APIs (Application Programming Interfaces), API, integration layer, programmatic tool calling, code mode, CodeAct, code actions]
tags: [Agents, Architecture, Security]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Tool Use

# Tool Use

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
How an AI model acts on the world rather than just describing it, by calling external functions, APIs, and data sources, and folding the results back into its reasoning.

---

## Technical definition

The mechanism by which a language model invokes external capabilities it does not itself possess. The model is given a set of **tool definitions** (each a name, a description, and a typed parameter schema) and, rather than emitting prose, emits a structured request naming a tool and its arguments. That request is executed outside the model; the result is returned into the context, and generation continues with the result available. This request-emission step is what is meant by **function calling**: the model selects the function and binds its parameters, but does not execute anything.

Execution is always external, and where it happens matters for governance: a tool may run **client-side** (the application receives the request, executes it, and returns the result) or **server-side** (the provider executes it on the model's behalf). The distinction determines who holds the credentials and where the audit boundary falls. **Vendors document the same boundary in the same terms.** Meta's API documentation states that *"The model does not execute developer-defined tools itself"*, while its built-in web search runs server-side. Mistral's says *"it is the developer's responsibility to execute these functions"*, with separate server-side tools for its Agents API. xAI's puts the client-side loop in one line: *"The model requests the call, you execute it locally, and return the result."*

Tool use is the action half of the reason–act loop introduced by ReAct, in which a model interleaves reasoning traces with actions and observations rather than reasoning in one pass, the pattern underneath most agent architectures.

The **Model Context Protocol (MCP)** is an open standard for exposing tools, data sources, and workflows to AI applications through a common interface (described by its authors as "a USB-C port for AI applications"), so that an integration is built once and reusable across clients, instead of re-implemented per model or per vendor. It began at Anthropic, which contributed it in December 2025 to the Agentic AI Foundation, part of the Linux Foundation. Its platinum members include Anthropic, Google, Microsoft and OpenAI, so the standard no longer belongs to one vendor, and large vendors still fund its home.

At scale, tool selection becomes its own engineering problem: as a tool catalog grows, models degrade at choosing correctly and begin invoking tools that do not fit the task or do not exist. Practical mitigations include gating (exposing only relevant tools), retrieval over the tool catalog, routing, explicit planning, and fallback logic.

**A model can also call tools from code it writes.** Instead of emitting one structured call per turn, the model writes a short program that calls several tools, loops over them, branches on their results and passes one result into the next. The program runs in a sandbox, and only its final output returns to the model. The research name for this is **CodeAct** (Wang et al., ICML 2024). Across 17 models, writing actions as executable Python raised success rates by up to 20 points over JSON or text actions on a benchmark of multi-tool tasks, while needing up to 30% fewer actions. Vendors now ship the pattern under their own names. Anthropic calls it **programmatic tool calling**, and Cloudflare calls its version **Code Mode**, which presents MCP tools to the model as a TypeScript API. The benefit is fewer round trips through the model and less tool output filling its context. The cost falls on oversight, because the model never sees the intermediate results and the usual places to look for them change:

- **The conversation no longer shows the work.** In Anthropic's implementation, intermediate results are not loaded into the model's context. Each call still reaches your application as a request marked with a `caller` field that says whether it came from code, so the complete record has to be kept where tools execute.
- **Token counts understate the work.** Anthropic's documentation states that tool results from programmatic calls do not count toward token usage. Only the final output and the model's response are counted. Each call still counts against rate limits individually.
- **The sandbox is the boundary, not the setting.** The option that makes a tool callable from code is guidance to the model, and Anthropic's documentation says plainly: *"Do not rely on allowed_callers as a security boundary."* The CodeAct authors likewise name escaping the sandbox as the worst case of letting agents run code. Cloudflare's design keeps credentials outside the sandbox altogether: the generated code reaches tools only through bindings, and a supervisor adds the access tokens.
- **Execution data may be retained.** Anthropic retains code execution container data for up to 30 days, and the feature is not eligible for zero data retention.

---

## Plain-language version

On its own, a model can only produce text. Tools are how it does things, such as looking up a live price, querying a database, sending a request or running a calculation. You give it a list of what it's allowed to call and what each one needs; it decides which to use and with what inputs. It never runs anything itself: your system does the running, which is exactly where you get to decide what is permitted.

---

## AI literacy notes

1. **The model chooses; your system acts.** A model emitting a tool call has not done anything yet. It has made a request. Every real-world effect happens in code you control. This is the single most useful thing to understand about tool use, because it locates the control point precisely: permission checks belong at execution, not in the prompt.
2. **Tools convert a text risk into a real-world risk.** A hallucinating chatbot produces a wrong sentence. A hallucinating chatbot with tools produces a wrong action against a live system. The severity of every other failure mode rises the moment tools are attached.
3. **Tool descriptions are prompt surface.** The model chooses tools by reading their descriptions, so those descriptions shape behavior as much as the [system prompt](system-prompt.md) does, and, like any text entering the context, they are a place where injected instructions can hide.
4. **More tools is not better.** Selection accuracy degrades as catalogs grow, and models begin calling tools that don't fit or don't exist. A curated, task-scoped tool set outperforms an exhaustive one.
5. **A standard interface is not a permission model.** MCP makes tools easier to connect; it does not decide which tools an agent should have, under whose credentials, with what approval. That remains a governance decision.

---

## Governance notes

**Core question:** For every tool an AI system can call, who authorized it, under whose credentials does it execute, and is the call recorded?

**Watch for:**
- Tools attached to an agent because they were available, not because the use case required them
- A single broad credential shared across all tools instead of per-tool, least-privilege scoping
- Write, delete, payment, or send actions exposed with no human approval gate
- Tool calls absent from the audit trail, logging the model's text output but not the actions it triggered
- Tool descriptions treated as inert configuration rather than as untrusted, model-visible text
- Tools made callable from model-written code with no change to logging or cost tracking, so the transcript and the token bill both stop reflecting what the agent did

**Practice:**
- Maintain an explicit inventory of tools per system, each with a named owner and a stated reason for being there
- Separate read-only tools from state-changing ones, and gate the second category behind [human approval](human-in-the-loop.md)
- Log every call (tool name, arguments, result, and outcome) as a first-class [audit trail](audit-trail-ai.md) record
- Scope credentials per tool and per agent role; never let tool access default to the operator's own permissions
- Re-review the tool set whenever it grows; treat catalog expansion as a capability change requiring reassessment
- When tools can be called from code, log at the tool, record whether each call came from the model directly or from its code, count calls as well as tokens, and enforce permissions in the [sandbox](sandboxing.md) and the tools themselves

**Key accountability owner:** the system owner, jointly with whoever owns the underlying system each tool touches.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-High.** The mechanics (structured call emission, external execution, the reason–act loop) are stable and documented in primary sources, and MCP is a published open standard. Less settled: tool-selection techniques at scale are practitioner-reported rather than systematically evaluated, and interoperability standards beyond MCP are still consolidating. Calling tools from code rests on one peer-reviewed study (CodeAct) and on vendor documentation that will change quickly; the governance points are drawn from that documentation and should be re-checked against each vendor's current version.

---

## Related concepts

- [AI Agent](ai-agent.md) — an agent is largely a model plus tools plus a loop; tool use is what makes agency more than text generation
- [Harness Paradigm](harness-paradigm.md) — tool definitions, permissions, and execution live in the harness, which is where control over them belongs
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — the constraints that decide which calls are permitted to execute
- [Prompt Injection](prompt-injection.md) — tools are what turn an injection from a bad answer into an unauthorized action
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — the approval gate for consequential, state-changing calls
- [Audit Trail (AI)](audit-trail-ai.md) — actions must be recorded, not just outputs
- [Grounding](grounding.md) — retrieval tools are one way a model gets something real to reason from
- [Multi-Agent Systems](multi-agent-systems.md) — agents coordinate by acting, and they act through tools
- [Permission Model (AI)](permission-model-ai.md) — the rulebook determining which calls need authorization
- [Agent Interoperability (A2A)](agent-interoperability-a2a.md) — the connective standard between agents, as MCP is between an agent and its tools, and how agents find tools through registries

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-022 | Anthropic — *How tool use works* (2026) · [link](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/how-tool-use-works) | Tool-call mechanics; client-side vs server-side execution and where the audit boundary falls. ⚠️ Vendor-authored. |
| SRC-021 | Yao, S. et al. — *ReAct: Synergizing Reasoning and Acting in Language Models* (2022) · [link](https://arxiv.org/abs/2210.03629) | The reason–act–observe loop: interleaving reasoning traces with actions, and the evidence that it improves multi-step reliability. |
| SRC-103 | Model Context Protocol project (Anthropic) — *What is the Model Context Protocol (MCP)?* (2024) · [link](https://modelcontextprotocol.io/docs/getting-started/intro) | MCP as an open standard for tool interfaces; build-once / integrate-everywhere framing. ⚠️ Vendor-originated standard. |
| SRC-104 | Anthropic — *Building Effective AI Agents* (2024) · [link](https://www.anthropic.com/engineering/building-effective-agents) | Tool use within agent workflow patterns; guardrails and sandboxed testing. ⚠️ Vendor-authored. |
| SRC-375 | Mistral AI — *Function Calling* (documentation, 2026) · [link](https://docs.mistral.ai/studio/conversations/function-calling) | Client-side execution: the model returns the function name and arguments, and executing the function is the developer's responsibility; server-side tools are offered separately for the Agents API. ⚠️ Vendor-authored. |
| SRC-376 | xAI — *Function Calling* (documentation, 2026) · [link](https://docs.x.ai/docs/guides/function-calling) | Client-side execution in one line: the model requests the call, you execute it locally and return the result; built-in tools run on the provider's servers. ⚠️ Vendor-authored. |
| SRC-377 | Meta — *Tool calling* (Meta Model API documentation, 2026) · [link](https://dev.meta.ai/docs/features/tool-calling/) | The execution boundary stated explicitly: the model does not execute developer-defined tools itself, while built-in web search runs server-side and returns results to the model. ⚠️ Vendor-authored. |
| SRC-506 | Wang, X.; Chen, Y.; Yuan, L.; Zhang, Y.; Li, Y.; Peng, H.; Ji, H. — *Executable Code Actions Elicit Better LLM Agents* (ICML 2024) · [link](https://proceedings.mlr.press/v235/wang24h.html) | CodeAct: executable Python as the agent's action space; across 17 models, up to 20 points higher success and up to 30% fewer actions than JSON or text actions on multi-tool tasks; sandbox escape named as the worst case. |
| SRC-507 | Anthropic — *Programmatic tool calling* (Claude Platform documentation, 2026) · [link](https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling) | Intermediate results kept out of the model's context; the `caller` field; programmatic tool results excluded from token usage; `allowed_callers` not a security boundary; 30-day container retention, not ZDR eligible. ⚠️ Vendor-authored, live documentation. |
| SRC-508 | Varda, K.; Pai, S. (Cloudflare) — *Code Mode: the better way to use MCP* (Cloudflare blog, September 26, 2025) · [link](https://blog.cloudflare.com/code-mode/) | MCP tools presented as a TypeScript API; generated code runs in an isolated sandbox that reaches tools only through bindings, with access tokens held outside it. ⚠️ Vendor-authored. |
| SRC-154 | Olumide, Shittu — *The Complete Guide to Tool Selection in AI Agents* (Machine Learning Mastery, 2026) · [link](https://machinelearningmastery.com/the-complete-guide-to-tool-selection-in-ai-agents/) | Tool-selection degradation at catalog scale; gating, retrieval, routing, planning, fallback, and benchmarking as mitigations. |
| SRC-620 | Linux Foundation — *Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF)* (press release, December 9, 2025) · [link](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) | MCP contributed by Anthropic to a foundation under the Linux Foundation, and the list of platinum members. ⚠️ A press release by the host organization. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Tool definitions and their execution boundary are where model behavior becomes system behavior, and where permission logic must live. |
| **Organizational** | Every tool is an authorization decision. The tool inventory, not the model choice, determines what an AI deployment can actually do to your systems. |
| **Client-facing** | Explains the jump from "it can tell you about your order" to "it can change your order", and why the second needs approval controls. |
| **LLM-native** | Capability increasingly comes from the tool layer and its standards (MCP), not from the model; designing the tool set is the design work. |

---

*Last updated: v1.3 · December 2026*
