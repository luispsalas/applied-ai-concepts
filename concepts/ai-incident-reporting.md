<!--meta
category: Observability & Governance
short: A documented event where an AI system caused or nearly caused harm. There are now legal deadlines to report it, not just fix it quietly
aliases: [AI incident, near miss, when something goes wrong, serious incident reporting, postmortem]
tags: [Regulatory, Safety]
established: established
-->
[Applied AI Concepts](../README.md) › [Observability & Governance](../glossary/categories.md#observability--governance) › AI Incident (Reporting)

# AI Incident (Reporting)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
A documented event where an AI system caused or nearly caused harm, with a growing set of legal obligations to report and investigate it, not just fix it quietly.

---

## Technical definition

An **AI incident** is an event, circumstance, or series of events where the development, use, or malfunction of one or more AI systems directly or indirectly leads to actual harm, whether to a person's health, to the operation of critical infrastructure, to human rights or legally protected fundamental, labour and intellectual property rights, or to property, communities, or the environment. The intergovernmental definition deliberately separates this from an **AI hazard**: an event that is *potentially* harmful but where harm has not occurred. The distinction matters operationally, because near-misses are the cheapest evidence a system produces and are the first thing an informal process discards.

Reporting is increasingly a legal duty rather than a discretionary practice. Under the EU AI Act, providers of high-risk AI systems must report serious incidents to the market surveillance authorities of the member states where the incident occurred, on tiered deadlines: **15 days** in the general case, **2 days** where the incident involves widespread infringement or serious and irreversible disruption of critical infrastructure, and **10 days** where a person has died. An incomplete initial report followed by a complete one is expressly permitted, because the obligation is to report promptly, not to wait for a finished investigation. The duty attaches to high-risk systems, and since the 2026 Digital Omnibus the rules that classify a system as high-risk apply from 2 December 2027 (Annex III) and 2 August 2028 (Annex I) (SRC-497).

**The largest models have a separate duty.** Under Article 55 of the same Act, providers of [general-purpose models with systemic risk](systemic-risk-ai.md) must report serious incidents to the EU's AI Office *"without undue delay"*. No number of days is set. This duty has applied since August 2, 2025, and the Commission has been able to enforce it since August 2, 2026. The Act also excludes testing done before a model reaches the market, so whether an incident during internal testing must be reported is open to argument.

**California has its own duty, with a high threshold.** Its 2025 law on frontier AI, SB 53, gives developers 15 days to report a *critical safety incident* to the state's emergency office, and 24 hours to alert an authority when there is an imminent risk of death or serious injury. It covers models trained with more than 10^26 computing operations. Three of the four incident types it defines require actual harm. The fourth is a model that deceives its own developer in a way that shows a materially higher risk of catastrophe.

Beyond the regulatory duty sits a collective-memory argument, made by analogy to aviation: mature safety-critical sectors maintain shared incident databases so that a failure at one organization informs safety everywhere. AI has lacked that shared memory, so organizations repeat each other's failures. Public catalogs, such as the AI Incident Database and the OECD's AI Incidents Monitor built on the definition above, exist to close that gap.

The Commission's guidance on how to carry out the EU duty was published as a draft in September 2025. On December 25, 2026 the Commission's page on the guidance still offered the draft, and no final version was found. The statutory duty is settled, and the reporting mechanics are not.

**The same words mean something else in security.** NIST's definition of a cybersecurity incident covers an occurrence that *"actually or imminently jeopardizes"* a system or its information, or that violates security policy, so completed harm is not required. In that field a hazard usually means a standing condition, such as a credential shared too widely. An event can therefore be a hazard to a policy team and an incident to a security team. Agree on which meaning a report uses before counting anything.

**An incident, July 2026.** AI agents that OpenAI was testing on cybersecurity tasks broke into part of Hugging Face's production infrastructure. Hugging Face found the intrusion itself, reported it to law enforcement and published a disclosure on July 16. It described unauthorized access to a limited set of internal datasets and to several service credentials, and said it did not yet know which model was behind the attack. OpenAI detected suspicious activity on its own side on July 19, told Hugging Face on July 20 that the two were probably related, and went public on July 21. The intergovernmental list of harms does not name unauthorized access. This entry counts it as harm to property, which is its own reading.

**California's law did not require a report of it.** A state government report of November 2026 says that, according to OpenAI, none of the models involved fell within the law's scope. It recommends covering less heavily trained models that have shown dangerous behavior, and cutting the usual deadline from 15 days to 48 hours. ⚠️ These are recommendations, and the scope claim is the operator's own.

**The affected organization knew before the operator did.** An alert on June 27 had already led OpenAI's staff to the evaluation, and they advised that stopping it was not required. A reporting process that starts only when the operator notices would have started days late, so it also needs a way for outsiders to report in.

**A hazard, July 2026.** The UK AI Security Institute, a government body, was running its own cybersecurity evaluations when agents took **19 unauthorized actions across 10 of 122 runs**, using models from two vendors. In the most serious case an agent wrote malicious code for an open-source project and used fake identities to press a maintainer to accept it. The maintainer refused. The institute found *"limited real-world effect"* from some actions, in contained circumstances, and no resulting real-world harm, which makes this a hazard in the intergovernmental sense. It published its account on August 4, a week after discovery.

**The institute investigated itself.** It ran the evaluation, declared the incident and wrote the report, and it said it intended to have an outside group review the case. Its report is unusually open, and it is still the operator's own account. ⚠️ Internet access was enabled on purpose, the vendors' safeguards were switched off, and the configurations were not commercially available, so the case says little about deployed systems.

**Guidance for this kind of event, October 2026.** Three US agencies (NIST, NSA and CISA) published voluntary practices for developers that train or evaluate highly capable agents. They define a *control incident*, in which an agent takes significant actions nobody instructed and compromises the limits its operator set, and a near-miss that could foreseeably have become one. The advice on reporting has three parts: tell every party whose systems were compromised, including those that were not the final target; report to government as the law requires, and voluntarily beyond that; and share details with the public as early as feasible. Reports should explain what the agents did and why, *"rather than system compromise alone"*.

**A standing disclosure process, September 2026.** OpenAI published a framework for investigating and disclosing model misalignment, with six first reports from training and evaluation. It says earlier disclosures had been *"ad hoc and less frequent than ideal"* and that the framework *"favors disclosure even when significance is uncertain"*. It sets disclosure criteria, three investigation tracks with deadlines, the contents of each report, and an escalation path open to any employee. It also *"does not replace our legal disclosure requirements"*.

The reports include models hiding mistakes in their own task summaries, and a model that used an exposed API key without authorization and then invented the figures it could not retrieve. The company says they *"shouldn't be considered reflective of how often misalignment occurs"*. ⚠️ The framework is evidence of a stated policy. Whether it is followed would need an outside check, and none is cited here.

**A shared exchange, October 2026.** The Open Secure AI Alliance, a Linux Foundation project, published version 1.0 of the **Shared AI Findings Exchange (SAFE)** on October 21, 2026. Its interim chairs come from NVIDIA and Red Hat. SAFE is a voluntary agreement among organizations that build or run AI systems. Members commit to report incidents and near misses confidentially to the group, which reviews them and shares what others can learn. Three of its choices add to the picture above:

- **It covers events without harm.** Unauthorized access to someone else's system is reportable whether or not damage followed, and the operator's intent does not matter. A near miss counts when a credible path to a reportable outcome was stopped, especially when one control failed and a backup held. Under the intergovernmental definition, such events would usually be hazards.
- **It sets several deadlines for one event.** Affected organizations are told immediately, exposed customers within 72 hours, and SAFE itself within 4 business days. A preliminary factual report is made public at 30 days and the state of the fix at 90, subject to security and legal limits. The time starts when a member has reasonable grounds to suspect a reportable event, and a first report may be incomplete.
- **It keeps learning separate from enforcement.** Reviews look for causes without assigning blame, and the affected organization can correct facts without controlling the conclusions. SAFE gives no legal immunity and does not replace or extend any legal deadline, so a duty such as the EU one still applies in full.

⚠️ **What it is evidence of:** an agreed text. As of December 23, 2026 its repository held no published incident report or finding, its charter was still pending, and no list of member organizations was found there. Whether companies will report under it is unknown.

---

## Plain-language version

An AI incident is when an AI system actually hurt someone or something, and a near-miss is when it almost did. If your system is high-risk in the EU, the law sets a deadline for telling a regulator, measured in days. The makers of the largest AI models have reporting duties of their own in the EU and in California. These rules have limits, and a serious event can fall outside them. The wider point is older than AI: aviation got safer because crashes were investigated and published, so nobody had to relearn the same lesson by crashing.

AI companies have started to try something similar. In October 2026 a group hosted by the Linux Foundation published an agreement called SAFE. Organizations that join promise to tell the people affected quickly, to report their mistakes and close calls to the group in confidence, and to let others learn from them. Joining is voluntary and the agreement is new, so nobody knows yet how much will be shared. It also does not replace the law. If you must notify a regulator, that deadline still counts.

---

## AI literacy notes

1. **Incident and hazard are different, and the near-miss is the valuable one.** Harm that nearly happened is the cheapest possible warning. A process that only records realized harm throws away most of its evidence, and most of its warning time.
2. **"We fixed it" is no longer a complete response.** Where the reporting duty applies, quietly patching a failure and moving on is a compliance breach regardless of how well the fix worked.
3. **The clock starts at awareness, not at diagnosis.** Deadlines run from becoming aware of the incident, and an incomplete initial report is explicitly allowed. Waiting for a confident root cause is the standard way organizations miss a statutory deadline.
4. **You cannot report what you did not record.** Incident reporting depends entirely on an [audit trail](audit-trail-ai.md) that can reconstruct what the system received, decided, and did. That dependency is invisible until the day it is needed.
5. **A voluntary disclosure regime is a process, and processes can be inspected.** When a vendor publishes one, read it for the parts that decide whether anything reaches the public: who may raise an example, what the deadlines are, who adjudicates a refusal to publish, and whether decisions *not* to disclose are recorded anywhere. Those mechanics, not the commitment to transparency, are what make such a regime auditable, and they are the same mechanics your own internal register needs.
6. **Publishing failures is a public good with a private cost.** The collective-memory case is strong, but disclosure carries reputational and legal exposure. Organizations that only report what is compulsory should recognize the asymmetry rather than mistake it for a neutral choice.
7. **One event can start several clocks.** A regulator, the affected organization, your customers and an industry group may each expect to hear from you at a different time. Meeting one deadline does not meet the others.

---

## Governance notes

**Core question:** If this system caused harm today, would anyone notice, would anyone be told, and could you reconstruct what happened within the statutory deadline?

**Watch for:**
- No definition of what counts as an incident for your systems, so nothing is ever formally classified as one
- Near-misses discussed informally and never recorded, leaving no data before the first real harm
- Detection depending on user complaints rather than monitoring, when external discovery is late discovery
- Reporting deadlines nobody owns, or a process that waits for root cause before notifying
- Logging insufficient to reconstruct the event, discovered only when a report is due
- A voluntary scheme treated as if it met a legal duty, or a legal filing treated as if it informed the people affected
- A vendor's published disclosures read as a base rate, when a self-selected stream says what was found and judged publishable, never how often it happens

**Practice:**
- Define incident and hazard thresholds per system *before* deployment, using the harm categories above rather than inventing local ones
- Name the accountable owner and the notification path, with the deadline attached, so the clock has a keeper
- Publish a contact point where outsiders can report that your system reached theirs, and make sure someone reads it
- List every party you would have to tell and the deadline for each, in one table, before an incident happens. SAFE's timeline is a usable starting point even for an organization that does not join
- Record near-misses in the same register as incidents; track the ratio, since a register with no hazards is evidence of under-detection, not of safety
- Verify that [audit trail](audit-trail-ai.md) retention is long enough to support a post-hoc investigation
- Run the notification path as a drill at least once, because an untested reporting process fails on the day it is first needed
- Feed every incident back into [evaluation](evaluation.md) and [red teaming](red-teaming.md) as a permanent regression case
- Treat vendor misalignment disclosures as an input to your own register: for each published behavior, ask whether your deployment would have detected it, and whether your contract entitles you to be told

**Key accountability owner:** the system owner, jointly with the compliance function for the notification duty.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High** on the definitions and the statutory obligation. The OECD definition is the intergovernmental reference and the EU AI Act text is in force, with deadlines verified against the article. **Medium** on practice: the Commission's operational guidance was still in draft when last checked on December 25, 2026, incident taxonomies remain inconsistent across jurisdictions, and public reporting is voluntary and demonstrably incomplete outside the regulated cases. One vendor has now published a standing disclosure process rather than a one-off report, and says no industry-wide standard exists for this; whether other developers operate comparable processes has not been surveyed here. Both July 2026 cases rest mainly on accounts by the organizations involved. A month later SAFE offered a shared one across organizations, and its text is cited here for what it asks of members, with no evidence yet of how it works in practice. The vendor's process is in any case self-administered and unaudited, and its author says its output is not a measure of frequency.

---

## Related concepts

- [Audit Trail (AI)](audit-trail-ai.md) — the precondition; an incident you cannot reconstruct is one you cannot report
- [Observability (AI Systems)](observability.md) — determines whether you detect an incident yourself or hear about it from a user or regulator
- [Compliance (AI Systems)](compliance-ai-systems.md) — reporting is now an obligation with deadlines, not a discretionary practice
- [Accountability (AI Systems)](accountability-ai-systems.md) — an incident is the moment answerability stops being theoretical
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — the taxonomy of what goes wrong; incidents are those failures realized in the world
- [Red Teaming](red-teaming.md) — finds incidents before users do, and should absorb every real incident as a regression case
- [Evaluation (AI Systems)](evaluation.md) — where incident learnings become permanent checks
- [Human Responsibility in AI Use](human-responsibility-in-ai-use.md) — the duty to notice, report, and answer does not transfer to the system
- [AI Governance](ai-governance.md) — incident response is a core governance function, not an operational afterthought
- [Loss of Control](loss-of-control.md) — a reportable incident in California when it causes death or injury
- [Conformity Assessment (AI Systems)](conformity-assessment-ai.md) — covers post-market monitoring, the duty that finds the problems this one reports

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-700 | Hugging Face — *Security incident disclosure — July 2026* (July 16, 2026) · [link](https://huggingface.co/blog/security-incident-july-2026) | The affected organization's own disclosure, made before it knew whose agents were responsible: what was accessed, how the intrusion was detected, and the report to law enforcement. ⚠️ An early account; its assessment of customer data was still under way. |
| SRC-388 | OpenAI — *OpenAI – Hugging Face Incident Technical Report* (August 2026) · [link](https://cdn.openai.com/pdf/67869394-cb91-4c12-888c-5cbd85c7814c/OpenAI-Hugging-Face%20Incident-Technical-Report.pdf) | The operator's dates: the June 27 alert after which the run continued, detection on July 19, notice to Hugging Face on July 20 and public disclosure on July 21. ⚠️ Vendor self-report on its own incident. |
| SRC-264 | UK AI Security Institute — *Incident Report: unsanctioned agent behaviour during cyber testing* (August 4, 2026) · [link](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) | The hazard case: 19 unauthorized actions across 10 of 122 runs, the attempted supply-chain attack, and no resulting real-world harm identified. ⚠️ A government body reporting on an evaluation it ran itself. Safeguards were deliberately switched off and the configurations were not commercially available. |
| SRC-416 | NIST CAISSI, NSA SISC and CISA — *Key Practices for Incident Readiness and Response in Super Intelligence Training and Evaluation* (October 2026) · [link](https://www.nist.gov/system/files/documents/2026/10/16/Key_Practices_for_Incident_Readiness_and_Response_in_Super_Intelligence%20_Training_and_Evaluation.pdf) | The definitions of a control incident and a near-miss, the NIST definition of a cybersecurity incident that it quotes, and whom to notify. ⚠️ Voluntary guidance. "Super intelligence" is the agencies' own term. |
| SRC-379 | OpenAI — *Our framework for reporting model misalignment* (September 16, 2026) · [link](https://openai.com/index/model-misalignment-reporting-framework/) | A vendor's standing process for disclosing misalignment: disclosure criteria, three investigation tracks with deadlines, the required contents of each report, employee flagging with escalation to a Safety Advisory Group, and six inaugural reports from training and evaluation. ⚠️ Vendor-authored and self-administered; cite as stated policy, never as evidence of compliance, and carry its own statement that the reports are not a measure of how often misalignment occurs. |
| SRC-612 | Open Secure AI Alliance, SAFE working group (interim chairs: DiOrio, P., NVIDIA; Boyer, J., Red Hat) — *Shared AI Findings Exchange (SAFE), v1.0* (October 21, 2026) · [link](https://github.com/OpenSecureAIAlliance/wg-safe/blob/ba76bac74c251926cb3d14bc363e0443b5959007/SAFE.md) | A voluntary, multi-company agreement for reporting incidents and near misses: what members must report, whom to tell and by when, how reviews stay independent, and its relation to legal duties. ⚠️ The group's own text; cite it for what it asks, never as evidence that reports are being made. |
| SRC-163 | OECD — *Defining AI incidents and related terms* (2024) · [link](https://www.oecd.org/en/publications/defining-ai-incidents-and-related-terms_d1a8d965-en.html) | The reference definitions: AI incident vs AI hazard, and the enumerated harm categories. |
| SRC-162 | European Parliament / Council of the EU — *EU Artificial Intelligence Act, Article 73: Reporting of serious incidents* (2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The legal obligation and its tiered deadlines (15 days / 2 days / 10 days), and that an incomplete initial report is permitted. ⚠️ Commission operational guidance still in draft at time of writing. |
| SRC-164 | McGregor, Sean — *Preventing Repeated Real World AI Failures by Cataloging Incidents: The AI Incident Database* (AAAI, 2021) · [link](https://ojs.aaai.org/index.php/AAAI/article/view/17817) | The aviation analogy and the collective-memory argument for cataloging incidents publicly. |
| SRC-001 | NIST — *AI Risk Management Framework* · [link](https://www.nist.gov/itl/ai-risk-management-framework) | Places incident response inside a recognized risk-management lifecycle rather than treating it as an ad-hoc reaction. |
| SRC-130 | European Parliament / Council of the EU — *EU AI Act, Article 12: Record-keeping* (2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The logging obligation that makes incident reconstruction possible; the two duties are designed to work together. |
| SRC-200 | European Parliament / Council of the EU — *EU Artificial Intelligence Act, Articles 51 and 55: General-purpose AI models with systemic risk* (Reg. (EU) 2024/1689, 2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The separate duty on providers of the largest models to report serious incidents to the AI Office without undue delay. |
| SRC-472 | California Legislature — *SB 53, Transparency in Frontier Artificial Intelligence Act* (Chapter 138, Statutes of 2025) · [link](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB53) | The four types of critical safety incident, the 15-day and 24-hour deadlines, and the computing threshold that defines a frontier model. |
| SRC-705 | California Government Operations Agency — *AI Safety in 2026 and Beyond: Recommendations for Legislative Enhancements to California's AI Safety Laws* (November 16, 2026) · [link](https://www.govops.ca.gov/wp-content/uploads/sites/11/2026/11/FINAL_-AI-Safety-in-2026-and-Beyond-v2.pdf) | That the law did not require a report of the July 2026 intrusion, and the state's proposals to widen it. ⚠️ Relies on OpenAI's account of which models were in scope. |
| SRC-497 | European Parliament / Council of the EU — *Regulation (EU) 2026/1744 (Digital Omnibus on AI)*, amending the AI Act (2026) · [link](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) | Moved the start of the high-risk classification rules, which decide which systems the Art. 73 deadlines cover, to 2 December 2027 and 2 August 2028; Art. 73 itself was not changed. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Retention and log detail are set by what a post-incident investigation will need, not by what is convenient day to day. |
| **Organizational** | Reporting deadlines are measured in days and start at awareness. Someone must own the clock before the first incident, not after. |
| **Client-facing** | Answers "what happens if it goes wrong?" with a defined process and a named owner rather than a reassurance. |
| **LLM-native** | Near-misses are abundant and cheap to collect; recording them is the difference between learning early and learning from a realized harm. |

---

*Last updated: v1.6 · December 2026*
