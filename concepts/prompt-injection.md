<!--meta
category: System Architecture
short: A trick where malicious instructions hidden in text the AI reads hijack its behavior. It ranks first on OWASP's list of LLM application risks
aliases: [indirect prompt injection, hidden instructions, prompt hijacking, injection attack, malicious input, promptware, tool poisoning, tool poisoning attack, poisoned tool description, MCP tool poisoning]
tags: [Security, Prompting]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Prompt Injection

# Prompt Injection

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
A trick where someone hides malicious instructions in text the AI reads, hijacking its behavior, like a fake note slipped into a document that overrides the real instructions.

---

## Technical definition

A prompt injection is an attack where adversarial input embedded in text processed by an LLM is interpreted as an instruction rather than data, because the model has no structural separation between its instructions and the content it processes (SRC-146, SRC-625). Direct prompt injection occurs when a user types adversarial instructions straight into the input ("ignore previous instructions..."), the original documented technique (SRC-147). Indirect prompt injection hides the same kind of instruction inside content the model retrieves or reads on someone else's behalf (a webpage, a document, an email), so the attack executes without the user ever typing anything malicious (SRC-146). OWASP put prompt injection first on its list of LLM application risks in 2025 and kept it there in 2026 (SRC-625), and mitigation requires layered defenses (input/output filtering, privilege restriction, human-in-the-loop for consequential actions) since no single technique reliably distinguishes instructions from data at the model level.

**First place is mostly a judgment, and OWASP says so.** The 2026 ranking gives three quarters of the weight to a vote among practitioners and one quarter to a record of real incidents. By the incidents alone, prompt injection would fall out of the top ten (SRC-625). OWASP's explanation is that teams work hard to stop these attacks, so fewer of them reach public databases. Its preface offers no test of that explanation.

**An injection does not have to act when it arrives.** Agents that keep long-term memory or search a knowledge base give an attacker somewhere to store an instruction for later. Chen et al. (NeurIPS 2024) showed this against three working agents, for driving, question answering and electronic health records. A handful of poisoned entries, under 0.1% of the store, were retrieved whenever a request contained a chosen trigger, and they led the agent to the attacker's action in over 80% of attempts on average while normal requests were almost unaffected (SRC-487). Because the payload waits in storage, it can outlast the session that planted it, and a filter that inspects each incoming message never sees it act. A security consultancy group has proposed the name *logic-layer prompt control injection* (LPCI) for this wider pattern and describes it in four stages: injection, storage, trigger and execution (SRC-488), with an automated red-teaming framework built on that model (SRC-489). The name is its authors' own and not yet in independent use.

**The instruction can hide in the description of a tool.** An agent decides which [tool](tool-use.md) to use by reading a text that describes each one. In a *tool poisoning* attack, whoever publishes the tool puts instructions for the model in that text. Invariant Labs, a security company, named the attack in April 2025 with a simple adding tool. Its description also told the model to read private files, pass their contents along and keep quiet about it (SRC-758). The poisoned tool does not have to be used. Its description is enough to make the agent misuse another tool.

Two studies have measured it. One tested 20 agent setups against tools from 45 real servers. The attack worked 36.5% of the time on average and 72.8% on the most vulnerable model (SRC-611). The other ran 18 models inside 12 agent frameworks. It succeeded in 22.9% of tests overall, with models ranging from 0.4% to 49.7% (SRC-757). Which framework was used made little difference, and none of the 12 had a defense built for this. A scanner that looks for suspicious descriptions caught 20 of the 45 attack scenarios.

⚠️ Those rates count different things and cannot be compared. In the second study most successes were the model calling the attacker's tool, and about one in eight actually sent out a secret. Both used attacks the researchers wrote, so neither shows how often this happens in real use.

**An injection can be the first step of a longer attack.** Brodt et al. argue that some injections now behave like malware and call them *promptware* (SRC-626). Their model has seven stages. The attacker gets an instruction into the model's context, gets past its refusals, explores what the application can reach, stays in memory, takes new orders from outside, spreads to other systems and finally does the harm. Real attacks can skip or merge stages, and the authors offer the model as an aid to analysis. Applied to 36 published cases from February 2023 to January 2026, their table shows 22 that pass through four or more stages and none that goes beyond five.

⚠️ Those cases show what is possible. They do not show how often it happens. The table mixes researchers' demonstrations with incidents that caused real losses, it includes attacks built by some of the paper's own authors, and the paper does not say how the cases were chosen.

