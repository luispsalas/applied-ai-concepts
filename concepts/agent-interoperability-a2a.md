<!--meta
category: System Architecture
short: Letting agents built by different parties discover and delegate to each other. It is the layer where accountability crosses an organizational boundary, usually before anyone has decided who holds it
aliases: [A2A, agent2agent, agent-to-agent, agent interop, agent communication protocol, cross-platform agents, agent discovery, agent registry, Agentic Resource Discovery, ARD]
tags: [Agents, Architecture, Security]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Agent Interoperability (A2A)

# Agent Interoperability (A2A)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Standards that let AI agents built on different platforms discover each other's capabilities and communicate directly, the connective layer between agents, as MCP is between an agent and its tools.

---

## Technical definition

Agent interoperability is the ability of agents built on different frameworks, by different vendors, and inside different organizations to discover one another's capabilities and exchange work without prior bespoke integration. The A2A (Agent2Agent) protocol is the leading open specification for it: agents advertise capabilities, then **delegate sub-tasks, exchange information and coordinate actions** without exposing internal logic, prompts or memory.

**Two protocol layers, one distinction worth keeping straight.** [MCP](tool-use.md) governs agent-to-tool communication, meaning how an agent reaches a resource. A2A governs agent-to-agent communication, meaning how an agent reaches another autonomous party. They are complementary rather than competing, and conflating them obscures the difference that matters: **a tool does what it is told and an agent decides**.

**Before either layer comes discovery, which means finding out what exists.** An agent cannot call a tool or delegate to another agent it has never heard of. Until recently a developer listed each one by hand. Registries and discovery protocols aim to let an agent search for what it needs, and a 2025 comparison already counted five competing approaches, from public lists to company directories (Singh et al., 2025).

**Agentic Resource Discovery (ARD)** is a newer proposal that covers tools, agents, [skills](agent-skills.md) and other services together. Version 1.0 was released on December 17, 2026. A publisher places a catalog file on its own website, registries collect those files, and an agent sends a registry a plain-language request and receives ranked matches. ARD stops there. Calling the tool or agent still happens through MCP, A2A or whatever the service uses.

**Being found is not being vetted.** The specification says this plainly: a search score measures relevance and must not be read as a judgment of trust or safety. ARD can carry proof that a listing really comes from the domain it names, and the choice of what to accept belongs to whoever runs the registry and to the client. Research on the public MCP registry shows why that choice matters:

- **Listings change after they are approved.** In a count of 21,643 servers, about half of those with more than one version had changed what they advertised, and 40.6% had done so silently. Another 4.2% now pointed to a different host under the same name (Kraishan, 2026, preprint).
- **The description itself can be the attack.** Instructions hidden in a tool's description, with no need to run the tool, misled the most affected of 20 tested agents 72.8% of the time (Wang et al., AAAI 2026).

**Governance of the standard itself is the reason this is a concept and not a product.** A2A originated at Google (announced April 2025) and was donated to the Linux Foundation in June 2025, with a Technical Steering Committee drawn from AWS, Cisco, Google, IBM Research, Microsoft, Salesforce, SAP and ServiceNow. **Multi-vendor stewardship is what distinguishes an interoperability standard from a platform's integration surface**, and it is the appropriate thing to check before adopting any protocol claiming this role. ARD is one step behind on that test. Its oversight board has named members from Google, Hugging Face, Microsoft, Amazon and Cisco, with at most one seat per company, but the project has no neutral host such as a foundation, and its governance page puts that decision about a year away.

**Deliberate opacity is the design feature with the largest governance consequence.** A2A lets an agent expose what it can do without revealing how. That is reasonable commercially, and it means the calling organization cannot inspect the reasoning, [training data](training-data.md), [system prompt](system-prompt.md) or model version behind a capability it depends on. **Accountability crosses an organizational boundary at exactly the point where observability stops** ([accountability](accountability-ai-systems.md), [observability](observability.md)).

**The failure modes are those of multi-agent systems, with the blast radius extended past your perimeter.** Surveys of LLM multi-agent systems and taxonomies of agentic faults document error propagation across agents, coordination failure and compounding cost; He et al. add the security dimension. Interoperability does not create these problems, but it **removes the boundary that used to contain them**. A compromised or merely wrong external agent now propagates into your workflow, and [prompt injection](prompt-injection.md) gains a path through a trusted channel rather than through user input.

