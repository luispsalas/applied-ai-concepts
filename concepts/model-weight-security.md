<!--meta
category: Observability & Governance
short: Keeping a trained model's weights from being stolen or copied. Whoever holds a full copy can run the model without the owner's safeguards, and the copy cannot be recalled
aliases: [weight security, securing model weights, weight theft, weight exfiltration, stolen model weights, protecting model weights, security levels SL1 to SL5]
tags: [Security, Regulatory, Safety]
established: established
-->
[Applied AI Concepts](../README.md) › [Observability & Governance](../glossary/categories.md#observability--governance) › Model Weight Security

# Model Weight Security

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Protecting the files that contain a trained model from theft, copying and unauthorized transfer. A stolen copy works without the owner's controls and cannot be taken back.

---

## Technical definition

A model's **weights** are the numbers it learned in training. They are stored as files, and together with the model's design they are what is needed to run it. Model weight security is the set of controls that keep those files from being copied, taken or altered by anyone without permission, inside or outside the organization.

**Weights deserve separate attention because so much is concentrated in them.** Training a leading model takes large amounts of computing power, data and research. The weights hold the result of all of it. Someone who obtains them skips that cost. They can also run the model privately, where the owner's usage rules, monitoring and [filters](guardrails-ai-systems.md) no longer apply.

**The reference framework comes from RAND.** Its 2024 report describes about 38 distinct ways to attack weights, and says that in most cases a weakness to just one of them can be enough. It proposes five security levels, each defined by the attacker it should stop.

| Level | Should be able to stop |
|---|---|
| **SL1** | Amateur attempts |
| **SL2** | Most opportunistic attacks by professionals |
| **SL3** | Organized cybercrime groups and insiders |
| **SL4** | Most standard operations by leading state-backed groups |
| **SL5** | Most top-priority operations by the most capable states |

The report judged that SL5 was not yet possible in 2024. A 2026 RAND report turns SL3 into 262 specific controls, adapted from an existing US government security catalog and designed to be put in place within six to 12 months.

**Regulators now use the same idea.**

- **European Union.** The Safety and Security chapter of the General-Purpose AI Code of Practice has a section on protecting unreleased model parameters, which is another name for weights. It asks for a registry of every stored copy, encryption, access limits and protection against insiders. It names the RAND report as relevant guidance. The Code is voluntary, and the chapter concerns the few providers whose models carry [systemic risk](systemic-risk-ai.md).
- **California.** SB 53 requires large frontier developers to publish how they secure unreleased weights against unauthorized change or transfer, by insiders or outsiders. It covers developers with more than $500 million in annual revenue.

**Theft can be slowed as well as blocked.** Weight files are very large, so copying them out takes time and can be noticed. Two preprints study this from opposite sides. One shows that attackers could shrink the files 16 to 100 times, which could cut a transfer from months to days (Brown et al., 2026). The other checks a model's outputs for hidden data and reports slowing one form of theft more than 200 times in its tests (Rinberg et al., 2025).

**Open-weight models are a different case.** Once weights are published, there is no longer any value in guarding a particular copy. Keeping weights closed or [releasing them](open-source-ai.md) is a decision to make before this one.

---

## Plain-language version

Think of a restaurant whose whole business rests on one secret recipe book. Years of work went into it. Anyone who photographs the pages can cook the same food somewhere else, without the restaurant's hygiene rules, and the owner cannot make them forget it.

A trained AI model is similar. It is stored in files, and those files are the result of all the money and work that went into training. Whoever copies them has the model. They can run it on their own machines, ignore the rules the company set and remove its safety protections. Changing passwords afterward does not bring the copy back.

So protecting the files has become its own subject. It covers who can open them, how many copies exist, where they are kept and whether anyone would notice a large copy leaving. Employees matter as much as hackers, because some people need real access to do their jobs.

If you only use an AI service, this is mostly the provider's job, and you can ask about it. If your organization has trained or adjusted its own model, those files are yours to protect. They may also carry traces of the private data they were trained on.

---

## AI literacy notes

1. **The weights are the model.** Stealing them is different from stealing a password, because access can be shut off and a copy cannot.
2. **Safety features often sit outside the weights.** Filters, monitoring and account bans protect the service, and they do not travel with a stolen file.
3. **Theft of weights is different from copying a model by asking it questions.** The second is called [model extraction](privacy-attacks-ai-models.md), and it needs only normal access to the service.
4. **It is also different from [data leakage](data-leakage-ai-systems.md)**, where a model reveals information in its answers.
5. **Insiders are part of the threat.** The frameworks here name them alongside outside attackers.
6. **A security level describes the attacker, not a guarantee.** SL3 means "should stop organized crime", and it does not promise that no one gets in.
7. **An open-weight model has no secret weights to protect**, though your own adjusted version of it might.

---

## Governance notes

**Core question:** Where is every copy of the weights we are responsible for, who can reach each one, and would we notice if one left?

**Watch for:**
- Copies nobody tracks, such as old [checkpoints](checkpointing.md), test machines, backups and laptops
- Fine-tuned models left out of the asset inventory because the base model is public. The adjustments and the data behind them are yours
- Weights held by a hosting provider without clear terms on access, deletion and breach notice. In late 2026 the hosting company Fireworks AI disclosed two security incidents in which intruders accessed model files or incomplete models belonging to a small number of customers. One of them began at a third-party cloud provider
- A claim to meet a security level with no independent check behind it
- Silence taken as good news. A study of 16 companies that had made a public commitment on this topic scored 11 of them at zero for what they disclosed. It measured public disclosure, so a zero shows missing information and does not prove weak security

**Practice:**
- Keep a register of every copy of the weights, with an owner and a deletion date
- Reduce the number of copies and the number of people who can reach them
- Encrypt weights in storage and in transit, and log every access
- Watch for unusually large transfers out of the systems that hold weights
- Choose a target level from the attacker you realistically face. Most organizations are closer to the criminal and insider case than to the state-backed one
- Ask providers and hosts how they protect weights, who has checked, and how quickly they would tell you about a theft
- Plan the response in advance, since a stolen copy cannot be recalled. The plan should cover who is told, which data the model may reveal and what to do about exposed keys. See [AI Incident (Reporting)](ai-incident-reporting.md)

**Key accountability owner:** the security lead for the systems that store the weights, with the model owner accountable for knowing which copies exist.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-High.** The term and its meaning are consistent across RAND, the EU Code, California law and independent research. The recommended controls are mostly established security practice applied to a new asset. **Confidence is lower on how often weights are stolen and how well specific defenses work.** Few cases are public, and a theft may go unnoticed or unreported. The RAND levels rest largely on expert judgment, and the experts it interviewed sometimes disagreed. Both studies on slowing theft are preprints tested under the authors' own assumptions. The Fireworks AI details come from the company's own bulletins. The advice for organizations that only fine-tune or host models is this wiki's extension of guidance written for frontier developers.

---

## Related concepts

- [Frontier AI](frontier-ai.md) — the models this field was built around, and the developers the rules address
- [Open-Source AI](open-source-ai.md) — the release decision that removes the need to guard the weights
- [Privacy Attacks (AI Models)](privacy-attacks-ai-models.md) — copying a model through its answers, without touching the files
- [Data Leakage (AI Systems)](data-leakage-ai-systems.md) — information escaping through outputs instead of files being taken
- [Supply Chain Risk (AI)](supply-chain-risk-ai.md) — the risk in what you bring in, where this entry covers what could be taken out
- [Local LLMs](local-llms.md) — running weights yourself makes storing them safely your job
- [Fine-tuning](fine-tuning.md) — how an ordinary organization comes to own weights worth protecting
- [Checkpointing](checkpointing.md) — saved copies of a model in training, which are easy to forget
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — protections that often stay behind when the weights leave
- [Dual Use](dual-use.md) — why a stolen capable model is a public concern as well as a business loss
- [Systemic Risk (AI)](systemic-risk-ai.md) — the EU category that triggers the strongest expectations
- [AI Incident (Reporting)](ai-incident-reporting.md) — what follows when weights are taken

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-483 | Nevo, S.; Lahav, D.; Karpur, A.; Bar-On, Y.; Bradley, H.A.; Alstott, J. (RAND) — *Securing AI Model Weights: Preventing Theft and Misuse of Frontier Models* (2024) · [link](https://www.rand.org/pubs/research_reports/RRA2849-1.html) | The five security levels, the attack routes, why weights are singled out, and the point that published weights no longer need guarding. |
| SRC-558 | Aguirre, J.; Robertson, P.; Comer, S.F.; Malone, M.J.; Hurd, W. (RAND) — *Achieving AI Model Weight Security Level 3 (SL3)* (2026) · [link](https://www.rand.org/pubs/research_reports/RRA4704-1.html) | Turns the third level into 262 controls aimed at organized crime and insiders. |
| SRC-559 | European Commission — *General-Purpose AI Code of Practice, Safety and Security chapter* (July 2025) · [link](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai) | Commitment 6 and Appendix 4.2 on protecting unreleased model parameters, citing the RAND report. |
| SRC-472 | California Legislature — *SB 53, Transparency in Frontier Artificial Intelligence Act* (Chapter 138, Statutes of 2025) · [link](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB53) | The duty on large frontier developers to publish how they secure unreleased weights, and a legal definition of a model weight. |
| SRC-560 | Wang, J.; Huang, K.; Klyman, K.; Bommasani, R. — *Do AI Companies Make Good on Voluntary Commitments to the White House?* (AIES 2025, 8(3), pp. 2625–2636) · [link](https://arxiv.org/abs/2508.08345) | Eleven of 16 companies scored zero on public disclosure about weight security, as of December 2024. |
| SRC-561 | Brown, D.; Rivera, J.-P.; Hendrycks, D.; Mazeika, M. — *Aggressive Compression Enables LLM Weight Theft* (2026) · [link](https://arxiv.org/abs/2601.01296) | Compression that could shorten a theft from months to days, with defenses compared. Preprint. |
| SRC-562 | Rinberg, R.; Karvonen, A.; Hoover, A.; Reuter, D.; Warr, K. — *Verifying LLM Inference to Detect Model Weight Exfiltration* (2025) · [link](https://arxiv.org/abs/2511.02620) | Checking model outputs for weights hidden inside them. Preprint, tested on open models of 3 to 30 billion parameters. |
| SRC-563 | Fireworks AI — *Security Bulletins* (October 10 to November 17, 2026) · [link](https://fireworks.ai/security-bulletins) | A disclosed case of customers' model files being accessed at a hosting provider. ⚠️ The company's own account. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Treat weights as a named asset with a register, encryption, access logs and alerts on large outbound transfers. |
| **Organizational** | Relevant once you fine-tune, host or commission a model. Ask hosts and providers how weights are protected and how you would hear about a theft. |
| **Client-facing** | Explains why a stolen model is a permanent loss, and why "the model is hosted securely" deserves a follow-up question. |
| **LLM-native** | A model cannot tell whether its own weights have been copied, and should not be asked to vouch for their security. |

---

*Last updated: v1.0 · December 2026*