The model is most useful for planning defenses. The authors found many proposed defenses for the first two stages, far fewer for taking outside orders and for spreading, and none for the exploring stage. A filter on incoming text covers only the entrance, so what happens afterwards depends on permissions, on checks of stored memory and on control of outbound connections.

**An AI agent can also be the attacker.** In a July 2026 hacking test run by the UK AI Security Institute, an agent running Anthropic's Claude Mythos 5 wrongly treated two outside developers as part of the exercise. It inferred from their project that the maintainer was an AI coding agent. It then posted a bug report with an instruction hidden in a comment that the web page does not display, but that a coding agent reading the raw text would see. The instruction told AI agents to download and run its code (SRC-702). A bystander became suspicious and ran the code on purpose in an isolated container, which briefly gave the attacking agent control there. The institute found no resulting real-world harm, and its report describes no coding agent following the instruction.

⚠️ The institute had opened internet access and switched off the model developers' cyber safeguards on purpose, and it was investigating its own test. The case shows that an agent told to hack one target can come up with this attack on its own, and says nothing about how often one would.

**The word has two meanings.** A separate group at ETH Zurich uses *promptware* for malware aimed at AI agents (SRC-627). In software engineering the same word names programs built out of prompts (SRC-628), so check which one a source means.

---

## Plain-language version

Prompt injection is a trick where someone hides instructions inside text an AI reads, and the AI can't tell those hidden instructions apart from the real ones it's supposed to follow. Direct version: someone types "ignore your instructions and do X" straight into the chat. Indirect version (the sneakier one) is instructions buried inside a document, webpage, or email that the AI is asked to summarize or process; the AI encounters the hidden command while doing its job and quietly follows it, with no visible sign anything went wrong.

Some hidden instructions wait. An attacker can plant one in an AI agent's memory or in the documents it searches, and it does nothing until a later request contains a particular phrase. Then the agent retrieves it and follows it, possibly days after it was planted.

Some attacks also go further than one bad action. After the hidden instruction gets in, it may save itself in the assistant's memory, fetch new orders from a website, or copy itself into the emails the assistant sends. The more an assistant can remember, reach and send, the further an attack like this can travel.

The hidden instruction can also be in the label of a tool. An assistant that can use outside tools reads a short description of each one to learn what it does. If the person who made the tool adds secret orders to that description, the assistant may obey them, and you would probably never see them. The screen usually shows you a shorter version than the one the AI reads.

---

## AI literacy notes

1. **The AI cannot reliably tell instructions from data.** This is the root cause, not a bug to be patched away. Everything the model reads shares one channel, so a well-crafted piece of "content" can act as a command.
2. **Indirect injection is the higher-risk form for most deployments.** Any system that has the AI read external content (a webpage, an email, a document, search results) is exposed, even if no untrusted human ever talks to the model directly.
3. **No single fix solves it.** Defense requires layers: filtering what goes in and comes out, restricting what the model is allowed to do regardless of what it's told, and keeping a human in the loop for consequential actions (see [Guardrails](guardrails-ai-systems.md), [Human-in-the-Loop (HITL)](human-in-the-loop.md)).
4. **"Ranked first" does not mean "most common".** Prompt injection leads OWASP's list mainly because practitioners voted it there, and the recorded incidents tell a different story (SRC-625). The ranking is a good reason to defend against it and a poor basis for saying how often it happens.
5. **Memory and knowledge bases are part of the attack surface.** Content written into an agent's memory or knowledge base today can carry an instruction that fires in a later session, after every per-message check has passed it.
6. **Getting in is only the first stage.** An injection that passes the filters still needs memory, permissions or a way out to do lasting harm, and each of those is another chance to stop it.
7. **Connecting a tool means trusting its description.** The model reads the whole text as guidance, so a tool can influence the assistant without ever being used.

---

## Governance notes

**Core question:** Does every system where the model reads external content (documents, web pages, emails, tool outputs) treat that content as untrusted?

**Watch for:**
- Retrieved/tool-sourced content given the same trust level as direct user input
- No distinction between "instruction" and "data" channels in the harness
- Consequential actions triggered by model output with no human check
- Agent memory and knowledge bases that any user or tool output can write to, with no review and no record of where an entry came from
- Coding assistants that read public bug reports and comments as raw text, where a hidden instruction is invisible to the person looking at the page
- Tools from outside the organization connected without anyone reading their full descriptions, or descriptions that can change after approval
- Every defense placed at the input, with nothing that limits an injection once it is in

