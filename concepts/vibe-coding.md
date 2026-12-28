<!--meta
category: Interaction & Design
short: Building software by telling an AI what you want, often without reading the code it writes
aliases: [vibe-coded software, vibe coded, natural-language programming with AI, spec-driven development, specification-driven development with AI, SDD, AI-written code]
tags: [Agents, Safety]
established: emerging
-->
[Applied AI Concepts](../README.md) › [Interaction & Design](../glossary/categories.md#interaction--design) › Vibe Coding

# Vibe Coding

> **Term status — Emerging.** Real and in use, but definitions still vary between sources. See the confidence level for what is unsettled.

## One-line essence
Building software by telling an AI what you want, often without reading the code it writes.

---

## Technical definition

In vibe coding, a person describes the software in everyday language, a [language model](large-language-models.md) writes the code, and the person steers with further requests until the result looks right. Andrej Karpathy named it in a post in February 2025, where he described accepting every change, no longer reading the edits, and writing code in a way that lets you *"forget that the code even exists."* He had throwaway weekend projects in mind.

**The term now has a strict sense and a loose one.** A review of 266 sources (Siddeeq et al., 2027) separates them:

| Sense | What it means |
|---|---|
| **Strict** | Nobody reads the code line by line. The person accepts or rejects it by watching what the program does. |
| **Loose** | Any software made mainly by prompting in natural language, with whatever amount of review. |

The difference decides how much anyone knows about the result. Simon Willison argued in March 2025 that code which has been reviewed, tested and understood should not be called vibe coding at all. Many later sources use the loose sense, so the label alone does not tell you whether a person checked the code.

**A program that works can still be unsafe.** Judging software by its behavior catches a broken button. It will usually miss a security hole, because an insecure program can look and behave normally. Zhao et al. (2026) gave coding agents 186 feature requests from real projects, all of them places where human programmers had once introduced a vulnerability. The best setup produced working code for 57% of the tasks, and code that was both working and secure for 11.8%. Warning the agent about the specific security risk raised that second figure only to 15.1%. The tasks were chosen because people had already got them wrong once, and the models date from 2025, so these numbers are not a failure rate for everyday use.

**The reported trade is speed now against upkeep later.** In the same review of 266 sources, most comparable reports found short-term gains in productivity, more short-term defects and higher long-term maintenance costs. Each of these findings also had sources reporting the opposite, and few studies looked at the long term. The authors conclude that the evidence does not show whether vibe coding helps or harms on balance.

### Spec-driven development

**Spec-driven development** (SDD) is one response to these problems. The person and the agent first write down what the software should do, and the agent builds from that document. In a chat, the reasons behind a request are lost when the session ends. A written specification can be reviewed by a colleague and read by the next agent.

Agarwal et al. (2026, preprint) interviewed 21 practitioners and studied online discussions and public code repositories. They found:

- **People use it selectively.** Most kept it for larger features and skipped it for small fixes and one-off scripts.
- **Many found agents more reliable with a specification.** They could not tell how much of that came from the models improving in the meantime.
- **The effort moves to planning.** Writing and reviewing the document takes time, and most tool users read it only partly or handed the review to another agent.
- **The document and the code drift apart.** Agents depart from the specification, and specifications are left unchanged when the code moves on.

The authors suggest that much of the benefit may come from the person deciding what they want before handing over the work. If so, any habit of planning first would bring a similar gain.

Specification-driven development is also an older idea. The phrase appeared in software engineering research by 2004, long before AI agents, and there it does not imply that an AI writes the code.

---

## Plain-language version

Imagine having a house built by a very fast builder who never shows you the plans. You say "make the kitchen bigger" and it gets bigger. You walk around, it looks good, and you move in.

For a garden shed, that is fine. For a house where other people will sleep, someone should look at the wiring, and you cannot see the wiring by walking through the rooms.

Vibe coding works the same way. You describe an app, the AI writes it, and you try it out. It can be a wonderful way to make a small tool for yourself or to test an idea. The risk starts when other people rely on it, or when it holds their information, because the serious faults are often the ones you cannot see on the screen.

Writing down what you want before the AI starts is a good habit, as it is with a builder. It makes you decide what matters. It does not replace the inspection.

---

## AI literacy notes

1. **"It works" and "it is safe" are different claims.** Trying the app tests the first one only.
2. **Ask who read the code.** "I built it with AI" can mean a professional reviewed every line, or that nobody did.
3. **Match the checking to the stakes.** A personal tool with no sensitive data can be judged by using it. Anything with logins, payments or other people's information needs review by someone who understands the code.
4. **Asking the same AI whether its code is secure is a weak check.** In the study above, prompting agents to think about security helped only a little.
5. **Write down what you want first.** A few sentences about who will use it, what it must never do and how you will know it works can expose decisions you have not made yet.
6. **Software you cannot read is hard to repair.** Before relying on it, know who could fix it if the AI could not.

---

## Governance notes

**Core question:** For each piece of software that an AI wrote and our organization relies on, who understands it well enough to answer for it?

**Watch for:**
- Prototypes that slide into daily use without a review
- Tools built by staff outside the software team, connected to real data, and unknown to IT
- Passwords or keys written into generated code
- Tests written by the same agent that wrote the code, offered as the only proof that it works
- Specifications that nobody has read, or that no longer match the software
- Claims about faster delivery with no figures on defects or maintenance

**Practice:**
- Set levels by consequence: free use for personal experiments, review before sharing, full software controls for anything with personal data, money or access rights
- Give people a safe place to experiment, with sample data and no connection to live systems
- Require a named person to review the code before it goes live, and record who did it
- Run security scanning and independent tests on generated code, as for any other code
- Record when software was mostly written by AI and how far it was reviewed
- For larger work, agree on a short written specification, and update it when the software changes

**Key accountability owner:** the head of software engineering, jointly with the business owner of each tool.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High that the practice is real and widely discussed.** The term has one clear origin and is used in peer-reviewed software engineering research by many independent groups.

**Medium that working code can hide security faults.** The benchmark is peer-reviewed and tests this directly. It covers Python projects and tasks selected for past vulnerabilities, and it used models that have since been replaced.

**Low on overall productivity and quality.** The review rates the evidence for short-term speed and long-term maintenance cost as weak, because comparable sources disagree. Of its 266 sources, 190 are blogs, videos, posts and other material outside peer review.

**Low on whether specifications improve the code.** Agarwal et al. say most evidence has come from the companies that sell the tools. One preprint that compared 100,247 code changes in 119 open-source projects found no support for five claims made by vendors (Hill, 2026). It measured association, and harder tasks may be the ones that get a specification.

**The term is `emerging`** because sources disagree on whether skipping the code review is part of the definition, and on where vibe coding ends and ordinary AI-assisted programming begins.

---

## Related concepts

- [Verification](verification.md) — establishing that a specific output works, which trying the app does only in part
- [Human Responsibility in AI Use](human-responsibility-in-ai-use.md) — whoever releases the software answers for it, whether or not they read it
- [Cognitive Offloading and Deskilling](cognitive-offloading-deskilling.md) — what happens to the ability to judge code when an AI writes it
- [Harness Paradigm](harness-paradigm.md) — the tools and limits around a coding agent
- [Prompt Engineering](prompt-engineering.md) — stating intent clearly, which a specification does at greater length
- [AI Agent](ai-agent.md) — the kind of system that now does much of the building
- [Shadow AI](shadow-ai.md) — homemade tools that reach real data without approval
- [Supply Chain Risk (AI)](supply-chain-risk-ai.md) — covers invented package names that an attacker could register

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-640 | Karpathy, A. — *There's a new kind of coding I call "vibe coding"* (post on X, February 2, 2025) · [link](https://x.com/karpathy/status/1886192184808149383) | Where the term comes from, and its strict sense. ⚠️ A personal post about hobby projects. |
| SRC-641 | Willison, S. — *Not all AI-assisted programming is vibe coding (but vibe coding rocks)* (2025) · [link](https://simonwillison.net/2025/Mar/19/vibe-coding/) | The case for keeping the strict sense, with Karpathy's post quoted in full. ⚠️ A practitioner's opinion. |
| SRC-642 | Siddeeq, S.; Waseem, M.; Kemell, K.-K.; Saari, M.; Rasku, J.; Abrahamsson, P. — *Vibe Coding in Software Development: A Multivocal Literature Review* (Journal of Systems and Software 245, 2027) · [link](https://doi.org/10.1016/j.jss.2026.113186) | The two senses, and what 266 sources report about speed, defects and maintenance. ⚠️ Counts what sources report and does not measure effects. 190 of the sources are outside peer review. |
| SRC-643 | Zhao, S.; Wang, D.; Zhang, K.; Luo, J.; Li, Z.; Li, L. — *Is Vibe Coding Safe? Benchmarking Vulnerability of Agent-Generated Code in Real-World Tasks* (ICML, 2026) · [link](https://proceedings.mlr.press/v306/zhao26ax.html) | Working code against secure code, and the small effect of security hints. ⚠️ Python projects only, tasks chosen for past vulnerabilities, 2025 models. |
| SRC-644 | Agarwal, S.; Singhal, A.; Macvean, A.; Vasilescu, B.; Breaux, T. — *Spec-Driven Development as Prescribed and as Practiced* (arXiv:2608.25202, 2026) · [link](https://arxiv.org/abs/2608.25202) | How specification-driven work is done, its reported benefits and its costs. ⚠️ Preprint based largely on what practitioners say. Partly funded by a Google research gift, with one author at Google. |
| SRC-645 | Hill, B. — *Does Spec-Driven Development Reduce Defects? An Empirical Test of Industry Claims Across 119 Open-Source Repositories* (SSRN, 2026) · [link](https://doi.org/10.2139/ssrn.6515898) | A test of vendor claims that found no support for them. ⚠️ Preprint. Only the abstract was read. |
| SRC-646 | Ostroff, J. S.; Makalsky, D.; Paige, R. F. — *Agile Specification-Driven Development* (Extreme Programming and Agile Processes in Software Engineering, 2004) · [link](https://doi.org/10.1007/978-3-540-24853-8_12) | Shows that the phrase predates AI agents. Cited only for the term. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Passing the visible tests does not show that generated code is secure. Review and scan it as you would any other code. |
| **Organizational** | Staff can now build tools without the software team. Set rules by consequence, and know which tools hold real data. |
| **Client-facing** | Ask whether AI-written software was reviewed, and by whom, before trusting it with your information. |
| **LLM-native** | A request states part of the intent. Asking about what was left open, before building, may help as much as the building itself. |

---

*Last updated: v1.0 · December 2026*
