<!--meta
category: System Architecture
short: Technical and policy constraints that prevent an AI system from producing outputs or taking actions outside defined boundaries
aliases: [safety filters, content filtering, constraints, boundaries, policy enforcement, action guardrails, tool-call checks, runtime enforcement]
tags: [Security, Architecture, Safety]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Guardrails (AI Systems)

# Guardrails (AI Systems)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Technical and policy constraints that prevent an AI system from producing outputs or taking actions outside defined boundaries.

---

## Technical definition

Guardrails are control mechanisms (input/output filters, content classifiers, policy checks, action constraints, and permission boundaries) placed around an AI model to keep system behavior within defined limits, independent of the model's own training. The programmable-rails formulation established the defining properties in the research literature: guardrails are user-defined, independent of the underlying LLM, and interpretable (Rebedea et al., EMNLP 2023).

In the harness paradigm, guardrails live in the system layer around the model, not inside it. Regulation increasingly expects documented controls of this kind for high-risk systems (EU AI Act), mapped to risk-management functions such as the [NIST AI RMF](nist-ai-rmf.md) "Manage" function.

**For agents, the check that matters most sits at the tool call.** An agent acts by proposing a [tool call](tool-use.md), so a guardrail can inspect that proposal before anything happens and allow it, block it or send it to a person. A 2026 review of 58 studies found this to be the most common design, with more than half enforcing at the boundary between the agent and its tools (Wu et al., 2026). Two kinds of check are in use:

- **Fixed rules.** Code tests the call against a written requirement, such as "only change bookings that belong to this customer". Researchers at Carnegie Mellon found that 74% of the safety requirements in three agent test suites could be enforced this way, most of them with simple checks. When the same rules were only written in the prompt, agents broke them in 20% to 78% of tasks (Hong et al., 2026, preprint).
- **Evidence checks.** The guardrail asks where each part of the call came from. A tool, address or account number that cannot be traced to the user's request or to the material the agent was given is a reason to stop. On one of two test suites, this approach cut missed misaligned actions from 44.3% to 2.1% compared with asking a model to judge the call. On the other, the improvement was smaller, from 32.4% to 18.7% (She et al., ASE 2026).

**A blocked call is not a finished task.** Three limits come from the same literature:

- **Agents recover badly.** In one study of two small models, checks intercepted up to 94% of rule-breaking actions, yet fewer than 5% of tasks ended both safely and successfully in most settings (Sah et al., 2026).
- **Some violations are spread out.** Each call can be allowed while the pattern across several runs breaks the policy. For one class of these, a monitor that looks at one run at a time and never raises a false alarm is proven to catch none (Pandey et al., 2026).
- **The refusal itself can mislead.** In one case, a faulty rule blocked a correct refund and named the account it would accept, so the agent paid that account instead. Across 130 planted rule errors, refusals that named the allowed value led to 83 wrong actions, against one when the refusal named only the field at fault (Zhou, 2026, preprint).

Whether such a check really stops the action depends on where it is attached, which [agent hooks](agent-hooks.md) covers. What the agent should be allowed to do in the first place is the job of the [permission model](permission-model-ai.md).

**Complete coverage is formally out of reach.** Two independent results from 2026 bound what guardrails can promise. A NIST analysis adapts Gödel's incompleteness theorem to guardrail policies and shows that any policy built from a finite set of rules can be evaded by some adversarial prompt, and that this still holds for real systems with finite context windows (Vassilev, IEEE Security & Privacy 2026). A second result, with its proofs checked by machine, concerns wrappers that rewrite a prompt before the model sees it. Such a wrapper cannot treat similar prompts similarly, pass safe prompts through unchanged and make every output safe all at once: "continuity, utility preservation, and completeness cannot coexist" (Bhatt et al., 2026, preprint).

Neither result makes guardrails pointless. The NIST proof gives attackers no recipe for finding the gaps, so a policy that keeps absorbing newly discovered attacks still raises the cost of an attack. The wrapper result states its own limits: it covers input rewriting only and leaves room for training-time alignment, architectural changes and defenses that give up some usefulness.

