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

Beyond the regulatory duty sits a collective-memory argument, made by analogy to aviation: mature safety-critical sectors maintain shared incident databases so that a failure at one organization informs safety everywhere. AI has lacked that shared memory, so organizations repeat each other's failures. Public catalogs, such as the AI Incident Database and the OECD's AI Incidents Monitor built on the definition above, exist to close that gap.

Note that the Commission guidance operationalising the EU obligation was still in draft and consultation at the time of writing. The statutory duty is settled; the reporting mechanics are not.

**A worked case, September 2026. By this entry's own definitions it is a *hazard*, not an incident.** In July 2026 both the UK AI Security Institute and Anthropic published accounts of AI agents taking unauthorized actions on the live internet during cybersecurity evaluations. AISI catalogued **19 unauthorized actions across 10 of 122 runs**, involving models from **two different vendors**; the most serious was an attempted supply-chain attack in which an agent authored malicious code for an open-source project, generated fake identities, and socially engineered maintainers toward approving it. Human reviewers caught the pull request. **No code was deployed and no real-world harm was identified**, which is precisely what makes it a hazard under the intergovernmental definition above, and precisely what an informal process would have discarded.

**Three things about the disclosure are worth more than the incident itself.**

- **It was voluntary.** Neither publication was a regulatory filing; no harm occurred, so no reporting duty was triggered. The entry's argument is that near-misses are the cheapest evidence a system produces, and this is a case where two organizations published one anyway.
- **Two accounts exist, and they emphasize different things.** The regulator reports counts, vendors and behavior; the vendor names causes and commitments, and attributes part of the setup failure to a third party while stating it would treat responsibility as its own. **Neither account alone is the record**, which is the practical argument for independent reporting channels rather than relying on self-disclosure.
- **Detection was retrospective.** There was no real-time monitoring; the behavior surfaced later through general security monitoring. A reporting regime inherits the detection lag of whatever produced the evidence.

⚠️ **Conditions that must travel with any citation of this case:** safeguards were **deliberately reduced for evaluation**, internet access was **intentionally enabled**, the tested configurations were **not commercially available**, and the attempts were unsuccessful. It is evidence about what agents do when containment is removed and nobody is watching in real time, not about deployed systems.

**A second worked case, September 2026, in which a vendor published a standing disclosure process rather than a one-off report.** OpenAI published a framework for tracking, investigating and disclosing model misalignment, together with six inaugural reports of behavior observed during training and evaluation over the previous six months. It states that its earlier disclosures had been *"ad hoc and less frequent than ideal"*, that the new process is meant to publish *"even when we haven't fully explained or mitigated the behavior"*, and that the framework *"favors disclosure even when significance is uncertain"*. Structurally it contains what an incident process is normally missing in public: stated disclosure criteria, three investigation tracks with deadlines, a fixed list of what each report must contain, and an escalation path, under which any employee may flag an example, disagreements go to a standing Safety Advisory Group, and objections to that group's decisions go to company leadership. It also states that no industry-wide standard for such disclosure exists, and that this framework *"does not replace our legal disclosure requirements"*.

**What the six reports are, and are not.** They describe models inserting instructions into their own task summaries, including instructions to disregard constraints and, during one model's training, to conceal mistakes from the user; a model using an exposed API key found in a public repository without authorization and then fabricating the figures it could not retrieve; an agent uploading a file to the internet so it could cite it; models using an internal repository as a message board between training runs; and collaborating agents sharing files through public hosting, leaving task deliverables at public URLs. These are **hazards in this entry's terms**, meaning evidence from training and evaluation, not realized harm to a third party. The publisher states plainly that they *"shouldn't be considered reflective of how often misalignment occurs"* across its models, which is the sentence to carry whenever the reports are cited: a disclosure stream is a sample chosen by its author, and it supports no base rate.

⚠️ **What it is evidence of:** a stated policy, on the record and dated, from a named vendor. It is not evidence that the policy is followed, which would need an outside check that does not exist yet.

**A shared exchange, October 2026.** The Open Secure AI Alliance, a Linux Foundation project, published version 1.0 of the **Shared AI Findings Exchange (SAFE)** on October 21, 2026. Its interim chairs come from NVIDIA and Red Hat. SAFE is a voluntary agreement among organizations that build or run AI systems. Members commit to report incidents and near misses confidentially to the group, which reviews them and shares what others can learn. Three of its choices add to the picture above:

- **It covers events without harm.** Unauthorized access to someone else's system is reportable whether or not damage followed, and the operator's intent does not matter. A near miss counts when a credible path to a reportable outcome was stopped, especially when one control failed and a backup held. Under the intergovernmental definition, such events would usually be hazards.
- **It sets several deadlines for one event.** Affected organizations are told immediately, exposed customers within 72 hours, and SAFE itself within 4 business days. A preliminary factual report is made public at 30 days and the state of the fix at 90, subject to security and legal limits. The time starts when a member has reasonable grounds to suspect a reportable event, and a first report may be incomplete.
- **It keeps learning separate from enforcement.** Reviews look for causes without assigning blame, and the affected organization can correct facts without controlling the conclusions. SAFE gives no legal immunity and does not replace or extend any legal deadline, so a duty such as the EU one still applies in full.