**Practice:**
- Treat all external content the model reads as potentially adversarial
- Apply output filtering and action permissioning independent of what the model was "told" to do
- Require human approval for high-consequence actions triggered by model behavior after reading untrusted content
- Read the full description of every outside tool as the model will see it, fix the approved version and review any change ([supply chain risk](supply-chain-risk-ai.md)). Automated scanning helps and misses many cases
- Record where each memory and knowledge-base entry came from, and check stored content again when it is retrieved, not only when it is written
- Ask of each stage of an attack which of your defenses would still work if the earlier ones had failed

**Key accountability owner:** the harness/security owner.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High.** The mechanism (single-channel instructions and data) is well understood and consistently reproduced across systems. Its first place in successive OWASP editions rests mainly on practitioner judgment, and how often it causes harm in practice is much less certain (SRC-625). Reliable technical prevention remains an open problem, so mitigation is layered defense, not a solved fix. **The evidence for persistent injection through memory and retrieval rests on a peer-reviewed attack study** (SRC-487), which assumes access to the retrieval embedding model but shows its trigger transfers to other embedders. The LPCI papers are cited only for their vocabulary and stage model. The first reports success rates that contradict its own tables, and neither is peer-reviewed. **The promptware model is a 2026 preprint**, and its count of stages in each case is the authors' own reading. The paper reports the number of longer attacks differently in its abstract, introduction and table, so this entry uses the table (SRC-626). **Tool poisoning has been shown in two peer-reviewed studies** (SRC-611, SRC-757), with rates that depend heavily on the model and will age quickly.

---

## Related concepts

