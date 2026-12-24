---
---
# Understand, Design, Govern

*A manifesto for the Applied AI Concepts wiki*

> **Status: draft v0.3 · December 2026 · for review.** This document will keep developing. Links point to wiki entries and resolve from the wiki repository's root.

---

## Why this exists

Organizations are deploying AI systems faster than they can understand them, and far faster than they can govern them. The consequences are not only technical. A procurement lead signs off on a system whose failure modes nobody explained. A reviewer approves outputs they have no way to check. A team writes a policy for a technology whose behavior it cannot describe.

The wiki exists because the language for talking clearly about these systems is scattered across research papers, vendor blogs and regulation, and much of what circulates is hype. **This manifesto states what the wiki argues for**, and what it believes any organization using AI now needs to hold.

It is organized around three moves, in order. **Understand** how the systems work, because governance built on a misunderstanding governs the wrong thing. **Design** deliberately, because design decisions quietly become practice. **Govern** with named owners and real evidence, because the stakes and the obligations have both arrived.

---

## Part I. Understand

### 1. You cannot govern what you do not understand.

**This wiki holds that AI literacy is a governance control, not a training perk.** An oversight process is only as good as the understanding of the people inside it. A reviewer who does not know that a model's visible reasoning need not reflect how it reached its answer will treat the reasoning as an explanation ([reasoning models](concepts/reasoning-models.md)). A team that does not know that people stop checking a system that is usually right will design a review step that fails exactly when it matters ([automation bias](concepts/automation-bias.md)).

**How a system works is how it fails.** Each mechanism carries its own failure: a model trained to predict plausible text will produce plausible falsehoods ([hallucination](concepts/hallucination.md)), and a model reading a long input will not use all of it equally ([context rot](concepts/context-rot.md)). None of these announce themselves. They are visible only to someone who knows where to look. That is why literacy belongs [at every level of an organization](concepts/ai-literacy.md), not only on the technical team: the people who approve, buy and oversee AI systems make governance decisions whether or not they understand them.

### 2. Name what kind of claim you are making.

**This wiki holds that uncertainty is information, and hiding it is a failure of honesty.** Every entry states how strong its evidence is, and separately, what kind of term it is: established, emerging, coined by a single vendor, or named by the wiki itself. The two vary independently. A settled term can rest on thin evidence, and a new term can be built entirely from peer-reviewed work.

The field invents vocabulary faster than it settles it. A reference that repeats every new label without comment becomes a list of buzzwords, and an organization that adopts a vendor's term often adopts the vendor's framing with it. **Saying plainly what is known, what is contested and what is merely marketed is the first governance act a literacy resource can perform.**

### 3. Sources, not authority.

**This wiki holds that every claim should trace to something a reader can check.** A statement is not true because an expert, a vendor or this wiki said it. Each entry carries its sources, and each source is registered, versioned and, where possible, archived, so that a citation still means something when the original page changes.

Where support is missing, the gap is flagged rather than papered over. Vendor-authored material is marked as such, because a company describing its own product has an interest in the description. **The same discipline an organization should demand of AI outputs, the wiki applies to itself:** confident prose is not evidence, and a well-formed citation can still point at the wrong document. Nor is a model reviewing its own answer a check. Without feedback from outside the model, self-correction tends to leave reasoning no better and sometimes worse ([verification](concepts/verification.md)).

---

## Part II. Design

### 4. Context is leverage.

**This wiki holds that the quality of any AI interaction is bounded by the context the model receives.** A model has no access to what it was not given. Everything it knows about the task, the organization and the constraints arrives in one assembled stream, fresh every time ([context](concepts/context-ai-systems.md)).

That makes context a design surface, not a prompt-writing trick ([context engineering](concepts/context-engineering.md)). It also makes it a governance surface. What is included decides what the model can take into account, and what is omitted decides what it will get wrong without warning. Experts are especially prone to leaving out what they consider obvious, and the model answers anyway instead of asking ([curse of knowledge](concepts/curse-of-knowledge-ai-context.md)). **Understanding why context matters changes how systems are designed, not just how they are prompted.**

