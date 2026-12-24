<!--meta
category: Organizational Readiness
short: Treating an AI system as something that must be watched and corrected for as long as it runs, as a standing capability with an owner, not a post-launch intention
aliases: [continuous improvement, feedback loop, closing the loop, iterate, post-deployment monitoring, corrective action, continual improvement, learning from production]
tags: [Evaluation, Data Governance]
established: established
-->
[Applied AI Concepts](../README.md) › [Organizational Readiness](../glossary/categories.md#organizational-readiness) › Continuous Feedback & Improvement

# Continuous Feedback & Improvement

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
The standing capability to detect that a deployed AI system has degraded, decide what to do about it, and make the change, funded and owned for the life of the system, rather than assumed to happen once a project has closed.

---

## Technical definition

A closed loop with four parts, all of which must exist for the loop to be real: **signal** (production [observability](observability.md) and outcome data), **judgment** ([evaluation](evaluation.md) against a maintained baseline), **decision** (a named owner with authority to act), and **change** (a controlled path to modify prompt, retrieval corpus, [guardrails](guardrails-ai-systems.md), configuration or model).

Break any one and the loop is decorative. **The third is easy to miss**: an organization can instrument a system and generate dashboards while no one is empowered to decide that the numbers warrant a change.

**Management-system standards treat this as a requirement rather than a maturity nicety.** ISO/IEC 42001:2023 carries the improvement obligations of the standard ISO management-system architecture (continual improvement, and nonconformity with corrective action) into AI specifically; the [NIST AI RMF](nist-ai-rmf.md)'s **Manage** function likewise covers ongoing monitoring and response after deployment. In both, an AI system is a thing under management for its operating life, not a delivery.

**Why AI needs this more than conventional software does.** Conventional software keeps following the same rules when the world changes. A model can get worse without anyone touching it. The inputs shift, the [drift](model-data-drift.md) accumulates, and the code is untouched throughout. Vela et al. (*Scientific Reports*, 2022) followed this "aging" in four standard kinds of model, on data from healthcare operations, transportation, finance and weather, and described several patterns of decline over time. Sculley et al. (NIPS 2015) established the general form of the problem: *"it is common to incur massive ongoing maintenance costs in real-world ML systems,"* driven by risk factors including **boundary erosion, entanglement, hidden feedback loops, undeclared consumers, data dependencies, configuration issues, and changes in the external world.**

**The loop is itself a hazard, which is what distinguishes this from ordinary continuous improvement.** Two of Sculley's named risks are about the feedback path rather than the system: *hidden feedback loops*, where a system's own outputs shape the data it later learns from, and *undeclared consumers*, where downstream users depend on outputs nobody knows about. A model retrained on data its predecessor influenced can confirm itself and report improvement while doing so. Ensign et al. (2018) showed this mathematically and in simulation for predictive policing: officers are sent where past data points, they record crime there, and the system sends them back regardless of the true crime rate. Reports from residents weakened the loop without ending it, and changing what the system learned from did stop it. Shumailov et al. (*Nature*, 2024) found a related effect in generative models trained on generated data, which lose the rarer parts of the original distribution. **A feedback loop with no independent measurement is a machine for producing agreement**, and the same dynamic that makes a model agreeable to a user ([sycophancy](sycophancy-llms.md)) makes a retraining pipeline agreeable to itself.

---

## Plain-language version

Conventional software does not rot on its own. Leave it alone and it keeps doing exactly what it did, right up until someone changes it.

AI systems are not like that. The code can sit untouched while the system gets steadily worse, because the world it was built for moved. Customers ask about new things, vocabulary changes, and the documents behind it go stale. Nothing broke. It just quietly stopped fitting.

So an AI system needs someone watching it for as long as it runs. That means four things, and it is only real if all four are present: you can see how it is doing, you can judge whether that is good enough, **someone is allowed to decide it isn't**, and there is a safe way to change it.

The third one is easy to overlook. An organization can build the dashboards and then discover that nobody owns the decision to act on them. Monitoring without authority is watching, not improving.

There is a trap worth naming too. If you improve the system using data the system itself produced, you can end up teaching it that it was right all along. It will look like it is getting better. It is getting more self-consistent, which is not the same thing, and from the inside they look identical.

---

## AI literacy notes

1. **A model degrades without being touched.** Nothing needs to break for performance to fall; the world moving is enough.
2. **Monitoring is not improvement.** Signal without a decision-maker who can act on it is a dashboard, not a loop.
3. **The decision step is easy to leave out**, because instrumentation is the part that gets budgeted.
4. **A loop fed by its own output confirms itself.** Improvement measured only on system-influenced data is self-agreement wearing the costume of progress.
5. **User satisfaction is not accuracy.** Thumbs-up feedback rewards outputs that feel good, and a system optimized on it drifts toward agreeableness ([sycophancy](sycophancy-llms.md)).
6. **"Continuous" means funded.** An improvement capability with no standing budget or owner reverts to incident response.
7. **Every change resets the baseline.** Without a maintained evaluation set, you cannot tell whether a fix helped or moved the problem.
8. **Undeclared consumers make changes riskier than they look**, because downstream users you don't know about are depending on current behavior.

---

## Governance notes

**Core question:** For this system, who is authorized to decide it has degraded enough to change? And what independent evidence would they be deciding on?

**Watch for:**
- Monitoring in place with no named person holding authority to act on it
- Improvement measured on data the system itself generated or influenced, which is the self-confirming loop
- Thumbs-up/thumbs-down user feedback used as the primary quality signal
- No maintained evaluation baseline, so no change can be shown to be an improvement ([evaluation](evaluation.md))
- Improvement work funded as a project rather than as an operating cost, and quietly ending at handover ([operational readiness](operational-readiness-ai.md))
- Changes to prompts, retrieval corpora or configuration made outside version control and absent from the [audit trail](audit-trail-ai.md)
- Drift detection specified for the model while the [retrieval corpus](knowledge-base.md) silently goes stale
- Corrective action closed on the immediate symptom, with no cause analysis ([AI incident reporting](ai-incident-reporting.md))
- Retraining cadence set by calendar rather than by measured degradation

**Practice:**
- **Name the decision owner explicitly**, with the authority to require a change and to escalate. This step can go unnamed without anyone noticing ([RACI](raci.md), [ownership](ownership-ai-systems.md))
- Maintain a versioned evaluation set that is **not** drawn from system-influenced production data, and re-run it on every change
- Keep at least one measurement channel independent of the system's own outputs, such as sampled human review, external outcome data, or a held-out benchmark
- Separate *satisfaction* signals from *correctness* signals and never let the first stand in for the second
- Version and log every change to prompt, corpus, configuration and model together, so a regression can be attributed
- Set review triggers on measured degradation as well as on schedule, and define in advance what result forces a rollback
- Fund the capability as an operating cost with a stated horizon, and inventory downstream consumers before changing behavior

**Key accountability owner:** the system owner as an operating asset, and deliberately *not* the delivery team, whose mandate ends at launch and whose disappearance is precisely how the loop goes quiet.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High** on the requirement and the mechanism. Continual improvement and corrective action are requirements of ISO/IEC 42001, and the voluntary NIST AI RMF covers the same ground in its Manage function. Model aging, self-reinforcing loops and maintenance costs are each supported by peer-reviewed work, two of them by independent teams. The policing study is a model and a simulation, not a measurement of a police force. **Lower on implementation:** there is no settled standard for how often to re-evaluate, what degradation threshold should force action, or how to size the capability. These remain organizational judgments, and published guidance is mostly vendor-authored. That the decision step is a common point of failure is this entry's reasoning, with no study behind it. **The self-confirming-loop hazard is well described in the ML systems literature but poorly reflected in AI governance practice**, which tends to treat feedback as unambiguously good.

---

## Related concepts

- [Model & Data Drift](model-data-drift.md) — the degradation this capability exists to catch
- [Observability (AI Systems)](observability.md) — the signal layer the loop depends on
- [Evaluation (AI Systems)](evaluation.md) — the judgment step, and the baseline every change is measured against
- [Operational Readiness (AI)](operational-readiness-ai.md) — whether the capability exists before launch, not after
- [AI Management System (ISO/IEC 42001)](ai-management-system-iso-42001.md) — where continual improvement is a certifiable requirement
- [Model Version & Update](model-version-update.md) — the controlled change path the loop terminates in
- [Ownership (AI Systems)](ownership-ai-systems.md) — the decision authority the loop needs in order to act
- [RACI (AI Context)](raci.md) — making the decision owner explicit rather than assumed
- [Sycophancy (LLMs)](sycophancy-llms.md) — the same self-agreement dynamic, at the level of a single response
- [RLHF (Reinforcement Learning from Human Feedback)](rlhf.md) — a feedback loop with exactly this hazard, at training scale
- [AI Incident (Reporting)](ai-incident-reporting.md) — the escalation path when degradation is not gradual
- [Audit Trail (AI Systems)](audit-trail-ai.md) — the record that lets a regression be attributed to a change
- [Value Realization (AI)](value-realization-ai.md) — the benefit that erodes when the loop is absent

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-169 | ISO/IEC JTC 1/SC 42 — *ISO/IEC 42001:2023 — Information technology — Artificial intelligence — Management system* (2023) · [link](https://www.iso.org/standard/81230.html) | Continual improvement and nonconformity/corrective action as certifiable obligations, carrying the management-system architecture into AI. ⚠️ Paywalled standard; clause-level detail should be verified against the text before being quoted. |
| SRC-166 | Sculley, D.; Holt, G.; Golovin, D.; Davydov, E.; Phillips, T.; Ebner, D.; Chaudhary, V.; Young, M.; Crespo, J.; Dennison, D. (Google) — *Hidden Technical Debt in Machine Learning Systems* (NIPS, 2015) · [link](https://papers.nips.cc/paper/5656-hidden-technical-debt-in-machine-learning-systems) | The maintenance-cost finding ("massive ongoing maintenance costs in real-world ML systems") and the named risk factors this entry builds on: boundary erosion, entanglement, hidden feedback loops, undeclared consumers, data dependencies, configuration issues, and changes in the external world. |
| SRC-674 | Vela, D.; Sharp, A.; Zhang, R.; Nguyen, T.; Hoang, A.; Pianykh, O. S. — *Temporal quality degradation in AI models* (Scientific Reports 12, 2022) · [link](https://doi.org/10.1038/s41598-022-15245-z) | Models losing quality over time after training, across four industries. Abstract read. Standard predictive models, not language models. |
| SRC-675 | Ensign, D.; Friedler, S. A.; Neville, S.; Scheidegger, C.; Venkatasubramanian, S. — *Runaway Feedback Loops in Predictive Policing* (Conference on Fairness, Accountability and Transparency, PMLR 81, pp. 160–171, 2018) · [link](https://proceedings.mlr.press/v81/ensign18a.html) | How a system trained on data it helped create stops learning the truth, and how changing its inputs prevents that. Mathematical model and simulation. |
| SRC-249 | Shumailov, I.; Shumaylov, Z.; Zhao, Y.; Papernot, N.; Anderson, R.; Gal, Y. — *AI models collapse when trained on recursively generated data* (*Nature* 631(8022), pp. 755–759, 2024) · [link](https://doi.org/10.1038/s41586-024-07566-y) | The same hazard in generative models trained repeatedly on generated data. |
| SRC-001 | NIST — *AI Risk Management Framework* · [link](https://www.nist.gov/itl/ai-risk-management-framework) | The **Manage** function: ongoing post-deployment monitoring and response, and the requirement that controls be measured rather than assumed. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Maintain a versioned evaluation set not drawn from system-influenced production data; version prompt, corpus, config and model together so regressions can be attributed. |
| **Organizational** | Name the person authorized to decide the system has degraded, and fund the capability as an operating cost. Monitoring without that authority is watching, not improving. |
| **Client-facing** | Explains why an AI service needs ongoing attention even when nothing has broken, and what the provider is committing to after go-live. |
| **LLM-native** | Degradation is silent and requires no change to the code. And a loop fed by its own output produces self-agreement that is indistinguishable from improvement unless one measurement channel stays independent. |

---

*Last updated: v1.1 · December 2026*
