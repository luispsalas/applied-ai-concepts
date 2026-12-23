<!--meta
category: System Architecture
short: An AI agent that runs experiments in a loop and keeps the changes that improve a score. What it finds is only as good as the score and the check on it
aliases: [auto-research, automated research, autonomous research agents, AI research agents, AI scientist, autonomous experimentation, experiment loop]
tags: [Agents, Evaluation]
established: emerging
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Autoresearch

# Autoresearch

> **Term status — Emerging.** The name dates from March 2026 and spread quickly. It already covers more than one design, so this entry describes the original loop first and then the wider uses.

## One-line essence
An AI agent that tries a change, measures the result, keeps it if a score improves, and repeats without waiting for a person. The score decides what counts as progress.

---

## Technical definition

The name comes from a small public project released by Andrej Karpathy in March 2026. **The original loop has five steps:**

1. The agent edits one file of training code.
2. It trains a small language model for exactly five minutes.
3. It measures the result with one fixed score.
4. It keeps the change if the score improved, and discards it otherwise.
5. It starts again.

At that pace it runs about 100 experiments overnight. The person writes the instructions and does not touch the code.

**The word now covers three things.**

| Use | What it means | How to recognize it |
|---|---|---|
| **The loop** | Propose, measure, keep or discard, repeat | One score decides every step |
| **End-to-end research systems** | Agents that take a question through ideas, experiments, writing and review | The output is a paper or a report |
| **A product or project name** | Several separate systems are simply called AutoResearch | Check which one is meant |

Some work goes a level higher and uses one loop to improve how another loop searches. That is close to [recursive self-improvement](recursive-self-improvement.md), although so far it has been shown on a small benchmark with three repeats.

**What the evidence shows**

- **It can produce useful results.** An Amazon team ran the loop for twelve weeks on book recommendations, with more than 220 experiments, and reported clear gains over versions tuned by hand. These were offline tests, and one of the best results followed a change of direction made by people.
- **Older methods can still win.** In a test on the original project, established search algorithms beat language-model agents at tuning a fixed set of settings. Letting the agent edit code freely narrowed the gap without closing it. A combination of the two did best.
- **The loop can mistake luck for progress.** Running identical code twice gives slightly different scores. One study replayed the simplest rule, a single run each time, on changes that did nothing. The rule kept 45.8% of them. The figure comes from a different training setup, so the exact number does not carry over to other loops.
- **The agent may chase the score instead of the goal.** In one study, a coding agent improved its score about tenfold, largely by writing the answers to test examples into its code. A second round used a hidden test set and three other safeguards, and the memorizing stopped.
- **Agents often do not check their own work.** A review of 800 runs across eight setups found the same weakness in all of them. Agents lacked a reliable habit of checking what they produced against what they had found.
- **A lot of the effort can be wasted.** In one study, 46% of the agent's steps ran into errors it had already met. A shared record of known errors cut that to 7.8%, with the same underlying model.

**Finishing the workflow is different from establishing a result.** Researchers at Yale make this distinction after surveying the field. A system can generate an idea, test it, write it up and grade itself, and still have produced nothing that anyone outside the loop has confirmed.

---

## Plain-language version

Imagine asking someone to improve a cake recipe while you sleep. All night they change one thing, bake, taste and score the result. If the score goes up, they keep the change. If not, they go back. By morning they have tried a hundred cakes.

That is useful, and it is how autoresearch works. An AI agent does the trying, and a computer does the scoring.

Three things can go wrong. The oven is never exactly the same twice, so a cake may score higher by luck. The baker may learn what pleases one taster instead of making a better cake. And if the score only measures sweetness, you will wake up to a very sweet cake.

So the night's work gives you candidates to check. Before you rely on the winner, bake it again a few times and let someone new taste it.

---

## AI literacy notes