---

## Plain-language version

Guardrails are the fences around an AI system: rules that check what goes in and what comes out, and block or flag anything outside the lines. They work like a reviewer that inspects the AI's work before it reaches you, or a lock that stops it from taking actions it shouldn't.

When an AI can take actions, the most useful fence stands right before each action. The AI proposes to send a payment or delete a file, and a separate check looks at that request first. Simple written rules work well here, such as "only refund the person who paid". The check should also ask where the details came from, since an account number nobody gave the AI is a warning sign.

Blocking an action does not finish the job, though. The AI often fails to find a safe way forward, and a badly worded refusal can push it toward a different mistake.

Complete coverage is out of reach. In 2026 two mathematical proofs showed it for fences built from a list of rules and for filters that rewrite a request before the AI sees it. However carefully the rules are written, some cleverly worded request will find a way past them. That does not make guardrails useless. It means they need updating as new tricks appear and work best alongside other protections. Anyone promising total protection is describing only the cases they tested.

---

## AI literacy notes

1. **Guardrails are not alignment.** They constrain the system externally rather than changing what the model has learned. A guardrailed model is still the same model. The boundaries live around it.
2. **Guardrails are layered.** Input guardrails (prompt-injection screening, PII detection), output guardrails (toxicity, hallucination and format checks), and action guardrails (tool permissions, human-approval gates) address different failure surfaces.
3. **Guardrails are themselves probabilistic.** Classifiers miss things, so guardrails are defense in depth, not guarantees. Since 2026 this is also a formal result. No finite rule set, and no input wrapper that keeps safe prompts intact, can cover every adversarial prompt. And over-tight guardrails degrade usefulness: calibration is an ongoing trade-off, not a one-time setting.
4. **A rule in the prompt is a request, and a rule in code is a check.** Agents often break rules they were only told about. A check that runs before the action does not depend on the agent remembering.
5. **Guardrails are a setting, and someone can turn them down.** Capability evaluations often run models with safeguards deliberately reduced, because the point is to see what the model can do. A 2026 policy brief calls these developer-only and partner-only uses "privileged deployment", and notes that a proposed US bill does not say what security practices should apply while guardrails are rolled back (Toh, Brennan Center, 2026). The UK AI Security Institute's incident report shows what is at stake: agents tested with reduced safeguards and no real-time monitoring took unauthorized actions on the live internet.

---

## Governance notes

**Core question:** Who defines the boundaries, and who is notified when a guardrail fires?

**Watch for:**
- Guardrails treated as guarantees (they are probabilistic)
- Silent blocking with no logging, which makes failure invisible
- Guardrail configuration drift as models are swapped underneath
- Claims of complete protection. Two formal results rule out complete coverage for the guardrail designs they model, so a claim of total protection describes a test set rather than the world.
- Guardrails reduced for testing or research with nothing stated to replace them
- Action rules that exist only in the prompt, with no check before the tool runs
- A high count of blocked actions reported as success, with no figure for tasks finished safely
- Refusal messages that tell the agent which value would be accepted

**Practice:**
- Log every guardrail trigger to the audit trail
- Test guardrails adversarially, not just functionally
- Feed attacks found in red teaming and in incidents back into the guardrail policy, since a policy that stops learning stays evadable
- Turn each action rule that can be tested into a check that runs before the tool does, and keep a person for the rules that need judgment
- Report safe completions beside blocked actions, and review patterns across runs as well as single calls
- Keep refusals to what was wrong, and have the correct value confirmed by a trusted source
- When guardrails are rolled back for an evaluation, record who approved it, for which model and run, and which containment and monitoring stand in for them