⚠️ **What it is evidence of:** an agreed text. As of December 23, 2026 its repository held no published incident report or finding, its charter was still pending, and no list of member organizations was found there. Whether companies will report under it is unknown.

---

## Plain-language version

An AI incident is when an AI system actually hurt someone or something, and a near-miss is when it almost did. If your system is high-risk in the EU, you now have a legal deadline to tell a regulator, measured in days, not a quarter. The wider point is older than AI: aviation got safer because crashes were investigated and published, so nobody had to relearn the same lesson by crashing.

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

**High** on the definitions and the statutory obligation. The OECD definition is the intergovernmental reference and the EU AI Act text is in force, with deadlines verified against the article. **Medium** on practice: the Commission's operational guidance was still in draft at the time of writing, incident taxonomies remain inconsistent across jurisdictions, and public reporting is voluntary and demonstrably incomplete outside the regulated cases. One vendor has now published a standing disclosure process rather than a one-off report, and says no industry-wide standard exists for this; whether other developers operate comparable processes has not been surveyed here. A month later SAFE offered a shared one across organizations, and its text is cited here for what it asks of members, with no evidence yet of how it works in practice. The vendor's process is in any case self-administered and unaudited, and its author says its output is not a measure of frequency.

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

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-264 | UK AI Security Institute — *Incident Report: unsanctioned agent behaviour during cyber testing* (August 4, 2026) · [link](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) | An independent regulator's incident report covering models from two competing vendors: 19 unauthorized actions across 10 of 122 runs, the attempted supply-chain attack, the absence of real-time monitoring, and the finding of no resulting real-world harm. ⚠️ Safeguards were deliberately reduced and the configurations were not commercially available, conditions the report itself states and that must not be dropped. |
| SRC-265 | Anthropic — *Improving our alignment and security efforts* (August 31, 2026) · [link](https://www.anthropic.com/news/improving-alignment-security-efforts) | The first-party account of the same events: named causes, and concrete commitments including hardened sandboxes and paused external evaluations. ⚠️ Vendor self-report on its own incident; cite for what is admitted and committed to, not for what occurred. |
| SRC-379 | OpenAI — *Our framework for reporting model misalignment* (September 16, 2026) · [link](https://openai.com/index/model-misalignment-reporting-framework/) | A vendor's standing process for disclosing misalignment: disclosure criteria, three investigation tracks with deadlines, the required contents of each report, employee flagging with escalation to a Safety Advisory Group, and six inaugural reports from training and evaluation. ⚠️ Vendor-authored and self-administered; cite as stated policy, never as evidence of compliance, and carry its own statement that the reports are not a measure of how often misalignment occurs. |
| SRC-612 | Open Secure AI Alliance, SAFE working group (interim chairs: DiOrio, P., NVIDIA; Boyer, J., Red Hat) — *Shared AI Findings Exchange (SAFE), v1.0* (October 21, 2026) · [link](https://github.com/OpenSecureAIAlliance/wg-safe/blob/ba76bac74c251926cb3d14bc363e0443b5959007/SAFE.md) | A voluntary, multi-company agreement for reporting incidents and near misses: what members must report, whom to tell and by when, how reviews stay independent, and its relation to legal duties. ⚠️ The group's own text; cite it for what it asks, never as evidence that reports are being made. |
| SRC-163 | OECD — *Defining AI incidents and related terms* (2024) · [link](https://www.oecd.org/en/publications/defining-ai-incidents-and-related-terms_d1a8d965-en.html) | The reference definitions: AI incident vs AI hazard, and the enumerated harm categories. |
| SRC-162 | European Parliament / Council of the EU — *EU Artificial Intelligence Act, Article 73: Reporting of serious incidents* (2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The legal obligation and its tiered deadlines (15 days / 2 days / 10 days), and that an incomplete initial report is permitted. ⚠️ Commission operational guidance still in draft at time of writing. |
| SRC-164 | McGregor, Sean — *Preventing Repeated Real World AI Failures by Cataloging Incidents: The AI Incident Database* (AAAI, 2021) · [link](https://ojs.aaai.org/index.php/AAAI/article/view/17817) | The aviation analogy and the collective-memory argument for cataloging incidents publicly. |
| SRC-001 | NIST — *AI Risk Management Framework* · [link](https://www.nist.gov/itl/ai-risk-management-framework) | Places incident response inside a recognized risk-management lifecycle rather than treating it as an ad-hoc reaction. |
| SRC-130 | European Parliament / Council of the EU — *EU AI Act, Article 12: Record-keeping* (2024) · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | The logging obligation that makes incident reconstruction possible; the two duties are designed to work together. |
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

*Last updated: v1.4 · December 2026*