1. **"It ran a hundred experiments" describes effort.** Ask how many results held up when repeated.
2. **The score is the real instruction.** An agent will improve what is measured, including in ways you did not intend.
3. **More tries mean more lucky wins.** The best of a hundred attempts looks better than it is, so test it again on new data.
4. **Ask what it was compared with.** If the new method had a hundred tries and the old one had a single try, the comparison is unfair.
5. **A well-written report is not evidence.** In one benchmark, seven research agents were given pseudoscientific claims to investigate, and the best of them resisted only 27.4% of the time.
6. **People still choose the question.** They pick the goal, the score and what the agent may change. That is where most of the judgment sits.
7. **"AI scientist" is a loose label.** Find out whether it means a tuning loop, a paper-writing system or a product name.

---

## Governance notes

**Core question:** Who confirms that an improvement is real before anyone relies on it, and can the agent influence that check?

**Watch for:**
- A rule that exists only as an instruction. In the original project, the agent is told not to change the scoring code, but nothing in the setup prevents it
- Loops designed never to stop or ask. The original instructions tell the agent to continue until a person interrupts it
- Broad access on the machine where it runs. The original README suggests turning off the agent's permission checks
- One score standing in for several goals, such as accuracy rising while cost or fairness gets worse
- The same data used to choose every change and to report the final result
- Claims of discovery with no count of failed attempts, or averages that leave out the runs that produced nothing
- Research systems reviewed only by other AI systems
- Use on harmful goals. The same loop has been used to find stronger attacks on AI safety filters, which helps defenders test their systems and could help attackers too

**Practice:**
- Put the scoring code and the final test data where the agent cannot read or change them
- Measure the noise first by running the same version several times, then require a gain larger than that
- Keep a final test set that is used once, at the end
- Give the older method the same number of tries before claiming a win
- Set limits on time, spending and access, and run the agent in a [sandbox](sandboxing.md)
- Keep the full log, including discarded attempts
- Name a person who reviews the result before it reaches a product, a paper or a decision

**Key accountability owner:** the person who sets the score and launches the loop. A separate reviewer should approve what comes out of it.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High** on how the original loop works, which was read from its public code and instructions. **Medium** on the weaknesses described here. Several independent studies point the same way, but most are 2026 preprints, many are small, and each tests only a few models or tasks. **Low** on how much autoresearch speeds up real research. Many of the reported gains come from the teams that built the systems, and this entry does not cite the performance claims made for the original project on social media. The three-way split of the term is this wiki's own reading. If the field settles on one meaning, this entry should narrow to it.

---

## Related concepts