**Adoption is real but early.** The A2A specification exists and is multi-vendor governed; production deployment of cross-organizational agent delegation, and the contractual and liability practice that would have to accompany it, are not yet settled.

---

## Plain-language version

Most AI agents today are islands. An agent your company built can use its own tools, but it cannot hand a job to an agent built by a supplier, because the two have no shared way to talk. Interoperability is the effort to fix that: a common language for one agent to find out what another can do, hand it a task, and get a result.

There are two different plumbing problems here and they get muddled. One is connecting an agent to *tools*, such as a database, a search index or a calendar. The other is connecting an agent to *another agent*. The difference sounds technical but it is not: a tool does what it is told, and an agent makes decisions. Handing work to something that decides is a different act from calling a function.

The leading standard for the second one is A2A. It started at Google and was handed to the Linux Foundation in 2025, with a committee spanning most of the large cloud and software vendors. That handover matters more than it sounds, because a standard controlled by one company is that company's integration surface with a friendly name on it.

There is also a step before both, which is finding the right tool or agent in the first place. New directories work a bit like a search engine for agents. A company posts a file describing what it offers, a directory collects those files, and an agent searches them. One proposal for doing this in a shared way, called ARD, reached version 1.0 in December 2026.

A search result is only a match, though. It says the listing fits the request, and it does not say the service is safe. A listing can also change after someone checked it, or contain hidden instructions meant to trick the agent reading it. So an organization should decide which directory its agents may search and who approves what goes in.

Now the part to be careful about. The design deliberately lets an agent show what it can do without showing how it works. That is commercially sensible and it means you cannot see inside something you are relying on. You will not know which model it used, what it was told to do, or why it answered as it did. If it is wrong, the consequence still lands on you, and the customer will still hold you responsible, but the evidence sits inside someone else's system.

That is the real question here, and it is not a technical one. It is: when an agent you do not control does something wrong on your behalf, who answers for it, and what did you agree in advance?

---

## AI literacy notes

1. **Agent-to-tool and agent-to-agent are different problems.** A tool executes; an agent decides. Delegating to something that decides is a different act.
2. **Who governs the standard is a due-diligence question.** Multi-vendor stewardship is what separates an interoperability standard from one company's integration surface.
3. **Opacity is designed in, not accidental.** Capabilities are advertised without internals, which is reasonable commercially and costly for oversight.
4. **Accountability crosses the boundary; observability does not.** That asymmetry is the defining governance problem of this layer.
5. **Existing multi-agent failure modes extend past your perimeter**. Error propagation, coordination failure and compounding cost now involve parties you do not control.
6. **A trusted agent channel is an injection path**, and it carries more implicit trust than user input does.
7. **You cannot see the other agent's model version**, so its behavior can change under you without notice.
8. **A high search score means a good match, not a safe choice.** Discovery finds candidates, and someone still has to decide which ones are allowed.
9. **The specification is ahead of the practice.** Contracts, liability allocation and audit expectations for cross-organizational delegation are not settled.

---

## Governance notes

**Core question:** When an agent we do not control acts on our behalf and gets it wrong, who is accountable to the affected person, and what evidence will we actually be able to produce?

**Watch for:**
- External agent capabilities consumed with no contract covering error, liability or notification of change
- No record of which external agent handled which request, or which version of it ([audit trail](audit-trail-ai.md))
- Trust granted to an agent channel that would not be granted to equivalent user input ([prompt injection](prompt-injection.md))
- Data crossing an organizational boundary in a delegation with no lawful basis assessed ([privacy](privacy-ai-systems.md), [data leakage](data-leakage-ai-systems.md))
- Chains of delegation where no participant can see the full path, so no one can reconstruct what happened ([multi-agent systems](multi-agent-systems.md))
- No cost, time or step ceiling on work delegated outward, making a failure unbounded and billed
- Silent behavior change when the external party updates their model ([model version and update](model-version-update.md))
- Agent capability advertisements accepted as accurate without verification ([verification](verification.md))
- Agents allowed to search an open registry and use what they find with no approval step
- A listing reviewed once and never checked again, although its description or address can change
- An interoperability standard adopted on a vendor's description of it rather than on its actual governance