### 5. Governance lives in the design.

**This wiki holds that control is designed in, not bolted on.** Intelligence and control are separate layers: a model generates, and the system around it decides what the model may see, do and change ([harness paradigm](concepts/harness-paradigm.md)). Most governance that works lives in that surrounding system. It shows up as permissions, checkpoints, logs and escalation paths, not in the model and not in a policy document.

Design choices become practice whether anyone intends it or not. A review step placed after an action cannot prevent it. A log that records outputs but not inputs cannot explain them. A human in the loop without the information or authority to intervene is a signature, not a safeguard ([human-in-the-loop](concepts/human-in-the-loop.md)). A system that nobody is both able and allowed to stop is not under control, whatever its policy says ([agency](concepts/agency-ai-systems.md)). **Every entry in this wiki ends with governance notes for this reason:** a concept is not understood until its control, accountability and oversight implications are understood too.

### 6. Synthesize, don't accumulate.

**This wiki holds that knowledge compounds only when contradictions are resolved, not collected.** New sources are integrated into existing entries rather than appended beside them; when they conflict, the conflict is resolved or documented, never left to sit silently side by side ([persistent synthesis](concepts/persistent-synthesis.md)).

This is a design principle for organizations as much as for a wiki. Policies, risk registers and system documentation that only ever grow become unreadable, and a record nobody can read governs nothing. **Maintain the few documents that matter as living syntheses**, and let their change history show how understanding moved.

---

## Part III. Govern

### 7. Accountability needs a name.

**This wiki holds that a control nobody owns is not a control.** Every entry names a key accountability owner, because the most common governance failure is not a bad decision but no decision, when responsibility diffuses across teams until nobody answers for the outcome ([ownership](concepts/ownership-ai-systems.md), [accountability](concepts/accountability-ai-systems.md)).

Being answerable means being able to explain, justify and face consequences. That requires a name, not a committee, and it requires the named person to have the information and authority to act. **Assign ownership per system and per obligation, record it, and review it when people and systems change** ([RACI](concepts/raci.md)).

### 8. Declare how AI was used.

**This wiki holds that stating how AI assisted a piece of work is a practice to model, not a formality to satisfy.** The wiki is AI-assisted and human-reviewed, and it publishes an authorship declaration saying stage by stage where AI contributed and where people decided and verified.

Disclosure is a human practice, distinct from machine marking such as watermarks ([disclosure and attribution](concepts/ai-disclosure-attribution.md)). Its value is not the label. It is the answerability behind the label: a named person stands behind the work and can answer questions about it. **Organizations asking their teams for honest disclosure should be willing to do the same themselves.**

---

## Governance assets for the current context

Principles need somewhere to live. This section names the **assets an AI governance function should hold today**: the records and artifacts that turn the principles above into something an organization can operate, audit and defend.

For each asset, it names the **service levels an organization must decide**: how fast, how often, how long. **No figures are proposed here.** The right numbers depend on risk, sector, scale and obligations, and a number chosen without that reasoning is false precision. What the section offers instead is what each decision is for, and what should drive it. **Where a law sets a figure, it is cited with its jurisdiction and article**, read from the regulation's current text. Those figures are examples rather than a complete map, they apply only to the systems and organizations the law covers, and they change, so check the current text before relying on one.

### A. An inventory of AI systems and use cases

**What it is:** a current record of every AI system and use case in the organization: purpose, owner, data used, risk level and status ([AI use case](concepts/ai-use-case.md)).
**Why it matters:** nothing can be governed that is not known to exist, and unsanctioned use is usually a signal about the sanctioned option ([shadow AI](concepts/shadow-ai.md)).
**Service levels to decide:** how soon a new system must be registered (before first use, not after); how often the inventory is reconciled against what is actually running. **Driven by:** how quickly teams adopt new tools, and how much of the organization's AI use arrives through vendors rather than through its own builds.

