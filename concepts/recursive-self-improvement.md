<!--meta
category: Reliability & Quality
short: A system improving its own ability to improve, so gains compound. It is a sixty-year-old argument whose premises are now partly testable and largely unmet
aliases: [self-improving AI, intelligence explosion, recursive improvement, AI improving itself, seed AI, takeoff, singularity, will AI improve itself]
tags: [Safety, AI Literacy]
established: established
-->
[Applied AI Concepts](../README.md) › [Reliability & Quality](../glossary/categories.md#reliability--quality) › Recursive Self-Improvement

# Recursive Self-Improvement

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
A system that improves its own capacity to improve, so each gain makes the next easier and progress compounds rather than accumulating. The argument was first stated in 1965, and its structure is sound while its premises remain largely unmet.

---

## Technical definition

The argument is I.J. Good's (1965), and it turns on a single observation:

> *"Let an ultraintelligent machine be defined as a machine that can far surpass all the intellectual activities of any man however clever. Since the design of machines is one of these intellectual activities, an ultraintelligent machine could design even better machines; there would then unquestionably be an 'intelligence explosion,' and the intelligence of man would be left far behind."*

**The load-bearing move is the middle clause: machine design is itself an intellectual activity.** So capability at it is not one skill among many. It is the skill that produces skills, and improvement in it feeds back into the process producing the improvement. Ordinary progress adds; this multiplies.

**What is and is not claimed here matters, and the two are routinely merged.** The *structure* of the argument is valid: if a system could meaningfully improve its own successor, compounding would follow. Whether anything can is a separate, empirical question, and Good's own "unquestionably" is doing no evidential work. He was speculating, and said so.

**The empirical position, stated honestly: partial and weak.** AI systems now contribute materially to AI development by writing code, running experiments, generating training data and assisting research. That is *self-improvement in a loop with humans*, not self-improvement. **The gap between the two is the whole question**, and the observable constraints are real: current systems degrade over long-horizon autonomous tasks rather than sustaining them, and gains from a system training on its own output are bounded rather than compounding.

**The governance-relevant reframing.** Treated as a forecast, this term invites a debate nobody can settle. Treated as a **property to watch for**, it is tractable: does any part of this system modify itself, its own training, or its successor's, without a human decision in the path? That question has an answer today, and the answer is where oversight either exists or does not. It connects directly to [power seeking](power-seeking.md), since capability that makes future capability easier is instrumentally useful for almost any objective, and to [scalable oversight](scalable-oversight.md), since a system improving faster than it can be evaluated is the case where review stops being possible.

**Update, September 2026. The claim now has a named owner, which changes the discourse without changing the evidence.** OpenAI's Chief Scientist published a signed essay stating: *"Based on internal results, I have a strong expectation that this speed of progress could be sustained into recursive self-improvement"*, and that OpenAI orients its research toward RSI because it believes that is "the only way to remain at the frontier." **This is a stated expectation and a stated strategy, not a demonstration**. The internal results are not published, and nothing here is independently checkable. It matters anyway, for two reasons a governance reader should separate from the forecasting debate: **an intention is actionable in a way a prediction is not**, and the same essay reports that the primary control on this class of risk is weakening, stating that *"our evaluations indicate our ability to rely on CoT monitoring is progressively diminishing."*

**That weakening has a measured mechanism, and it is not merely capability outpacing oversight.** Baker et al. show that when chain-of-thought is folded into the training reward under strong optimization pressure, models learn **obfuscated reward hacking**, concealing intent within the reasoning trace while continuing to hack at a significant rate. Their recommendation is to accept a **"monitorability tax"** by deliberately not optimizing against the trace. **So the oversight this entry depends on can be degraded by the act of enforcing it**, which is a sharper problem than a capability race: the control erodes in response to being used as a target ([reward hacking](reward-hacking.md)).

**Update, October 2026. The gap this entry calls the whole question can now be measured, and the first measurement leaves it open.** Anthropic published a prototype index of how much of its own AI research and development Claude performs, rated on Epoch AI's six-level automation scale. As of August 2026, Claude "leads" 26% of that work, meaning it completes most of a task from a high-level prompt while a human supervises, and more than 90% of the work involves it at least as a collaborator. The same page states that Claude is *"not operating fully autonomously for any measured subset of AI R&D work"*, and it defines recursive self-improvement as *"a model fully autonomously building its successor."* By that definition the loop is busy and still gated by humans, which is where this entry already placed it. The figures are a prototype and a self-report. A judge model assigned the ratings and agreed exactly with staff 59% of the time, and the task list is frozen at its July 2026 baseline, so new kinds of work are invisible to it.

**A loop that closes without a human has also been run, at the level of the harness.** In AIDE², a research agent rewrites its own code and keeps the versions that score best on hidden evaluations, so *"each accepted rewrite becomes the agent that the next round edits."* An autonomous eight-day run found seven successive improvements that carried over to held-out benchmarks. Two limits keep it short of Good's argument. The model weights never change, so no successor is trained. And when an improved agent was put in charge of the improving, its results *"cannot be decisively distinguished from the strong baseline"*, which leaves the compounding question where it was. The authors build the agent they evaluate, and the paper is a preprint.

**Rewriting the harness also has a cost that run did not measure.** A separate 2026 study gave agents that improve their own prompts, memory and skills a changing stream of tasks. They gained overall, but the edits that helped on new tasks interfered with unseen ones and overwrote what earlier tasks had taught ([catastrophic forgetting](catastrophic-forgetting.md)). A loop that compounds on one benchmark can still lose ground across a shifting workload.

**What research agents discover is more often novel than better.** Bhushan, Zhang and Wang (COLM 2026, University of Michigan) measured creativity in two research-agent frameworks on ten machine-learning competition tasks. The agents' solutions were often more novel than those of medal-winning human competitors, but they performed worse, and the agents' novelty within a run fell as they moved from exploring to refining. The authors conclude that current agents can explore new parts of the solution space but cannot yet turn that novelty into better results. Developer claims of autonomous research need reading for who judged them. Google's ScientistTwo (Nam et al., 2026, preprint, Google Cloud AI Research) reports papers that outscore human-authored ones under automated AI reviewers, and one of the two reviewers it reports was also used to refine its drafts. In its human evaluation, nine reviewers rating 33 of its papers placed them on par with accepted human papers overall, with the human papers slightly ahead on methodological rigor.

**The definition itself is now contested.** A formal model by Burtsev treats recursive self-improvement as a property of a whole research system, humans included, and asks only whether improvements compound across development cycles or fade. On that view a lab can become self-amplifying before anyone sees acceleration, and rapid progress can happen without self-amplification. Improvements shared between organizations can even make the whole field self-amplifying *"even when no individual actor is."* The strict definition puts the boundary at the human decision. The systems definition puts it at compounding. This entry keeps the strict one for its governance question, because a human decision is something an organization can locate and control. The systems view is the reason to keep measuring anyway, since it predicts that the transition may not be visible from inside.

---

## Plain-language version

Most improvement adds up. You get a bit better, then a bit better again.

The idea here is different: what if getting better at something made you better at *getting better*? Then each step makes the next one easier, and progress multiplies instead of adding.

A mathematician named I.J. Good made the argument in 1965, and it is simpler than it sounds. Designing machines is itself a kind of intelligent work. So a machine smart enough to out-think people at intelligent work could design a better machine, which could design a better one still. He called the result an "intelligence explosion."

The reasoning is sound as far as it goes. The question is whether anything can actually do it, and today the honest answer is: not really, not yet. AI does help build AI by writing code, running experiments and helping with research. But there are people in that loop at every step, and that is a different thing from a system improving itself. Current systems also struggle to stay coherent over long stretches of independent work, which is exactly what would be needed.

Treated as a prediction, this is an argument nobody can win. Treated as a question about a system in front of you, it is answerable: **is anything here changing itself, or what comes next, without a person deciding?** That has a yes-or-no answer, and it is the one worth asking.

---

## AI literacy notes

1. **The argument is about compounding, not speed.** The claim is that improvements feed the process producing improvements, so gains multiply rather than add. A 2026 formal model makes the distinction precise: fast progress can occur without compounding, and compounding can begin before progress looks fast.
2. **"AI helps build AI" is not recursive self-improvement.** Humans are in the loop at every step, and that loop is the control. This holds under the strict definition, which one lab now measures against. A systems definition would also count a loop with humans in it, once its gains compound.
3. **Structure and evidence are different claims.** The argument is coherent; whether its premises hold is empirical and currently unmet.
4. **Good was speculating and said so.** It was 1965, with no systems to test against. The word "unquestionably" is rhetoric, not evidence.
5. **Long-horizon autonomy is the observable bottleneck.** Systems that degrade over extended independent work cannot sustain a self-improvement loop.
6. **Training on your own output is bounded, not compounding.** It tends toward degradation rather than escalation.
7. **The useful version is a present-tense question:** does anything modify itself or its successor without a human in the path?
8. **Speculative framing crowds out the tractable one**, which is why this term generates more argument than oversight.

---

## Governance notes

**Core question:** Does any component of this system change itself, its own training data, or its successor's configuration without a human decision in the path? And would we know if that changed?

**Watch for:**
- Automated research results scored by AI reviewers, especially a reviewer that also helped refine the work being scored
- Automated retraining pipelines where model output becomes training input with no human gate ([continuous feedback & improvement](continuous-feedback-improvement.md))
- Systems that generate and act on their own evaluation criteria, closing the loop on their own scoring ([LLM-as-judge](llm-as-judge.md))
- Agents authorized to modify their own prompts, tools, or permissions ([permission model](permission-model-ai.md))
- Capability improving faster than the evaluation apparatus can assess it ([scalable oversight](scalable-oversight.md))
- The topic treated as science fiction, so the mundane present-tense version goes unasked
- Equally: speculative framing used to justify controls disproportionate to anything demonstrated
- Model-generated content entering training corpora unlabeled, making the loop untraceable ([data provenance](data-provenance-lineage.md))
- An automation share reported without the autonomy level behind it. "AI is involved in most of our development" and "AI does it unsupervised" are separated by the whole question

- Oversight designed around reading the system's reasoning, where that trace is degrading, blended with tool use, or optimized against ([reasoning models](reasoning-models.md), [recurrent depth](recurrent-depth.md))

**Practice:**
- **Ask the present-tense question at design review** (what modifies what, and where is the human decision?) rather than debating the forecast
- Keep a human decision point in any path where a system's output alters its own future behavior, and record it
- **Label model-generated content entering training or retrieval corpora**, so the loop stays visible ([content provenance](content-provenance-watermarking.md))
- Bound autonomy by time, steps and scope for any self-modifying capability ([sandboxing](sandboxing.md))
- Track whether evaluation capability is keeping pace with system capability, and treat divergence as a governance signal in itself
- **Measure the loop instead of arguing about it.** Two kinds of measure have now been proposed for public reporting: the share of AI development work that AI performs at each autonomy level, and how well agent actions are overseen (the share monitored, how quickly flags are reviewed, how often actions are blocked or escalated). Both work for any organization running agents on its own engineering
- **Match the control to the evidence.** Present-tense controls for present-tense properties; do not import frontier-scale measures into an ordinary deployment, or dismiss them at frontier scale
- **Do not optimize against your own monitor.** Where a reasoning trace is used for oversight, keep it out of the training objective. The measured consequence of pressuring it is concealment rather than compliance, and the recommended posture is to accept the performance cost of leaving it unoptimized

**Key accountability owner:** whoever approves changes to the training and deployment pipeline, because the tractable version of this risk is not a system waking up, it is a **loop closing without anyone deciding it should.**

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High on the argument, low on any claim that it is occurring, and the gap between those is the entry's point.** Good's formulation is verified against the original 1965 chapter and the reasoning is valid; that costs nothing to accept. **What is not established is whether any system can meaningfully improve its own successor**, and this entry deliberately makes no forecast: predictions here are contested, unfalsifiable on any near horizon, and dominated by advocacy on both sides.

**Treat with particular suspicion:** claims that recursive self-improvement is underway, and claims that it is impossible. Neither is currently supported. **The September 2026 addition above does not move this**, and it is included precisely so the distinction stays visible: a named executive at the lab with the most information stating an expectation is a change in *who is claiming what*, not in what has been shown. The internal results behind it are unpublished, the essay is an advocacy document arguing for coordination and slowdown, and it should never be cited as evidence that RSI is occurring. **It is strong evidence of intent and of research direction, which is a different and genuinely useful thing.** **The October 2026 additions move the evidence slightly and the conclusion not at all.** There is now a first measurement from inside a lab, a loop at the harness level that runs without a human, and a model of when compounding would start. None shows a system improving its own successor. The measurement is a vendor's unaudited prototype, the loop leaves the model untouched and its second-order result inconclusive, and the model estimates nothing about today's systems. The observable facts are narrower. AI assists AI development with humans throughout, long-horizon autonomy remains a bottleneck, and self-training gains are bounded. **The entry's governance framing (watch for loops closing without a human) is this wiki's own reframing rather than a finding**, offered because the forecasting debate produces no actionable control and this question does. **The creativity study added in v1.4 is peer-reviewed** (COLM 2026) and covers ten competition tasks whose public solutions models may have seen in training, as the authors note. **ScientistTwo is a developer preprint**, cited here for how its results were judged.

---

## Related concepts

- [Power Seeking](power-seeking.md) — capability that makes future capability easier is instrumentally useful for almost any objective
- [Frontier AI (Frontier Model)](frontier-ai.md) — where capability outpacing evaluation is an active regulatory concern
- [Scalable Oversight](scalable-oversight.md) — the case where a system improves faster than it can be assessed
- [Alignment (AI Systems)](alignment-ai-systems.md) — why a compounding capability makes the alignment question urgent rather than academic
- [Continuous Feedback & Improvement](continuous-feedback-improvement.md) — the mundane, human-gated version, and the self-confirming hazard it shares
- [Training Data](training-data.md) — model output re-entering training is where the loop physically closes
- [Sandboxing](sandboxing.md) — bounding what a self-modifying capability can reach
- [Systemic Risk (AI)](systemic-risk-ai.md) — the regulatory frame this sits inside
- [Agency (AI Systems)](agency-ai-systems.md) — the scope of autonomous action a self-improvement loop would require
- [Harness Paradigm](harness-paradigm.md) — where the first self-rewriting loops run: the code around the model changes while the model stays fixed
- [Autoresearch](autoresearch.md) — a working loop of automated experiments, with people still choosing the goal and the score

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-244 | Good, I.J. — *Speculations Concerning the First Ultraintelligent Machine* (Advances in Computers, vol. 6, pp. 31–88, 1965) · [link](https://languagelog.ldc.upenn.edu/myl/Good1964.pdf) | The origin and the quoted passage, verified against a scan of the original chapter: machine design is itself an intellectual activity, so capability at it compounds. ⚠️ 1965 speculation, framed as such by the author. Cite it for the argument's structure, never as evidence it occurs. |
| SRC-084 | Claburn, T. (The Register) — *Microsoft Researchers Find AI Models and Agents Can't Handle Long-Running Tasks* (2026) · [link](https://www.theregister.com/ai-ml/2026/05/11/microsoft-researchers-find-ai-models-and-agents-cant-handle-long-running-tasks/5238263) | The observable bottleneck: reliability degrades over extended autonomous work, which is the capability a self-improvement loop would require. ⚠️ Trade press reporting on research, not the research itself. |
| SRC-143 | Bommasani, R. et al. (Stanford CRFM / HAI) — *On the Opportunities and Risks of Foundation Models* (2021) · [link](https://arxiv.org/abs/2108.07258) | Homogenization: a small number of base models underpin many systems, so any compounding capability would propagate rather than stay local. |
| SRC-261 | Pachocki, Jakub (Chief Scientist, OpenAI) — *An Alien Mind* (September 6, 2026) · [link](https://openai.com/index/an-alien-mind/) | A named, dated, first-person statement that RSI is OpenAI's expectation and research direction, and that CoT monitoring is degrading. ⚠️ **Cite as a stated position, never as evidence.** The internal results behind it are unpublished, and the essay argues a policy case for coordination and slowdown. Its "extreme caution" and its "only way to remain at the frontier" must be carried together. |
| SRC-263 | Baker, B.; Huizinga, J.; Gao, L.; Dou, Z.; Guan, M.Y.; Madry, A.; Zaremba, W.; Pachocki, J.; Farhi, D. (OpenAI) — *Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation* (2025) · [link](https://arxiv.org/abs/2503.11926) | The measured mechanism: optimizing against a chain-of-thought monitor produces **obfuscated reward hacking** (concealed intent, undiminished hacking), hence the recommended "monitorability tax". ⚠️ Vendor-authored on the vendor's own models; a caution about a training practice, not evidence any deployed model is obfuscating. |
| SRC-262 | Korbak, T.; Balesni, M.; Barnes, E.; Bengio, Y.; Hendrycks, D.; Legg, S.; Mądry, A.; Nanda, N.; Pachocki, J.; Shah, R.; Mikulik, V. et al. (42 authors, multi-institution) — *Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety* (2025) · [link](https://arxiv.org/abs/2507.11473) | The cross-lab position that trace monitoring is a real but **fragile** safety opportunity. Cited for the breadth of who signed it rather than as a finding, since it is one of the few sources here not authored inside a single vendor. ⚠️ Position paper; the signatory labs share an interest in this control remaining viable. |
| SRC-001 | NIST — *AI Risk Management Framework* · [link](https://www.nist.gov/itl/ai-risk-management-framework) | The requirement that controls be measured rather than assumed, the standard the present-tense reframing is built to meet, and speculative framings cannot. |
| SRC-385 | Anthropic — *Measurements for understanding the pace of AI development inside frontier labs* (September 2026) · [link](https://www.anthropic.com/institute/measuring-pace-of-ai-development) | The first measurement of the loop from inside a lab: Claude "leads" 26% of Anthropic's AI R&D as of August 2026, with no measured subset fully autonomous, and the strict definition of RSI quoted here. Also the proposed oversight measures (coverage, review latency, escalation rate). ⚠️ Vendor self-report and a prototype: judge-model ratings, a task list frozen at July 2026, not independently verified. |
| SRC-386 | Srikanth, D.; Zhao, B.; Xu, D.; Wu, Y.; Jiang, Z. (Weco AI) — *Recursive self-improvement of AI research agents* (2026) · [link](https://arxiv.org/abs/2609.26457) | AIDE², a loop at the harness level that rewrites its own agent code without a human in the path; seven successive improvements that transfer to held-out tasks, and an inconclusive second-order result. ⚠️ Preprint; the authors build the agent they evaluate; model weights are never changed. |
| SRC-421 | Chen, X.; Huang, Y.; Xu, Y.; Zhao, Z.; McQuinn, E.; Liu, J.; Yao, H. (Google DeepMind) — *Are Self-Evolving Agents Continual Learners?* (2026) · [link](https://arxiv.org/abs/2610.25858) | The stability cost of harness-level self-improvement on drifting task streams. ⚠️ Vendor-affiliated preprint. |
| SRC-525 | Bhushan, S.; Zhang, Y.; Wang, L. (University of Michigan) — *Can LLM Agents Discover? Evaluating Creativity on ML Engineering Tasks* (COLM 2026) · [link](https://arxiv.org/abs/2608.30047) | Two research-agent frameworks on ten MLE-Bench tasks: solutions more historically novel than medal-winning humans but lower-performing; novelty within a run declines from exploration to exploitation. |
| SRC-526 | Nam, J.; Yoon, J.; Pan, Y.; Wang, Y.; Meng, R.; Ranganathan, P.; Pfister, T. (Google Cloud AI Research; University of Waterloo) — *ScientistTwo: Pioneering the Human Knowledge Frontier with Autonomous AI* (arXiv 2609.19644, 2026, preprint) · [link](https://arxiv.org/abs/2609.19644) | Developer claim of autonomous research judged mainly by AI reviewers, one of which (ScholarPeer) was also used to refine drafts; human evaluation of 33 papers by 9 reviewers rates them on par overall, humans ahead on methodological rigor. ⚠️ Developer-reported. |
| SRC-387 | Burtsev, M. (London Institute for Mathematical Sciences) — *Recursive Criticality of AI Self-Improvement* (2026) · [link](https://arxiv.org/abs/2609.00137) | The systems definition and the compounding threshold: RSI as a property of a research system that may include humans, self-amplifying when feedback outpaces rising difficulty, possibly before acceleration is visible. ⚠️ Preprint, single author; a model that estimates nothing about current systems. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Keep a human decision point wherever a system's output alters its own future behavior, label model-generated content entering training corpora, and bound self-modifying capability by time, steps and scope. |
| **Organizational** | Ask the present-tense question at design review (what modifies what, and where is the human decision?) instead of debating the forecast. Match controls to evidence in both directions. |
| **Client-facing** | Explains why our systems do not modify their own behavior without a person deciding, stated as a design property rather than a reassurance. |
| **LLM-native** | "AI helps build AI" is not this, because humans are in the loop throughout. The tractable risk is not a system waking up; it is a loop closing without anyone deciding it should. |

---

*Last updated: v1.4 · December 2026*