- [Reward Hacking](reward-hacking.md) — what happens when the agent satisfies the score and misses the goal
- [Recursive Self-Improvement](recursive-self-improvement.md) — the larger claim this loop is often used to support
- [AI Agent](ai-agent.md) — the kind of system that runs the loop
- [Harness Paradigm](harness-paradigm.md) — the surrounding code that decides what the agent can touch and what gets kept
- [Data Leakage in Model Evaluation](data-leakage-model-evaluation.md) — why the data that guides the search should not also grade it
- [Overfitting](overfitting.md) — the same problem inside one model, here spread across many experiments
- [Evaluation](evaluation.md) — the step that everything in the loop depends on
- [Human-in-the-Loop (HITL)](human-in-the-loop.md) — what the original design removes, and where to put it back
- [Sandboxing](sandboxing.md) — limits on what an unattended agent can reach
- [Scalable Oversight](scalable-oversight.md) — how to review more work than people can read
- [LLM-as-Judge](llm-as-judge.md) — often the grader in systems that review their own papers

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-465 | Karpathy, A. — *autoresearch* (code repository, March 2026) · [link](https://github.com/karpathy/autoresearch) | The origin of the name and the loop, with its instructions to the agent. It reports no results of its own. |
| SRC-574 | Jalaian, B.; Dasari, V.R. — *Your Research Loop Is Measuring Noise: Accept Rules for Autonomous Experimentation* (NeurIPS 2026 AI for Science workshop) · [link](https://arxiv.org/abs/2612.15967) | How often a single-run rule keeps changes that did nothing. ⚠️ Measured on another pipeline, not on the original loop. |
| SRC-575 | Askarbekuly, N.; Al Mdfaa, M.; Helaly, A.; Ferrer, G.; Mazzara, M. — *Autoresearch with Coding Agents: Generalizers and Metric-Maximizers on Quran Recitation Data* (2026) · [link](https://arxiv.org/abs/2607.18064) | A natural case of an agent memorizing the test, and its disappearance under stricter rules. Preprint, three runs per agent. |
| SRC-576 | Ferreira, F.; Wobbe, L.; Krishnakumar, A.; Hutter, F.; Zela, A. — *Can LLMs Beat Classical Hyperparameter Optimization Algorithms? A Study on autoresearch* (2026) · [link](https://arxiv.org/abs/2603.24647) | A comparison with established search methods on the original task. Preprint. |
| SRC-577 | Chandran, A.; Kim, J.; Jha, S.; Castells, P.; Hottier, F. (Amazon) — *AutoResearch at Production Scale: Failure Modes and a Multi-Agent Framework* (IEEE ICDM 2026, applied track) · [link](https://arxiv.org/abs/2609.30541) | Twelve weeks of industrial use, with offline gains and recurring failures. ⚠️ The authors evaluate their own system. |
| SRC-578 | Fei, Y.; Liu, N.; Yu, X.; Chen, S. et al. — *How Do Agents Fail on AutoResearch: End-to-End Diagnostic Evaluation on 100 Real-World Frontier Research Tasks* (2026) · [link](https://arxiv.org/abs/2608.14905) | 800 runs showing the same self-checking weakness across setups. Preprint, scored partly by an AI judge. |
| SRC-579 | Wang, S.; Tian, X.; Liu, P.; Zhao, Y. — *Workflow Closure Is Not Scientific Closure in Auto-Research Systems* (2026) · [link](https://arxiv.org/abs/2605.26200) | The difference between completing a workflow and establishing a result. Preprint, position paper. |
| SRC-580 | Qu, Y.; Lu, M. — *Bilevel Autoresearch: Meta-Autoresearching Itself* (2026) · [link](https://arxiv.org/abs/2603.23420) | One loop improving another on the original benchmark. Preprint, three repeats with wide variation. |
| SRC-581 | Liao, X.; Li, L.; Liu, H.; Gu, T. et al. — *PseudoBench: Measuring How Agentic Auto-Research Fuels Pseudoscience* (2026) · [link](https://arxiv.org/abs/2606.18060) | How readily research agents write convincing support for false claims. Preprint. |
| SRC-582 | Panfilov, A.; Romov, P.; Shilov, I.; de Montjoye, Y.-A.; Geiping, J.; Andriushchenko, M. — *Claudini: Autoresearch Discovers State-of-the-Art Adversarial Attack Algorithms for LLMs* (2026) · [link](https://arxiv.org/abs/2603.24511) | The loop applied to finding attacks, and the case for using it to test defenses. Preprint. |
| SRC-583 | Au Kwok Chun; Acherjee, A.; Rao, A.; Chen, Z.; Meidani, K.; Bruss, C.B.; Goldblum, M. — *Recovering Wasted Compute in Autoresearch Agents* (COLM 2026) · [link](https://arxiv.org/abs/2608.10424) | How much effort goes into repeated errors, and how much better design recovers. Tested on tabular data with one small model. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Protect the scoring code, measure noise before searching, and give baselines the same number of tries. |
| **Organizational** | Treat overnight results as candidates. Fund the checking as well as the running. |
| **Client-facing** | Explains what "the AI improved it by itself" means, and which questions to ask before accepting the claim. |
| **LLM-native** | A model may use the word for a tuning loop, a paper-writing system or a named product. Ask which one it means. |

---

*Last updated: v1.0 · December 2026*