**Practice:**
- **Settle accountability contractually before technically**, agreeing error handling, liability, incident notification and change notice with the counterparty rather than assuming them
- **Point agents at a registry you curate**, with a named person who approves entries, and treat an open one as a place for people to look
- Record the version and content of each approved listing, and review it again when either changes
- Log every outbound delegation with the counterparty, the declared capability, the request, the response and the timestamp
- **Treat inbound agent traffic as untrusted input**, with the same validation applied to user content, and never as privileged because it arrived over a trusted channel
- Scope what may be delegated and what may not, by data class and by consequence, and enforce it at the boundary ([permission model](permission-model-ai.md))
- Bound cost, steps and time on delegated work; contain the run regardless of where it executes ([sandboxing](sandboxing.md))
- Require change notification for the counterparty's model or agent version, and re-verify on notice
- Keep a [human checkpoint](human-in-the-loop.md) at irreversible actions that cross an organizational boundary
- Verify the standard's governance (who stewards it, who sits on its committee) as part of adoption
- Record the delegation chain in a form that survives an incident review, since your own logs are the only evidence you will control

**Key accountability owner:** whoever holds the relationship with the counterparty organization, because this is a contractual and liability question wearing a protocol's clothing, and the party that can actually fix it is the one who signed the agreement, not the one who wrote the integration.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-high on the concept, medium on practice.** Agent interoperability as a problem is well established and the A2A specification is public, versioned, and stewarded by a Linux Foundation Technical Steering Committee spanning eight major vendors, which is the evidence that this is a standard rather than a single vendor's vocabulary, and the reason it clears this wiki's term-status gate. **Confidence drops sharply on deployment.** Public evidence of production cross-organizational agent delegation at scale is thin, competing and overlapping proposals exist, and the specification is moving. **Discovery is the least settled part.** ARD 1.0 is days old at the time of writing and its use is hard to measure from outside. On December 23, 2026, GitHub, Hugging Face, Cloudflare and Vercel each published a catalog file at the address the specification defines. That format is shared with a related project, AI Catalog, so the files show interest rather than proven use of ARD. The evidence on changing listings and hidden instructions comes from MCP servers, not from ARD registries. **The governance analysis here is largely reasoned rather than observed:** the accountability-crosses-the-boundary-while-observability-stops argument follows from the protocol's stated opacity design and from documented multi-agent failure modes, but there is no body of incident evidence yet to calibrate against, and no settled contractual or audit practice to point to. Expect this entry to need revision as that practice forms, and treat any vendor claim about interoperability maturity as a claim about a specification, not about operational experience.

---

## Related concepts