### B. An ownership and accountability record

**What it is:** a named owner for each system and each obligation, with the decisions they hold ([ownership](concepts/ownership-ai-systems.md), [RACI](concepts/raci.md)).
**Why it matters:** see thesis 7. Without it, every incident starts with a search for who is responsible.
**Service levels to decide:** how quickly a vacated ownership is reassigned; how often the record is reviewed. **Driven by:** staff turnover, and the gap between a system's risk and the time it can safely go unowned.

### C. System documentation

**What it is:** model and system cards describing intended use, limits and evaluation results, versioned with the system they describe ([model card / system card](concepts/model-card-system-card.md)).
**Why it matters:** documentation describes the version it was written for, and nothing makes it follow when the system changes ([metadata](concepts/metadata.md)). Providers rarely let an outside party confirm that the model being served is the one their documentation describes ([model version and update](concepts/model-version-update.md)), so the organization has to keep that link itself.
**Service levels to decide:** how soon documentation must be updated after a change; what change counts as material. **Driven by:** how often the underlying models and prompts change, and who relies on the documentation to make decisions.

### D. Evaluation evidence

**What it is:** the measured results that show a system does what it is meant to do, before deployment and in production ([evaluation](concepts/evaluation.md)), including how automated judges were chosen and checked ([LLM-as-judge](concepts/llm-as-judge.md)). Judges drawn from different model families can still share the same mistakes, so agreement among them is weaker evidence than their number suggests.
**Why it matters:** a claim that a system works is only as good as the evidence behind it, and an evaluation can pass for the wrong reasons.
**Service levels to decide:** re-evaluation triggers and windows, especially after a provider changes a model underneath you ([model version and update](concepts/model-version-update.md)); how much human-rated evidence is kept to check automated scores. **Driven by:** how much the system's outputs matter, and how often the parts it depends on change without notice.

### E. An audit trail

**What it is:** a structured record of what each system received, decided and did ([audit trail](concepts/audit-trail-ai.md)), sufficient to reconstruct why ([observability](concepts/observability.md)).
**Why it matters:** accountability after the fact depends on being able to show what happened, not only what was intended.
**Service levels to decide:** what is logged; how long it is retained; how quickly a record can be produced on request. **Driven by:** legal retention duties, privacy limits on what may be kept, and the time it takes for harms to surface. **One statutory figure:** under the EU AI Act, providers and deployers of high-risk systems must keep the logs those systems generate for at least six months, unless other law provides otherwise, personal-data law in particular (Art. 19(1) and 26(6)). Since the 2026 amendment known as the Digital Omnibus (Regulation (EU) 2026/1744), these high-risk duties apply from 2 December 2027 for systems listed in Annex III and from 2 August 2028 for those covered by Annex I.

### F. A data provenance record

**What it is:** where each dataset came from, what permissions attach to it and what has been done to it since ([data provenance and lineage](concepts/data-provenance-lineage.md)).
**Why it matters:** it answers the question that stops deployments late: can we actually use this?
**Service levels to decide:** when provenance must be established (before training or ingestion, not before launch); how license and consent claims are verified rather than trusted. **Driven by:** the legal exposure of the data and the cost of discovering a problem after a model is built on it.

### G. A third-party and supply-chain register

**What it is:** every model, dataset, tool and service the organization uses but did not build, with what can and cannot be inspected ([supply chain risk](concepts/supply-chain-risk-ai.md)), and the terms of any independent assurance ([third-party audit](concepts/third-party-audit.md)).
**Why it matters:** much of an AI system is somebody else's, and an audit's value is set largely by the access the auditor was granted.
**Service levels to decide:** review cadence per supplier; notification requirements when a supplier changes a model; the access any audit must have. **Driven by:** how critical the dependency is and how much of it is opaque.

### H. An incident record and response process

