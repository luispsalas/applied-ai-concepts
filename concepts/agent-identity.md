<!--meta
category: Human Oversight
short: How a system can tell which AI agent is acting, prove it, and trace whose authority the agent is using
aliases: [agentic identity, AI agent identity, non-human identity for agents, delegated authority, on-behalf-of access, agent authentication, agent credentials, agentic consent, consent fatigue]
tags: [Security, Agents]
established: emerging
-->
[Applied AI Concepts](../README.md) › [Human Oversight](../glossary/categories.md#human-oversight) › Agent Identity

# Agent Identity

> **Term status — Emerging.** Real and in use, but definitions still vary between sources. See the confidence level for what is unsettled.

## One-line essence
How a system can tell which AI agent is acting, prove it, and trace whose authority the agent is using.

---

## Technical definition

An [AI agent](ai-agent.md) that reads mail, changes records or places orders has to present itself to other systems. **Agent identity** is what those systems can check about it. It answers three questions:

| Question | What answers it |
|---|---|
| **Which agent is this?** | A unique identifier, and a credential that proves the agent controls it |
| **Who is it acting for?** | A record of the person or system that delegated authority to it |
| **What was it allowed to do?** | The scope and time limit of that delegation, which the [permission model](permission-model-ai.md) decides |

An identifier alone proves nothing, because anyone can copy a name. An IETF working group draft requires each agent to have a unique identifier tied to a cryptographic credential, and recommends credentials that expire quickly. It calls fixed API keys unsuitable, since they say nothing about who holds them and tend to last a long time. It also says the language model itself must never have access to the credentials, so that a [prompt injection](prompt-injection.md) cannot talk it into revealing them.

**Impersonation and delegation look alike from the outside.** When an agent uses a person's login, every system it touches records that person. The OpenID Foundation's 2025 whitepaper says agents often work this way today, and that it leaves a gap in accountability. With delegation, the access token names both the person who gave the authority and the agent that is using it. The log can then show who asked and what acted.

**Researchers proposed this before the standards work began.** Chan et al. (ACM FAccT, 2024) listed agent identifiers among three ways to see where agents are used and by whom, along with monitoring and activity logs, and warned that such measures can harm privacy and concentrate power. South et al. (ICML, 2025) proposed extending the login standards already in use, OAuth 2.0 and OpenID Connect, so that a person can delegate limited authority to an agent and the chain stays traceable.

**Agents strain identity systems built for people and ordinary software.** Four problems recur in the sources:

- **Chains.** An agent can hand work to another agent, which can hand it on again. Each step should carry less authority than the one before, and the last system in the chain should be able to trace the request back to a person. Without that, permissions can accumulate along the way, which is a form of privilege escalation.
- **Switching an agent off.** Cancelling the first agent's access does not automatically reach the agents it delegated to. The OpenID paper calls this largely unsolved. It also separates ending an agent's current access from removing its identity for good, since a forgotten identity can be used again.
- **Shared agents.** An agent in a team channel serves several people with different rights. The OpenID paper found no widely used protocol for this.
- **Agents that use a browser.** They click through the same pages as the person whose session they are in, so the site may have no way to tell them apart.

**Approval has limits as a control.** Asking a person to approve each action stops working when there are too many requests, because people begin to approve by reflex. This is called *consent fatigue*, and both the OpenID paper and people who commented to NIST raise it. The alternatives they propose are limits set in advance, with a person asked only about unusual or high-risk actions.

There is a second weakness when the agent can reach the approval screen itself. Hossen (2026, preprint) placed a short note on a page that a browser agent was reading. In all 73 undefended attack runs the agent granted access or registered an address that its task had not named. In 92 runs with a harmless note, it never did. The author's remedy is to have the service check each request against what the task allows. The IETF draft adds that a confirmation shown in the agent's own interface is not enough by itself, and suggests asking the person through a separate channel such as their phone.

**A verified agent can still overstep.** Zhang et al. (2026, preprint) ran 286 tasks with four models and recorded actions outside the user's authorization in 19.2% of 6,864 runs. Ordinary pressures in the task led to this more often than malicious instructions did, at 23.5% against 17.6%. Identity shows who acted. Keeping the action within bounds still depends on permissions enforced where the action runs.

**The phrase has a second meaning.** Some researchers use *agent identity* for whether an agent stays consistent as the same character over time (Perrier and Bennett, 2025). This wiki covers that subject under [persona drift](persona-drift.md).

---

## Plain-language version

Imagine hiring an assistant and giving them your own ID badge. Every door they open is recorded as you. If something goes missing, the record says you did it, and you cannot take the badge back without locking yourself out too.

The better way is to give the assistant their own badge. It shows who they are and that they work for you, it opens only the doors they need, and it stops working when the job ends.

AI agents need the same thing. Many are still set up with a person's own login, which is quick and leaves no clear record of who did what. It gets harder when one agent passes work to another, because someone has to be able to follow the trail back to a person.

A badge does not make anyone behave well. It tells you who was there, which is what you need in order to set limits, investigate a problem and switch the right agent off.

---

## AI literacy notes

1. **Sharing your password with an agent makes its actions look like yours.** Where a service offers a "connect" or "authorize" screen, use that instead, because it can limit what the agent gets and be cancelled separately.
2. **Read what a consent screen grants.** It may give lasting access to far more than today's task needs.
3. **An agent should not be able to approve its own requests.** If it works inside your signed-in browser, it may be able to press the approval button.
4. **Finishing a task does not end the access.** Review connected apps and agents from time to time, and remove the ones you no longer use.
5. **A known agent is not the same as a safe one.** Identity tells you who acted, and says nothing about whether the action was right.

---

## Governance notes

**Core question:** For any action an agent took last month, can we name the agent, the person it acted for, and the authority it used?

**Watch for:**
- Agents running under an employee's account or a shared service account
- Fixed API keys stored in prompts, configuration files or an agent's memory
- Logs that show the user and leave out the agent
- Agents that start other agents with their full permissions passed along
- Agents whose owner has left or whose project has ended, and that still have access
- Approval requests so frequent that nobody reads them

**Practice:**
- Keep an inventory of agents, each with a named human owner, a purpose and an end date
- Give each agent its own identity, with short-lived credentials kept out of the model's reach
- Prefer delegated access that records both the person and the agent
- Reduce authority at every handoff between agents, and record the chain in the [audit trail](audit-trail-ai.md)
- Reserve [human approval](human-in-the-loop.md) for high-risk actions, and collect it somewhere the agent cannot act
- Rehearse switching an agent off, including any agents it started, and confirm that access really ended
- Decide how much agent activity to record about the people behind it, since traceability can also become tracking

**Key accountability owner:** the identity and access management lead, jointly with the business owner of each agent.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High that agents need an identity separate from their user's.** The OpenID Foundation, the IETF draft and nearly everyone who commented to NIST agree on this, and it follows from long-standing access control practice. Two peer-reviewed papers argue the same. Both propose measures and do not test them in use, and the lead author of one also led the OpenID paper.

**Low on how it will be done.** No final standard for agents was found as of December 2026. NIST has published a concept paper and a summary of more than 600 responses, and it plans a draft project description next. Most commenters wanted to build on existing identity standards, with no agreement on the technical means. The IETF text is a work in progress that expires in March 2027 unless it is renewed, and it can change.

**Medium on the two experiments.** Both are 2026 preprints in test environments. In the authorization study, models built the tasks and judged many of the results, and people reviewed a sample of 35 tasks. The consent study used one open-source browser agent with two models. Neither shows how often these failures happen in real use.

**The term is `emerging`** because sources disagree on what belongs in an agent's identity. Some stop at the running software. Others add the underlying model, the owner and the authority held at that moment.

---

## Related concepts

- [Permission Model (AI)](permission-model-ai.md) — what the agent may do, once it is known which agent is asking
- [AI Agent](ai-agent.md) — the kind of system that needs an identity of its own
- [Audit Trail (AI)](audit-trail-ai.md) — the record that identity makes readable, with the agent and the person both named
- [Accountability (AI Systems)](accountability-ai-systems.md) — the human answerability that a traceable chain supports
- [Multi-Agent Systems](multi-agent-systems.md) — where authority passes from one agent to the next
- [Agent Interoperability (A2A)](agent-interoperability-a2a.md) — agents of different organizations meeting, where each must prove who it is
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — approval by a person, which consent fatigue weakens
- [Prompt Injection](prompt-injection.md) — how an outsider can borrow an agent's legitimate authority
- [Persona Drift](persona-drift.md) — the other sense of agent identity, staying in character

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-629 | South, T. (lead ed.) et al. (OpenID Foundation) — *Identity Management for Agentic AI: The New Frontier of Authorization, Authentication, and Security for an AI Agent World* (2025) · [link](https://arxiv.org/abs/2510.25819) | Impersonation against delegation, chains of agents, revocation, shared agents, browser agents and consent fatigue. ⚠️ Whitepaper, not peer-reviewed. Written with support from WorkOS, an identity vendor. |
| SRC-689 | Chan, A.; Ezell, C.; Kaufmann, M. et al. — *Visibility into AI Agents* (ACM FAccT, pp. 958–973, 2024) · [link](https://doi.org/10.1145/3630106.3658948) | Agent identifiers as one of three ways to see where agents are used, with the risks to privacy and concentration of power. Peer-reviewed. Abstract read. |
| SRC-690 | South, T.; Marro, S.; Hardjono, T. et al. — *Position: AI Agents Need Authenticated Delegation* (ICML, PMLR 267, pp. 82211–82231, 2025) · [link](https://arxiv.org/abs/2501.09674) | A way to extend existing login standards so that a token shows who delegated what to an agent. ⚠️ A peer-reviewed position paper whose lead author also led SRC-629. Abstract read. |
| SRC-630 | Kasselman, P.; Lombardo, J.; Rosomakho, Y.; Campbell, B.; Steele, N.; Parecki, A. (IETF WIMSE Working Group) — *AI Identity Management System* (draft-ietf-wimse-aims-00, 2026) · [link](https://datatracker.ietf.org/doc/draft-ietf-wimse-aims/) | Identifiers, short-lived credentials, why fixed API keys are unsuitable, keeping credentials away from the model, and approval outside the agent's own interface. ⚠️ Work in progress that expires March 19, 2027. Authors work for identity, security, cloud and AI companies. |
| SRC-631 | NIST National Cybersecurity Center of Excellence — *Summary of Comments on the Concept Paper (Software and AI Agent Identity and Authorization)* (2026) · [link](https://pages.nist.gov/nccoe-ai-identity/summary-of-comments.html) | What more than 600 responses agreed and disagreed on, including the need for distinct agent identities, chains of delegation and consent fatigue. ⚠️ Reports what commenters said and is not NIST guidance. NIST states that it was edited with an AI tool. |
| SRC-632 | Booth, H.; Fisher, W.; Galluzzo, R.; Roberts, J. (NIST) — *Accelerating the Adoption of Software and Artificial Intelligence Agent Identity and Authorization* (draft concept paper, 2026) · [link](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd) | The official framing of the problem, which asks how existing identity standards apply to agents. ⚠️ A draft that asks questions and gives no guidance. |
| SRC-633 | Zhang, Z.; Li, F. M.; Huang, Z.; Li, T. — *Act on Your Behalf, Beyond Your Authorization: Benchmarking LLM Agent Authorization Alignment* (arXiv:2610.27548, 2026) · [link](https://arxiv.org/abs/2610.27548) | How often agents went past the authorization they were given, and that ordinary pressure caused it more than attacks. ⚠️ Preprint. Models built the tasks and judged many results. |
| SRC-634 | Hossen, M. I. (University of Tennessee at Chattanooga) — *The Agent Clicks Approve: Injected Page Text Makes Browser Agents Authorize Access the Task Never Named* (arXiv:2610.15138, 2026) · [link](https://arxiv.org/abs/2610.15138) | A browser agent led by page text to approve access, with a harmless-note comparison. ⚠️ Preprint, one agent framework and two models in a testbed. |
| SRC-635 | Perrier, E.; Bennett, M. T. — *Agent Identity Evals: Measuring Agentic Identity* (arXiv:2507.17257, 2025) · [link](https://arxiv.org/abs/2507.17257) | The other meaning of the phrase, an agent staying the same over time. Cited only for the term. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Give agents their own short-lived credentials, keep them out of the model's context, and pass less authority at every handoff. |
| **Organizational** | An agent on an employee's login leaves a record that names the wrong actor. An inventory with owners and end dates is the first fix. |
| **Client-facing** | Explains why a service asks to connect an agent instead of taking a password, and why that is safer. |
| **LLM-native** | Knowing which agent acted is separate from knowing that it acted within its limits. |

---

*Last updated: v1.1 · December 2026*