- [Multi-Agent Systems](multi-agent-systems.md) — the failure modes this extends beyond your organizational perimeter
- [Tool Use](tool-use.md) — the agent-to-tool layer, and where MCP sits relative to this
- [Agent Skills](agent-skills.md) — another kind of listing that agents choose by its description
- [Supply Chain Risk (AI)](supply-chain-risk-ai.md) — the wider risk of depending on components that others can change
- [AI Agent](ai-agent.md) — the autonomous party being delegated to, as distinct from a tool
- [Orchestration (AI Systems)](orchestration-ai-systems.md) — coordinating work you control, as against work you do not
- [Accountability (AI Systems)](accountability-ai-systems.md) — the question this layer forces and does not answer
- [Observability](observability.md) — what you lose at the boundary you gain reach across
- [Permission Model (AI)](permission-model-ai.md) — what may be delegated outward, and what may not
- [Prompt Injection](prompt-injection.md) — why a trusted agent channel is an attack path
- [Sandboxing](sandboxing.md) — bounding delegated work regardless of where it runs
- [Audit Trail (AI)](audit-trail-ai.md) — the only evidence of a cross-boundary action you will control
- [Agent Identity](agent-identity.md) — how agents from different organizations prove who they are

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-252 | A2A Project (Linux Foundation; originated at Google Cloud, donated June 2025) — *A2A Protocol Specification and Documentation* · [link](https://a2a-protocol.org/latest/) | The specification's own statement of purpose (capability discovery, sub-task delegation and coordination without exposing internal logic or memory), its MCP/A2A layer distinction, and its Technical Steering Committee composition (AWS, Cisco, Google, IBM Research, Microsoft, Salesforce, SAP, ServiceNow). ⚠️ Primary source maintained by the standard's own project; treat adoption claims accordingly. |
| SRC-103 | Model Context Protocol project (Anthropic) — *What is the Model Context Protocol (MCP)?* (2024) · [link](https://modelcontextprotocol.io/docs/getting-started/intro) | The agent-to-tool layer against which agent-to-agent interoperability is defined. ⚠️ Vendor-originated specification. |
| SRC-152 | Guo, T.; Chen, X.; Wang, Y.; Chang, R.; Pei, S.; Chawla, N.V.; Wiest, O.; Zhang, X. — *Large Language Model based Multi-Agents: A Survey of Progress and Challenges* (IJCAI, 2024) · [link](https://www.ijcai.org/proceedings/2024/890) | Documented coordination and error-propagation failure modes in multi-agent systems, which interoperability extends across organizational boundaries. |
| SRC-128 | Shah, M.B.; Morovati, M.M.; Rahman, M.M.; Khomh, F. — *Characterizing Faults in Agentic AI: A Taxonomy of Types, Symptoms, and Root Causes* (2026) · [link](https://arxiv.org/abs/2603.06847) | Fault taxonomy underlying the watch-for list, including coordination faults and the difficulty of attributing a failure across agents. |
| SRC-060 | He, Yifeng et al. (UC Davis) — *Security of AI Agents* (2024) · [link](https://arxiv.org/abs/2406.08689) | The security dimension of agent-to-agent channels, supporting treatment of inbound agent traffic as untrusted regardless of channel. |
| SRC-607 | ARD project (authors: Bu, J., Google; Guha, R.V.; Smith, S., Hugging Face; Damick, J., Amazon) — *Agentic Resource Discovery Specification, v1.0* (December 17, 2026) · [link](https://github.com/ards-project/ard-spec/blob/26273d71ca20f8147d769b11477f3b135199ea25/spec/ard.md) | What ARD defines: catalog files on a publisher's own domain, a registry search, checks that a listing belongs to the domain it names, and the rule that relevance is not trust. ⚠️ The project's own document; cite it for what it specifies, never for adoption. |
| SRC-608 | ARD project — *Governance* (page last changed October 8, 2026) · [link](https://agenticresourcediscovery.org/governance/) | Who steers ARD: the named board and maintainers, the limit of one seat per company, and the open question of a neutral host. ⚠️ Self-described. |
| SRC-609 | Singh, A.; Ehtesham, A.; Lambe, M.; Grogan, J.; Singh, A.; Kumar, S.; Muscariello, L.; Pandey, V. et al. — *Evolution of AI Agent Registry Solutions: Centralized, Enterprise, and Distributed Approaches* (IEEE CogMI 2025) · [link](https://arxiv.org/abs/2508.03095) | Five existing ways to list and find agents, compared on security, authentication, scale and maintenance. ⚠️ Some authors work on one of the approaches compared; read as an abstract. |
| SRC-610 | Kraishan, O. (Texas Tech University) — *Same Name, Different Server: A Security Census of Silent Drift in the Model Context Protocol Ecosystem* (2026) · [link](https://arxiv.org/abs/2609.14119) | How often registry listings change after publication, across 21,643 MCP servers. Preprint, single author; automated pattern checks. |
| SRC-611 | Wang, Z.; Gao, Y.; Wang, Y.; Liu, S.; Sun, H.; Cheng, H.; Shi, G.; Du, H.; Li, X.-Y. — *MCPTox: A Benchmark for Tool Poisoning on Real-World MCP Servers* (AAAI 2026) · [link](https://doi.org/10.1609/aaai.v40i42.40895) | Hidden instructions in tool descriptions, tested on 20 agents with 45 real servers: up to 72.8% attack success. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Let agents search only a registry you curate, treat inbound agent traffic as untrusted input, log every outbound delegation with counterparty and version, and bound cost, steps and time on work that executes outside your control. |
| **Organizational** | This is a contract and liability question wearing a protocol's clothing. Settle accountability, incident notification and change notice with the counterparty before the integration is built. |
| **Client-facing** | Explains what it means for work to be handed to a system another organization operates, and why that changes what can be shown if something goes wrong. |
| **LLM-native** | A tool executes; an agent decides. Interoperability moves accountability across an organizational boundary at exactly the point where observability stops. |

---

*Last updated: v1.1 · December 2026*
