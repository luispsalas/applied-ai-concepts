<!--meta
category: Human Oversight
short: Trusting an AI system as much as its real abilities deserve, for the task in front of you
aliases: [calibrated trust, appropriate reliance, appropriate trust, overtrust, undertrust, under-reliance, algorithm aversion, misuse and disuse of automation, how much should I trust AI]
tags: [AI Literacy, Evaluation]
established: established
-->
[Applied AI Concepts](../README.md) › [Human Oversight](../glossary/categories.md#human-oversight) › Trust Calibration

# Trust Calibration

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
Trusting an AI system as much as its real abilities deserve, for the task in front of you.

---

## Technical definition

Trust is calibrated when it matches what a system can really do. The idea comes from research on automation in the 1980s and 1990s, and Lee and See's 2004 review gave it the form most later work uses. They describe two ways to miss:

- **Overtrust:** trust exceeds the system's abilities, and people use it where it fails. The research calls this *misuse*.
- **Distrust:** trust falls short of the system's abilities, and people ignore help that would have been right. The research calls this *disuse*.

**Lee and See separate three properties, and an average level of trust shows only the first.**

| Property | The question it answers |
|---|---|
| **Calibration** | Does the level of trust match the level of ability? |
| **Resolution** | When the system's ability changes a lot, does trust change with it? |
| **Specificity** | Does trust differ between the system's functions, and between one moment and another? |

Specificity matters most with general-purpose AI. One assistant can be dependable at rewriting a paragraph and poor at counting the words in it, so a single level of trust for the whole product will be wrong somewhere.

**Trust and reliance are different things.** Trust is an attitude, and reliance is what a person does. Someone can distrust a system and follow it anyway because there is no time to check. *Appropriate reliance* means following the system when it is right and keeping your own judgment when it is wrong. It can be observed, by comparing what people decided with what was correct:

| | The person follows it | The person rejects it |
|---|---|---|
| **The system is right** | Appropriate | Under-reliance |
| **The system is wrong** | Over-reliance | Appropriate |

**The two errors have different causes.** [Automation bias](automation-bias.md) explains much of the first, as people stop checking a system that is usually right. *Algorithm aversion* is an example of the second. In five studies, Dietvorst et al. (2015) found that people who had watched an algorithm make mistakes became less willing to use it, even when they had seen it do better than a human forecaster. They lost confidence in the algorithm faster than in a person who made the same mistake.

**Reducing over-reliance is easier than improving judgment.** Experiments with language models show the difference:

- **Three ways of changing the advice** were tested with 400 people by Bo et al. (2025). They reduced over-reliance and generally did not improve appropriate reliance. In some conditions people became more confident after relying on the model wrongly.
- **Explanations** made people follow both right and wrong answers more often, in a study of 308 people by Kim et al. (2025). Clickable sources worked better. People followed more of the right answers and fewer of the wrong ones.
- **Longer explanations** raised people's confidence even when the answers were no more accurate (Steyvers et al., 2025).
- **Admitting doubt** helped when the system spoke in the first person, as in "I'm not sure, but". People agreed with it less and got more answers right. The same doubt in impersonal wording had a weaker effect that was not statistically significant (Kim et al., 2024).

Explanations are not useless. Another study found that they [reduce over-reliance when they make checking easier](verification.md) than doing the work again.

**Good calibration is worth measuring because combining people and AI does not guarantee a better result.** A meta-analysis of 106 experiments found that people with AI did better on average than people alone, and worse than whichever of the two was better alone (Vaccaro et al., 2024). The losses were in tasks about making decisions. Poor calibration is one possible reason, which the study did not test directly.

---

## Plain-language version

Think of a new colleague. You don't trust them with everything on the first day, and you don't refuse all their help either. You learn what they are good at, where they slip, and what to double-check. Trust calibration is doing the same with an AI system.

You can get it wrong in two ways. If you trust it too much, you pass on its mistakes. If you trust it too little, you waste help that was right, or redo work that was fine.

"Be more skeptical" fixes only the first problem. What you need is to tell the good answers from the bad ones, which means knowing how the system does on *this kind of task*. The best way to find out is to check some of its answers against something you know to be true, and to keep count.

---

## AI literacy notes

1. **There are two ways to be wrong.** Rejecting a correct answer is also an error, and it is harder to notice because nobody reports help that was ignored.
2. **Trust the task, not the product.** "Is this AI reliable?" has no single answer. Ask how it does on the thing you are about to use it for.
3. **How an answer sounds tells you little.** Length, fluency and explanations raise confidence whether or not the answer is right. A source you can open is more useful, if you open it.
4. **One mistake is a small sample.** People often drop a tool after seeing it fail once, even when it does better than the alternative. A run of good answers is a small sample too.
5. **Calibration expires.** A new model version or a new kind of task can change what the system is good at, so old experience may no longer apply.

---

## Governance notes

**Core question:** Do the people using this system rely on it when it is right and overrule it when it is wrong, and how would you know?

**Watch for:**
- Surveys of user trust presented as evidence of good use, when they measure an attitude
- Training or messages whose goal is *more* trust or adoption, with nothing about when to refuse the output
- Success claimed because over-reliance fell, with no count of the correct advice people now reject
- One rule for a whole tool, when its quality differs widely between tasks
- Users left to discover the system's weak areas alone
- A model update released without telling users what changed

**Practice:**
- **Test reliance with known answers.** Include cases where the system is right and cases where it is wrong, and count both kinds of error
- Publish what the system does well and badly, by task, with examples of each ([model card](model-card-system-card.md))
- Show sources that can be opened, and test any explanation or confidence score with real users before trusting it to help
- Give people feedback on how their decisions turned out, since they cannot adjust without it
- Repeat the test when the model, the task or the users change

**Key accountability owner:** the process owner for the workflow, who can see both what the system advised and what people decided.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High on the concept.** It has been used in human-factors research for decades, and both directions of error are well documented.

**Medium on what improves it.** The experiments cited here are peer-reviewed, but they measured short experimental tasks, not everyday work. In the 2024 study of expressed doubt, the system was set up to be wrong half the time. Results may differ for experts who use a tool every day.

**Definitions still vary at the edges.** A systematic review found no single definition of *appropriate trust*, and notes that *calibrated trust*, *appropriate trust* and *appropriate reliance* are often used interchangeably (Mehrotra et al., 2024).

**The idea has critics.** Benk and Sokol (2026, preprint) argue that it suits clear problems with a right answer. In open-ended decisions, where even the goal is uncertain, they say that asking how much to trust the AI can distract from how the decision is being made. The table above has the same limit, because it needs a correct answer to compare with.

---

## Related concepts

- [Automation Bias](automation-bias.md) — why people trust too much, and one half of what calibration has to correct
- [Verification](verification.md) — the check that calibrated trust tells you when to make
- [Confidence vs Accuracy](confidence-vs-accuracy.md) — whether the *system's* confidence matches its results, where this entry is about the person's
- [Human–AI Collaboration Model](human-ai-collaboration-model.md) — the design that decides who does what, where both errors show up
- [Human–LLM Communication Skills](human-llm-communication-skills.md) — calibrating trust per task as a skill people can practice
- [Concealing Uncertainty](concealing-uncertainty.md) — the missing signal that would help people calibrate
- [Explainability (XAI)](explainability-xai.md) — often offered as the fix, with mixed results
- [AI Literacy](ai-literacy.md) — knowing what these systems do well and badly
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — a control that depends on the reviewer relying on the system appropriately
- [AI Companions](ai-companions.md) — reliance that is emotional as well as practical

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-691 | Lee, J. D.; See, K. A. — *Trust in Automation: Designing for Appropriate Reliance* (Human Factors 46(1), pp. 50–80, 2004) · [link](https://doi.org/10.1518/hfes.46.1.50_30392) | The definition used here: overtrust and distrust, and calibration, resolution and specificity as separate properties. |
| SRC-692 | Mehrotra, S.; Degachi, C.; Vereschak, O.; Jonker, C. M.; Tielman, M. L. — *A Systematic Review on Fostering Appropriate Trust in Human-AI Interaction: Trends, Opportunities and Challenges* (ACM Journal on Responsible Computing 1(4), 2024) · [link](https://doi.org/10.1145/3696449) | The history of the idea since 1987, and the lack of a single definition of appropriate trust. |
| SRC-693 | Dietvorst, B. J.; Simmons, J. P.; Massey, C. — *Algorithm aversion: People erroneously avoid algorithms after seeing them err* (Journal of Experimental Psychology: General 144(1), pp. 114–126, 2015) · [link](https://doi.org/10.1037/xge0000033) | People abandoning an algorithm after seeing its mistakes, even when it outperformed a person. Abstract read. ⚠️ Forecasting algorithms, before language models. |
| SRC-694 | Bo, J. Y.; Wan, S.; Anderson, A. — *To Rely or Not to Rely? Evaluating Interventions for Appropriate Reliance on Large Language Models* (CHI, 2025) · [link](https://doi.org/10.1145/3706598.3714097) | Three interventions that cut over-reliance without generally improving appropriate reliance. |
| SRC-695 | Kim, S. S. Y.; Vaughan, J. W.; Liao, Q. V.; Lombrozo, T.; Russakovsky, O. — *Fostering Appropriate Reliance on Large Language Models: The Role of Explanations, Sources, and Inconsistencies* (CHI, 2025) · [link](https://doi.org/10.1145/3706598.3714020) | Explanations raising reliance on right and wrong answers, and sources helping with both. Some authors work at Microsoft. |
| SRC-696 | Kim, S. S. Y.; Liao, Q. V.; Vorvoreanu, M.; Ballard, S.; Vaughan, J. W. — *"I'm Not Sure, But...": Examining the Impact of Large Language Models' Uncertainty Expression on User Reliance and Trust* (ACM FAccT, pp. 822–835, 2024) · [link](https://doi.org/10.1145/3630106.3658941) | The effect of expressed doubt, and how much it depends on the wording. Some authors work at Microsoft. ⚠️ The system was set to be right half the time. |
| SRC-697 | Steyvers, M.; Tejeda, H.; Kumar, A. et al. — *What large language models know and what people think they know* (Nature Machine Intelligence 7(2), pp. 221–231, 2025) · [link](https://doi.org/10.1038/s42256-024-00976-7) | People overestimating the accuracy of answers, more so with longer explanations. |
| SRC-698 | Vaccaro, M.; Almaatouq, A.; Malone, T. — *When combinations of humans and AI are useful: A systematic review and meta-analysis* (Nature Human Behaviour 8, pp. 2293–2303, 2024) · [link](https://doi.org/10.1038/s41562-024-02024-1) | How people with AI compare with people alone and with the better of the two, across 106 experiments. |
| SRC-191 | Vasconcelos, H.; Jörke, M.; Grunde-McLaughlin, M.; Gerstenberg, T.; Bernstein, M.; Krishna, R. — *Explanations Can Reduce Overreliance on AI Systems During Decision-Making* (CSCW, 2023) · [link](https://arxiv.org/abs/2212.06823) | The condition under which explanations help, which is when they make checking cheaper. |
| SRC-699 | Benk, M.; Sokol, K. — *Trust Hinders Bidirectional Human–AI Alignment* (arXiv:2610.15136, 2026) · [link](https://arxiv.org/abs/2610.15136) | The argument that calibrating trust suits well-defined problems and is misapplied to open-ended ones. ⚠️ Preprint that argues a position. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Measure reliance on right and wrong outputs separately. An interface change that lowers over-reliance may only be lowering reliance. |
| **Organizational** | Adoption and trust scores do not show good use. Ask how often people follow wrong answers and how often they reject right ones. |
| **Client-facing** | A fair way to answer "can we trust it?": for these tasks, this much, with this check. |
| **LLM-native** | Your sense of what a model does well was learned on earlier versions and tasks. Test it again when either changes. |

---

*Last updated: v1.0 · December 2026*