**What it is:** a log of events where an AI system caused or nearly caused harm, with how each was handled ([AI incident reporting](concepts/ai-incident-reporting.md)).
**Why it matters:** incidents increasingly carry legal reporting deadlines, not only a duty to fix them quietly, and near misses are the cheapest lessons available.
**Service levels to decide:** acknowledgement, escalation and external-reporting windows; when a near miss must be logged. **Driven by:** regulatory deadlines where they apply, and severity where they do not. **Two statutory examples:** the EU AI Act requires a provider of a high-risk system to report a serious incident no later than 15 days after becoming aware of it, 10 days where a person has died, and 2 days for a widespread infringement or a serious and irreversible disruption of critical infrastructure, and it allows an incomplete first report followed by a complete one (Art. 73(2) to (5)). The GDPR requires a personal data breach to be notified to the supervisory authority without undue delay and, where feasible, within 72 hours (Art. 33(1)). An AI incident can trigger both. Which systems count as high-risk, and from when, is set by rules the 2026 amendment moved, so check that first.

### I. An obligations map

**What it is:** each legal, regulatory and internal obligation mapped to the systems it covers and to the evidence that shows it is met ([compliance](concepts/compliance-ai-systems.md)), including impact assessments where required ([fundamental rights impact assessment](concepts/fundamental-rights-impact-assessment.md)) and any management-system standard adopted ([ISO/IEC 42001](concepts/ai-management-system-iso-42001.md)).
**Why it matters:** compliance that is documented but not operationalized is a liability. Obligations also age: guidance gets superseded, and a framework's stated scope may exclude the very systems it is assumed to cover.
**Service levels to decide:** how often each regulatory reference is re-checked against its current version; how soon a new obligation is mapped. **Driven by:** how fast the relevant regulation is changing, and the cost of relying on a superseded rule.

### J. Operating commitments for each system

**What it is:** the service-level objectives a system is run against, including what reliability can even mean when outputs are probabilistic ([service-level objective](concepts/service-level-objective.md)), and evidence that the organization can actually operate the system ([operational readiness](concepts/operational-readiness-ai.md)). They include how the system is stopped, restarted and retired, and who decides each.
**Why it matters:** a number committed before anyone is upset is a decision; a number chosen during an incident is an excuse.
**Service levels to decide:** the objectives themselves, and who is told, how fast, when they are missed; how quickly the system can be stopped, and how often the stop is tested. **Driven by:** what users depend on the system for, and what a failure costs them.

**Stopping, restarting and retiring are three decisions, and each needs a name before launch.** This wiki holds that stopping should be easy and restarting should be harder:

| Decision | Who decides | What to settle in advance |
|---|---|---|
| **Stop** | Anyone who operates or watches the system, without asking first. The owner is told straight away. | What triggers a stop, what a safe halt looks like, and how the work continues without the system |
| **Restart** | The named owner, once the cause is understood and the fix has been checked. | What evidence is enough, and who takes the decision when the owner is away |
| **Retire** | The named owner, together with the people who depend on the system. | What ends its life, what replaces it, which records must be kept, and which access and credentials are removed |

A stop that has never been exercised is an assumption, so test it, time it, and confirm that the system halts in a safe state ([agency](concepts/agency-ai-systems.md)). Stopping does not undo what the system has already done: a message sent or a payment made stays made ([checkpointing](concepts/checkpointing.md)). It can also cause harm of its own where people rely on the system, which is why the fallback is settled first.

**The law sets part of this for some systems.** Under the EU AI Act, a high-risk system must be designed so that the people overseeing it can interrupt it and bring it to a halt in a safe state (Art. 14(4)(e)). A deployer with reason to consider that using it as instructed may present a risk, in the sense of Art. 79(1), must inform the provider or distributor and the authority, and suspend its use (Art. 26(5)). These duties follow the high-risk dates given under asset E. Outside the law, the voluntary NIST AI Risk Management Framework asks for assigned responsibility for deactivating a system (Manage 2.4) and for a safe process for retiring one (Govern 1.7).

### K. An AI literacy record