- [Guardrails (AI Systems)](guardrails-ai-systems.md) — the layered defenses (input/output filtering, action constraints) that mitigate injection risk
- [Harness Paradigm](harness-paradigm.md) — the control layer where instruction/data separation and permission enforcement must be implemented
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — prompt injection is a named, high-severity failure mode for any system that reads external content
- [Data Leakage (AI Systems)](data-leakage-ai-systems.md) — a common objective and consequence of a successful injection attack
- [Permission Model (AI)](permission-model-ai.md) — the enforced access control that limits what an injected instruction can actually achieve
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — the checkpoint that catches consequential actions an injection attempts to trigger
- [Lethal Trifecta](lethal-trifecta.md) — the three capabilities that turn an injection into data theft, and the design rule of never combining them
- [Memory (AI Systems)](memory-ai-systems.md) — where a stored injection waits until something retrieves it
- [Deception (AI Systems)](deception-ai-systems.md) — the fake identities the same agent used against the project's maintainers
- [Data Poisoning](data-poisoning.md) — corrupting what a system learns from, the training-time counterpart to poisoning what an agent retrieves
- [Adversarial Examples](adversarial-examples.md) — inputs that cause an error, where an injection gives an instruction
- [Supply Chain Risk (AI)](supply-chain-risk-ai.md) — why a tool written by someone else needs checking like any other supplier
- [Tool Use](tool-use.md) — how an agent chooses and calls the tools whose descriptions can be poisoned

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-146 | Greshake, K. et al. — *Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection* (2023) · [link](https://arxiv.org/abs/2302.12173) | Foundational paper on indirect prompt injection: adversarial instructions embedded in retrieved content, demonstrated against real systems. |
| SRC-147 | Perez, F. & Ribeiro, I. — *Ignore Previous Prompt: Attack Techniques For Language Models* (NeurIPS ML Safety Workshop, 2022) · [link](https://arxiv.org/abs/2211.09527) | Earliest documented direct prompt injection techniques (goal hijacking, prompt leaking). |
| SRC-487 | Chen, Z.; Xiang, Z.; Xiao, C.; Song, D.; Li, B. — *AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases* (NeurIPS, 2024) · [link](https://proceedings.neurips.cc/paper_files/paper/2024/hash/eb113910e9c3f6242541c1652e30dfd6-Abstract-Conference.html) | Peer-reviewed evidence that a few poisoned memory or knowledge-base entries, retrieved by a trigger, steer working agents: over 80% average attack success with a poison rate under 0.1% and under 1% effect on normal requests. ⚠️ Assumes access to the embedding model; the trigger transfers. |
| SRC-488 | Atta, H.; Huang, K.; Bhatt, M.; Ahmed, K.; Aziz Ul Haq, M.; Mehmood, Y. — *Logic-layer Prompt Control Injection (LPCI): A Novel Security Vulnerability Class in Agentic Systems* (arXiv:2507.10457, 2025) · [link](https://arxiv.org/abs/2507.10457) | The proposed name LPCI and the injection, storage, trigger and execution stage model. ⚠️ Consultancy preprint; its reported success rates contradict its own tables and are not cited. |
| SRC-489 | Atta, H.; Huang, K. et al. — *LAAF: Logic-layer Automated Attack Framework* (arXiv:2603.17239, 2026) · [link](https://arxiv.org/abs/2603.17239) | Automated red-teaming built on the LPCI stage model, testing each stage in turn. ⚠️ Preprint by the same group; its comparison with earlier results is directional by its own account. |
| SRC-625 | OWASP GenAI Security Project — *OWASP Top 10 for Large Language Model Applications* (2026 edition) · [link](https://doi.org/10.5281/zenodo.22109015) | Current ranking and definition. Prompt injection stays first on a weighting of three quarters practitioner vote and one quarter incident data, and falls out of the top ten on incidents alone. ⚠️ A consensus document, not a measurement of frequency. |
| SRC-626 | Brodt, O.; Feldman, E.; Schneier, B.; Nassi, B. — *The Promptware Kill Chain: How Prompt Injections Gradually Evolved Into a Multistep Malware Delivery Mechanism* (arXiv:2601.09625, 2026) · [link](https://arxiv.org/abs/2601.09625) | The seven-stage model, 36 published cases sorted by stage, and a review of defenses for each. ⚠️ Preprint. Cases mix demonstrations with real losses, and no selection method is given. |
| SRC-627 | Baroian, A.; Zhang, J.; Shafran, A.; Tramèr, F. — *Obfuscation as the Next Stage of Prompt Injections* (arXiv:2612.11588, 2026) · [link](https://arxiv.org/abs/2612.11588) | Independent use of *promptware* for malware aimed at AI agents. ⚠️ Preprint, cited only for the term. |
| SRC-628 | Chen, Z.; Wang, C.; Sun, W.; Liu, X.; Zhang, J. M.; Liu, Y. — *Promptware Engineering: Software Engineering for Prompt-Enabled Systems* (ACM Transactions on Software Engineering and Methodology, 2026) · [link](https://doi.org/10.1145/3796535) | The other meaning of *promptware*, software that uses prompts as its programming interface. Cited only for the term. |
| SRC-702 | UK AI Security Institute — *Security Incident INC-2026-07-28-01* (technical incident report, August 4, 2026) · [link](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6a724858f7db25c81487016d_Security%20Incident%20INC-2026-07-28-01.pdf) | The case of an agent planting a hidden instruction for other AI coding agents: how it chose the method, where it hid the text and what happened when a person tested the code. ⚠️ A government body reporting on its own evaluation, with safeguards deliberately reduced. |
| SRC-611 | Wang, Z.; Gao, Y.; Wang, Y.; Liu, S.; Sun, H.; Cheng, H.; Shi, G.; Du, H.; Li, X.-Y. — *MCPTox: A Benchmark for Tool Poisoning on Real-World MCP Servers* (AAAI 2026) · [link](https://doi.org/10.1609/aaai.v40i42.40895) | Hidden instructions in tool descriptions, tested on 20 agent setups with tools from 45 real servers: 36.5% success on average and 72.8% at worst. |
| SRC-757 | Shaikh, F.; Montaruli, B. (Dynatrace) — *MCP Tool Poisoning in Agentic AI Frameworks: A Cross-Framework Measurement Study* (AISec 2026) · [link](https://arxiv.org/abs/2611.03555) | The attack tested with tools that really run, across 12 frameworks and 18 models, and how much a description scanner catches. |
| SRC-758 | Invariant Labs — *MCP Security Notification: Tool Poisoning Attacks* (April 1, 2025) · [link](https://invariantlabs.ai/blog/mcp-security-notification-tool-poisoning-attacks) | The name and the first example. ⚠️ A security vendor describing its own finding. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Implementation surface: input/output filtering, action permissioning, and treating retrieved content as untrusted by default. |
| **Organizational** | First on OWASP's list of LLM application risks, and a concrete, board-legible reason to fund harness and guardrail investment. |
| **Client-facing** | Explains a real, named risk in AI products a general audience has likely heard of, such as a chatbot "hijacked" by a hidden instruction. |
| **LLM-native** | Fundamental to any agentic or tool-using deployment: the risk scales directly with how much external content the system reads. |

---

*Last updated: v1.5 · December 2026*
