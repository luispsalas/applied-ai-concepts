<!--meta
category: Observability & Governance
short: Having control over the AI you depend on. The word covers national self-reliance, legal control of data, company control and a sales label, so ask which one is meant
aliases: [AI sovereignty, sovereignty in AI, digital sovereignty, sovereign cloud, sovereign model, national AI, sovereignty washing, AI strategic autonomy]
tags: [Regulatory, Data Governance, Ethics]
established: emerging
-->
[Applied AI Concepts](../README.md) › [Observability & Governance](../glossary/categories.md#observability--governance) › Sovereign AI

# Sovereign AI

> **Term status — Emerging.** In wide use, but the meaning is not settled. Governments, companies and vendors use it for at least five different things, and this entry names them instead of picking one.

## One-line essence
The aim of keeping meaningful control over the AI a country or organization depends on. What counts as control, and who should hold it, changes with the speaker.

---

## Technical definition

There is no agreed definition of sovereign AI, also called AI sovereignty. Researchers at Stanford's Institute for Human-Centered AI describe the idea as underspecified, and say it inherits older unsettled debates about internet, data and digital sovereignty. **At least five meanings are in use.**

| Meaning | Who tends to use it | What it asks for | Its main risk |
|---|---|---|---|
| **Self-reliance** | Governments | Chips, data centers, models and talent at home | Very high cost for something few countries can complete |
| **Room to choose** | Governments, policy researchers | Enough control to switch supplier or carry on if one is cut off | A false sense of security, since suppliers keep much of the leverage |
| **Legal control** | Regulators, public buyers | Data and services answerable to local law only | Mistaking where data is stored for whose law applies to it |
| **Organizational control** | Companies, universities, hospitals | AI run on systems the organization controls | Calling it sovereign while the model and chips still come from elsewhere |
| **A product label** | Vendors | Buying a "sovereign" cloud, model or data center | The seller decides what the word means |

Governments also use the language of trusted allies. In a US-led initiative called Pax Silica, countries cooperate on securing the supply chain for AI. That is shared dependence among partners, and it sits closer to the second meaning than the first.

**Full self-reliance is out of reach for almost everyone.** A 2026 Brookings report reaches that conclusion because AI depends on a chain that crosses borders, from minerals and energy to chips, networks, data and models, with a few choke points. It recommends managing dependence deliberately, layer by layer.

**Projects called sovereign usually have foreign partners.** The Center for a New American Security tracks 184 government-backed projects. In its August 2026 update, more than three-fifths of the infrastructure and model projects disclosed at least one foreign partner, and four-fifths of those involved a US company. The share with no disclosed foreign partner had risen from 31% to 37% since April.

**Control differs by layer.** Holding one layer does not give you the others.

| If you control | You gain | You still depend on others for |
|---|---|---|
| **The building and its power** | Physical access and local jobs | Chips, software and often the operator |
| **The data** | A say over its use and who sees it | The model that processes it |
| **The model's files** | The ability to run it without the maker | Chips, and the next version of the model |
| **Operations and staff** | The ability to keep running and to fix problems | Hardware and software supply |

**Location does not settle legal control.** In a French Senate hearing in June 2025, a Microsoft France executive was asked under oath to guarantee that French citizens' data held under a public contract would never be passed to US authorities without French approval. The answer was that this could not be guaranteed, and that it had never happened.

**One institution has made the idea measurable.** The European Commission scores cloud services it buys on eight kinds of sovereignty, including legal, operational, supply chain and technological. It also sets assurance levels, from data sovereignty up to full sovereignty. This covers cloud purchasing, and it is not a general definition of sovereign AI.

---

## Plain-language version

Think about a town and its water. One town digs its own wells and builds its own treatment plant. Another buys water from a neighbor but signs a good contract and keeps a reserve tank. A third buys bottled water with "local" printed on the label. All three might say they control their water. Only a closer look shows what each can do if the supply stops.

Sovereign AI works the same way. A country may mean building everything itself, which almost none can do. It may mean having enough choice to change supplier. A company may only mean running AI on its own computers. A seller may mean a product with that word in the name.

It helps to ask what would happen on a bad day. If the supplier raised its prices, shut the service or received a legal order from its own government, what could you still do? The answer tells you more than the label.

There is also a question of who gets the control. A government can become more independent from other countries while its citizens gain no new say over how AI is used on them.

---

## AI literacy notes

1. **Ask which meaning is intended.** Two people can agree that AI should be sovereign and want opposite things.
2. **Stored here does not mean governed only by law here.** The provider's home country may have a legal claim too.
3. **"Sovereign" on a product is a claim to check.** Ask which layers it covers and which it leaves out.
4. **An open model helps, up to a point.** You can keep running [open weights](open-source-ai.md) if the maker withdraws. You still need chips, power and people who can operate it.
5. **Control is a matter of degree.** It is more useful to ask how much, and over what, than whether something is sovereign.
6. **More national control is not automatically more control for citizens.** Governments have also used the language of sovereignty to justify censorship and surveillance.
7. **Local infrastructure has local costs.** Data centers need electricity and often water, and the country that hosts them carries that burden.

---

## Governance notes

**Core question:** Which dependency are we trying to reduce, at which layer, and what would we be able to do if that supplier were gone tomorrow?

**Watch for:**
- A strategy or tender that uses "sovereign" without defining it
- Data location offered as the answer to a question about foreign legal access
- A "sovereign" product built on another country's model, chips or cloud, with that dependence left unstated. A Stanford review of offers from five large US companies found that they often rearrange the dependence on those companies instead of removing it
- Sovereignty used to avoid scrutiny, such as a domestic system excused from the evaluation a foreign one would get
- One goal quietly traded for another. Strict rules on keeping data local can strengthen oversight and also limit research cooperation or access to better tools
- National benefit claimed with no account of what citizens, or people in other countries, gain or lose

**Practice:**
- Write down the goal first, such as continuity, legal protection, language and culture, or cost. Each points to a different layer
- Map dependencies by layer, naming the supplier and the country whose law it answers to
- Decide which dependencies are acceptable. Most organizations will keep some on purpose
- Test the exit. Switch a real workload to the alternative and record how long it takes
- Ask vendors in writing who can access the data, who can switch off the service, which foreign laws apply and what is not covered
- Hold domestic systems to the same tests for quality, safety and [bias](bias-ai-systems.md) as foreign ones
- Get legal advice on foreign access to data, since the answer depends on the contract, the provider and the country

**Key accountability owner:** for an organization, the executive who accepts supplier risk, working with legal and security. For a government, the body that sets the goal and answers for the trade-offs.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium.** That the term has several competing meanings is well supported, by a peer-reviewed study of EU policy and by independent policy research. **Confidence is lower on what works.** Most of the evidence is policy analysis from research institutes, many of them based in the United States. Stanford HAI discloses funding from several of the companies it reviewed, though its findings are not flattering to them. There is also little measurement of whether sovereignty programs reduce dependence. The project figures cover only what governments and companies disclose. The grouping into five meanings and the table of layers are this wiki's own synthesis, drawn from the sources below. The subject also changes quickly, so check dates before relying on a figure.

---

## Related concepts

- [Supply Chain Risk (AI)](supply-chain-risk-ai.md) — the same dependencies seen from inside one organization
- [Open-Source AI](open-source-ai.md) — the most common route to keeping a model you can run yourself
- [Local LLMs](local-llms.md) — organizational control in practice, with its costs
- [Model Weight Security](model-weight-security.md) — holding the model yourself means protecting it yourself
- [AI Governance](ai-governance.md) — where goals and accepted dependencies are decided
- [Compliance (AI Systems)](compliance-ai-systems.md) — the legal duties that data location alone does not meet
- [Privacy (AI Systems)](privacy-ai-systems.md) — what legal control of data is meant to protect
- [Systemic Risk (AI)](systemic-risk-ai.md) — what follows when many depend on the same few suppliers
- [Homogenization (AI)](homogenization-ai.md) — the cultural and language concern behind many national models
- [Environmental Cost of AI](environmental-cost-of-ai.md) — the burden that comes with hosting the infrastructure
- [Frontier AI](frontier-ai.md) — the few developers most sovereignty strategies respond to
- [Bluewashing](bluewashing.md) — a related pattern, where a respected label covers a weaker reality

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-564 | Mügge, D. — *EU AI sovereignty: for whom, to what end, and to whose benefit?* (Journal of European Public Policy, 31(8), pp. 2200–2225, 2024) · [link](https://doi.org/10.1080/13501763.2024.2318475) | Shows how the term hides choices, and separates the independence of a jurisdiction from the control its citizens have. |
| SRC-565 | Pava, J.N.; Meinhardt, C.; Cryst, E.; Landay, J.A. (Stanford HAI) — *AI Sovereignty's Definitional Dilemma* (February 2026) · [link](https://hai.stanford.edu/news/ai-sovereigntys-definitional-dilemma) | Why the term is unsettled, and how its meaning shifts by actor, layer and goal. |
| SRC-566 | Meinhardt, C.; Pava, J.N.; Yee, C.; Landay, J.A. (Stanford HAI) — *The Commercial Landscape of AI Sovereignty Offerings* (July 2026) · [link](https://hai.stanford.edu/assets/files/hai-issue-brief-the-commercial-landscape-of-ai-sovereignty-offerings.pdf) | A survey of products sold as sovereign, finding that dependence is often rearranged. ⚠️ Stanford HAI discloses funding from companies in the survey. |
| SRC-567 | Tanner, B.; Kerry, C.F.; Wyckoff, A.; Kyosovska, N.; Renda, A.; Tabassi, E. (Brookings) — *Is AI Sovereignty Possible? Balancing Autonomy and Interdependence* (February 2026) · [link](https://www.brookings.edu/articles/is-ai-sovereignty-possible-balancing-autonomy-and-interdependence/) | Full self-reliance as infeasible for almost any country, with managed dependence as the alternative. |
| SRC-568 | Chavez, P.; Chilukuri, V.; Scanlon, R. (CNAS) — *Sovereign AI Index* (April 2026, updated August 2026) · [link](https://interactives.cnas.org/reports/sovereign-ai-index/) | Counts of government-backed projects and their foreign partners. |
| SRC-569 | European Commission — *Sovereign Cloud Framework explained* (June 2026) · [link](https://commission.europa.eu/news-and-media/news/sovereign-cloud-framework-explained-2026-06-01_en) | An official scoring method for sovereignty in cloud purchasing. |
| SRC-570 | French Senate, inquiry committee on public procurement — *Hearing of Microsoft France, June 10, 2025* (official record, in French) · [link](https://www.senat.fr/compte-rendu-commissions/20250609/ce_commande_publique.html) | Sworn testimony that a guarantee against transfer to US authorities could not be given, and that no such case had occurred. |
| SRC-571 | Yew, R.-J.; Creasey, K.E.; Curtis, T.L.; Venkatasubramanian, S. — *The Commodification of AI Sovereignty: Lessons from the Fight for Sovereign Oil* (2026) · [link](https://arxiv.org/abs/2601.11763) | The product-label meaning, and the risk of sellers defining the word. Preprint. |
| SRC-572 | Syed, M.; Silaghi, M.C.; Abujar, S.; Khushbu, S.A.; El Ahmad, A. — *The Environmental Cost of Digital Sovereignty* (IEEE GHTC 2026) · [link](https://arxiv.org/abs/2607.13443) | Modeled water, energy and carbon burdens of hosting infrastructure in four cases. |
| SRC-573 | US Department of State — *Outcomes of the Second Pax Silica Summit* (fact sheet, June 26, 2026) · [link](https://www.state.gov/releases/office-of-the-spokesperson/2026/06/outcomes-of-the-second-pax-silica-summit) | The allied supply-chain approach. ⚠️ A government's account of its own initiative. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Turn the word into testable requirements for each layer, including who can access, change or switch off the system. |
| **Organizational** | State which dependency worries you before paying extra for a "sovereign" option, and test whether you could leave. |
| **Client-facing** | Gives a plain way to answer "is this sovereign?" by saying what is controlled, by whom, and what is not. |
| **LLM-native** | A model may use the term as if it had one meaning. Ask it to say which sense it is using and for which layer. |

---

*Last updated: v1.0 · December 2026*