**What it is:** who has learned what, matched to their role and to the systems they approve, operate or oversee ([AI literacy](concepts/ai-literacy.md)).
**Why it matters:** thesis 1 treats literacy as a governance control, and a control needs evidence that it is in place. In the EU, providers and deployers must take measures to support the AI literacy of the staff and others who operate and use AI systems on their behalf, taking into account their knowledge, experience and the context of use, though without having to guarantee any particular level (AI Act Art. 4, as amended in 2026).
**Service levels to decide:** whether training must come before access to a system; how often it is refreshed; how understanding is checked rather than attendance recorded. **Driven by:** the risk of each role's decisions, and how fast the systems people work with change.

---

## An open question: shared context between AI systems

**Should AI projects include, in scope, deliberately engaging with other AI systems to build shared context?** This wiki does not yet hold a position. It poses the question because it follows directly from thesis 4, and because the answer will shape how systems are designed.

**The case for:** if context is leverage, context built by several systems could be richer than what any one system assembles alone. It can reduce the work of re-deriving the same understanding again and again, and it can surface disagreements between systems that a single model would never reveal.

**The case against:** shared context moves provenance problems upstream, and a claim passed between systems loses its source unless something deliberately keeps it ([data provenance and lineage](concepts/data-provenance-lineage.md)). Systems also agree with themselves: a model judging output from its own family is predisposed to approve it ([LLM-as-judge](concepts/llm-as-judge.md)), and a corpus built from model output can quietly stop describing the world ([synthetic data](concepts/synthetic-data.md)). And when many systems contribute, accountability for what the shared context says can diffuse until nobody owns it (thesis 7). Supervising AI with AI also raises a question nobody has settled: who checks the checker? ([scalable oversight](concepts/scalable-oversight.md)).

**What the evidence says so far.** Part of the answer has arrived since this question was first posed. Comparing more than 350 models, researchers found that systems from different providers often make the same mistakes, and that the overlap grows as models become more capable ([LLM-as-judge](concepts/llm-as-judge.md)). So drawing on several model families does not by itself buy independent judgment. Shared memory is also an attack surface: an instruction planted in a store that agents read can lie dormant and fire in a later session ([prompt injection](concepts/prompt-injection.md)).

**Where the wiki leans, for now.** The evidence favors caution. Shared context between AI systems belongs in scope only where every claim that crosses between systems keeps its source and an owner, where stored content is checked when it is retrieved as well as when it is written, and where agreement between systems is tested against something outside them. This is a leaning, held until evidence shows those safeguards working in practice or shows they are not needed.

---

## How this document relates to the wiki

The README's four design principles are the short form of theses 4, 5, 6 and 2. This manifesto argues them in full and adds four more. The wiki's entries are the evidence. This document is the position they add up to. What it took to put that position into practice, including what went wrong, is in [Lessons Learned](LESSONS.md).

It will change. Principles that the evidence stops supporting will be revised, and each version will say what changed and why.

---

## What changed in v0.3

- **How a system is stopped, restarted and retired** (asset J), with who decides each. Version 0.2 named escalation paths and never said how a system ends or who may halt it.
- **Thesis 5** now says that a system nobody is able and allowed to stop is not under control.
- **Two more duties from the EU AI Act** (Art. 14(4)(e) and 26(5)), read from the consolidated text of 27 July 2026.

## What changed in v0.2

- **A new asset, K: an AI literacy record**, because thesis 1 treats literacy as a control and a control needs evidence.
- **Statutory figures where a law sets them:** incident-reporting windows under the EU AI Act and the GDPR (asset H) and the AI Act's minimum log retention (asset E), read from the current texts, including the 2026 amendment that moved the high-risk dates. Every other service level stays a decision to make.
- **New evidence in assets C and D:** providers rarely let an outsider confirm that the served model is the documented one, and automated judges from different model families can share the same mistakes.
- **Thesis 3** now says a model reviewing its own answer is not a check.
- **The open question** now reports the evidence that has arrived and states a conditional leaning toward caution.