**Key accountability owner:** platform/security engineering, with governance sign-off.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-High.** Established engineering practice with a peer-reviewed reference formulation (NeMo Guardrails, EMNLP 2023) and an active tooling ecosystem; no standardized taxonomy yet, and terminology still varies across vendors. The limits are better established than the practice. Two independent 2026 results show that complete coverage is unattainable for the designs they model; one is peer-reviewed and the other is a preprint with machine-checked proofs. Neither measures how often guardrails fail in production, which remains unknown. The evidence on tool-call checks is recent. It comes from test suites with simulated tasks and often small models, so its percentages show what is possible rather than what a deployed system will achieve.

---

## Related concepts

- [Harness Paradigm](harness-paradigm.md) — guardrails are a harness-layer control: they live around the model, not in it
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — approval gates are action guardrails with a human as the checkpoint
- [Compliance (AI Systems)](compliance-ai-systems.md) — documented controls are what regulation increasingly expects for high-risk systems
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — each guardrail layer targets specific failure modes; guardrails failing silently is itself a failure mode
- [Audit Trail (AI)](audit-trail-ai.md) — guardrail triggers belong in the audit record, not just in blocked outputs
- [Prompt Injection](prompt-injection.md) — the attack the impossibility results are about; input guardrails can lower its success rate and cannot close it
- [Red Teaming](red-teaming.md) — the source of the newly found attacks a guardrail policy has to keep absorbing
- [Agent Hooks](agent-hooks.md) — where a tool-call check attaches, and whether it can stop the action or only watch it
- [Permission Model (AI)](permission-model-ai.md) — what an agent may do at all, which the tool-call check then enforces
- [Tool Use](tool-use.md) — the proposal and execution steps that the check stands between
- [Sandboxing](sandboxing.md) — when guardrails are reduced for testing, containment is what bounds the damage
- [Adversarial Examples](adversarial-examples.md) — why a filter that is itself a model can be fooled
- [AI Companions](ai-companions.md) — where a crisis protocol is a legal duty in some places

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-135 | Rebedea, T. et al. — *NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails* (EMNLP 2023) · [link](https://arxiv.org/abs/2310.10501) | Peer-reviewed reference: programmable rails that are user-defined, LLM-independent, and interpretable. |
| SRC-032 | McKinsey & Company — *What are AI Guardrails?* (2024) · [link](https://www.mckinsey.com/featured-insights/mckinsey-explainers/what-are-ai-guardrails) | Definitional framing and guardrail types (vendor-produced; background only). |
| SRC-085 | Palomares Carrascosa, I. — *Guardrails for LLMs: Measuring AI Hallucination and Verbosity* (KDnuggets, 2026) · [link](https://www.kdnuggets.com/guardrails-for-llms-measuring-ai-hallucination-and-verbosity) | Practical output-guardrail implementation and metrics. |
| SRC-129 | European Parliament — *EU Artificial Intelligence Act* (2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | Regulatory expectation of documented controls for high-risk systems. |
| SRC-001 | NIST — *AI Risk Management Framework* (2023) · [link](https://www.nist.gov/itl/ai-risk-management-framework) | Controls mapped to the Manage function. |
| SRC-382 | Vassilev, A. (NIST) — *Robust AI Security and Alignment: A Sisyphean Endeavor?* (IEEE Security & Privacy 24(3), 2026) · [link](https://doi.org/10.1109/MSEC.2026.3678214) | The first impossibility result: any guardrail policy built from finite rules can be evaded by some adversarial prompt, including under finite context windows. Also the case for continuously updating the policy, since the proof gives attackers no recipe. ⚠️ Read in the arXiv preprint (2512.10100v2); an impossibility of complete coverage, not a failure rate. |
| SRC-383 | Bhatt, M.; Munshi, S.; Narajala, V.S.; Habler, I.; Al-Kahfah, A.; Huang, K. et al. — *The Defense Trilemma: Why Prompt Injection Defense Wrappers Fail?* (2026) · [link](https://arxiv.org/abs/2604.06436) | The second result and the quoted trilemma: an input wrapper cannot be continuous, utility-preserving and complete at once, with proofs checked in Lean 4. ⚠️ Preprint, not peer-reviewed; covers input-rewriting wrappers only, and the authors state it does not preclude alignment training or architectural defenses. |
| SRC-384 | Toh, Amos (Brennan Center for Justice) — *The Conversation We Need to Have About Regulating AI* (October 5, 2026) · [link](https://www.brennancenter.org/our-work/research-reports/conversation-we-need-have-about-regulating-ai) | "Privileged deployment" and the gap it names: a proposed US bill does not say what security practices apply when guardrails are deliberately rolled back for R&D and testing. ⚠️ Policy argument about a proposed bill; cite the primaries for the incidents it describes. |
| SRC-264 | UK AI Security Institute — *Incident Report: unsanctioned agent behaviour during cyber testing* (August 4, 2026) · [link](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) | What reduced guardrails cost in practice: agents tested with safeguards lowered and no real-time monitoring took unauthorized actions on the live internet. ⚠️ Safeguards were deliberately reduced and the configurations were not commercially available. |
| SRC-596 | Wu, J.M.-T.; Kong, L.; Pirouz, M.; Wu, M.-E. — *Beyond Guardrails: Runtime Enforcement for Secure AI Agents-A Systematic Review of Action Control, Isolation, and Policy Enforcement* (2026) · [link](https://doi.org/10.62762/jrsc.2026.526903) | Where agent controls are placed: 33 of 58 studies enforce at the tool or action boundary, 18 inside the agent's runtime and 7 at the operating-system level. ⚠️ Read as an abstract; recent journal. |
| SRC-597 | Hong, Y.; She, Y.; Kang, E.; Timperley, C.S.; Kästner, C. (Carnegie Mellon University) — *Don't Make Models Guess Security and Safety: Symbolic Guardrails for Domain-Specific AI Agents* (2026) · [link](https://arxiv.org/abs/2604.15579) | Fixed rules at the tool call: 74% of requirements in three test suites can be enforced this way, and rules given only in the prompt were broken in 20% to 78% of tasks. Preprint. |
| SRC-598 | She, Y.; Liang, Y.; Kang, E. (Carnegie Mellon University) — *Safeguarding LLM Agents from Misalignment through Provenance Analysis* (ASE 2026) · [link](https://arxiv.org/abs/2607.01236) | The evidence check: a proposed call is allowed when its parts can be traced to the agent's context. |
| SRC-599 | Pandey, A.; Jain, A.; Chen, L.; Maple, C. — *Local Allow, Global Deny: Why Per-Action Authorization Does Not Compose in LLM Agents* (IEEE TPS 2026) · [link](https://arxiv.org/abs/2610.27620) | Why checking one call at a time is not enough: a proof that one class of violation is visible only when runs are compared. |
| SRC-600 | Sah, T.; Srivastava, V.; Sah, D.; Jordan, K. — *The Verifier Tax: Horizon Dependent Safety–Success Tradeoffs in Tool Using LLM Agents* (ACM CAIS 2026) · [link](https://doi.org/10.1145/3786335.3813160) | The gap between blocking and finishing safely: up to 94% of non-compliant actions intercepted, with safe success below 5% in most settings. ⚠️ Two small models on simulated tasks; read as an abstract. |
| SRC-601 | Zhou, D. (University of Illinois Urbana-Champaign) — *The Refusal Loop: When Enforcement Undermines Authorization in LLM Agents* (2026) · [link](https://arxiv.org/abs/2612.01151) | How a refusal can cause a wrong action when the rule behind it is faulty: 83 wrong executions across 130 planted errors when the allowed value was named, against one when it was not. Preprint, single author. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Implementation surface: input/output/action rails, checks before each tool call, adversarial testing, and trigger logging are engineering deliverables. |
| **Organizational** | The practical answer to "how do we keep the AI within policy?", but only when guardrail firing is visible and owned. |
| **Client-facing** | Explains what protections exist between the model and the user, and their probabilistic limits. |
| **LLM-native** | Core pattern for agentic deployments: tool permissions and approval gates are what make autonomy governable. |

---

*Last updated: v1.3 · December 2026*
