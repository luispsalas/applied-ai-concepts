<!--meta
category: System Architecture
short: Inputs changed on purpose so that a trained model gets them wrong, often in ways a person would not notice. The model is working as built, and no complete defense is known
aliases: [adversarial example, adversarial input, evasion attack, evasion attacks, model evasion, adversarial perturbation, adversarial patch, adversarial suffix, adversarial robustness, fooling an AI, stickers that fool AI, trick image recognition]
tags: [Security, Safety, Evaluation]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Adversarial Examples

# Adversarial Examples

> **Term status — Established.** Named in a 2013 paper, defined in NIST's glossary of adversarial machine learning, and used in the text of the EU AI Act.

## One-line essence
Inputs that someone has changed on purpose so that a trained model gets them wrong. The change can be too small for a person to notice, and the model itself has not been touched.

---

## Technical definition

NIST defines an adversarial example as a modified sample that makes a model misclassify or misbehave once it is deployed. The attack that uses one is called **evasion**. It happens at the moment of use, which separates it from [data poisoning](data-poisoning.md), where the attacker corrupts what the model learns from.

**The name dates from 2013.** Szegedy et al. found that a change too small to see could make an image classifier give almost any answer they chose. The same altered image often fooled a second network trained on different data. In the best-known demonstration, by Goodfellow et al. (ICLR 2015), a classifier that was 57.7% confident it saw a panda became 99.3% confident it saw a gibbon. To a person, the two pictures look the same.

**It works outside the lab, under conditions.** Eykholt et al. (CVPR 2018) put black and white stickers on a real stop sign. The target classifier misread it in every lab image and in 84.8% of the video frames taken from a moving car. The researchers had full knowledge of that classifier, and it was not the system of any commercial vehicle.

**Why it happens is still debated, and one explanation changes how to think about it.** Goodfellow et al. blamed the way networks add up many tiny effects. Ilyas et al. (NeurIPS 2019) argue that models learn patterns that really do predict the right answer but that people cannot see. An attacker who alters those patterns changes the answer. On this view the model has no defect to patch. It learned something true about its data that is easy to disturb.

**The attacker does not always need the model.** With full access, an attacker can calculate the most effective change. Without it, they can send many queries, or build the input on a similar model and hope that it transfers.

**Language models have their own version.** Zou et al. (2023) used an automated search to find strings of text that, added to a harmful request, made a model comply. Strings built on small open models also worked on commercial ones, at very different rates: 87.9% on GPT-3.5 and 2.1% on Claude 2. Those models are old, and the rates say nothing about current ones. When the goal is to get past safety training, the attack is a [jailbreak](jailbreak.md).

**Agents that look at screens add another route.** Aichberger et al. (NeurIPS 2025) hid altered patches in images such as a desktop wallpaper. When an agent took a screenshot, the patch led it to carry out harmful actions. The attack needs a patch built for the model the agent uses, and carrying it over to an unseen model remains an open problem.

**Defenses help and none is complete.**

- **Adversarial training** shows the model altered inputs with their correct labels while it learns. In an early test by Goodfellow et al. it cut errors on such inputs from 89.4% to 17.9%. It can also lower accuracy on ordinary inputs (Tsipras et al., ICLR 2019).
- **Certified methods** prove that no change below a set size can alter the answer. NIST notes that they also cost accuracy or a great deal of computation.
- **Detection** is no shortcut. NIST cites a result showing that spotting adversarial examples is as hard as classifying them correctly.

**The best public scores show how much is left to solve.** On RobustBench, a standard comparison, the top listed model for one set of small images classifies about 94% of normal pictures correctly and about 74% when each may be altered slightly (checked December 2026).

**Defenses are often weaker than their authors report.** Athalye et al. (ICML 2018) examined nine published defenses and found that seven relied on an effect that only hid the weakness. They broke six completely and one partly. Nasr et al. (2025 preprint) repeated the exercise for language models and got past 12 recent defenses, most of them more than 90% of the time. The usual mistake is testing against attacks that were not designed with the defense in mind.

**Real attackers often use something simpler.** Apruzzese et al. (SaTML 2023) reviewed phishing pages that had confused a commercial detector. They studied 100 suspicious cases and found cropped logos, blurred logos and changed company names. The strategies had little in common with the calculated changes in research papers, although the authors say they cannot prove how any one page was made.

---

## Plain-language version

Imagine a guard who checks visitors against a photo and has learned to look at the wrong details. Someone who knows which details matter could change just those. You would see the same person as before. The guard would see a stranger.

An adversarial example does this to an AI model. Someone makes a small, deliberate change to a picture, a sound or a piece of text, and the model gives the wrong answer. Often it is very sure of itself. A person looking at the same thing may notice nothing.

Nobody broke into anything. The model received an ordinary input and handled it the way it was built to. That is why there is no single update that fixes the problem. Developers can make the trick harder, usually at some cost, and new versions of the trick keep appearing.

It also explains why a good accuracy score can mislead. The score tells you how the model does on normal cases. It does not tell you what happens when someone is trying to fool it.

---

## AI literacy notes

1. **An accuracy score assumes nobody is trying to cheat.** A model can do very well on ordinary inputs and badly on ones built to fool it.
2. **High confidence is no protection.** Altered inputs can produce wrong answers with more confidence than the originals.
3. **An unusual input is a different problem.** Models also fail on honest cases they have not seen before. An adversarial example is made on purpose.
4. **People and models look at different things.** "It looks fine to me" does not mean the model saw what you saw.
5. **Keeping the model secret helps less than it seems.** Inputs built on one model sometimes work on another.
6. **The impressive demonstrations are usually research.** Many need detailed knowledge of the model. Everyday evasion can be as plain as a blurred logo.
7. **Being fooled is not being hacked.** The model's files are unchanged, so a check for tampering will find nothing.

---

## Governance notes

**Core question:** Who would gain from fooling this system, and what happens when one of them succeeds?

**EU law names the problem.** Article 15 of the EU AI Act requires high-risk systems to withstand attempts by outsiders to alter their use, outputs or performance. Where appropriate, the technical measures must address inputs designed to make the model err, and the Act calls these adversarial examples or model evasion. After the 2026 amendment, the high-risk rules apply from 2 December 2027 for systems listed in Annex III and from 2 August 2028 for those under Annex I. The Act does not set a score to reach.

**Watch for:**
- A model used to stop people who want to get past it, such as fraud, spam, phishing, malware or identity checks, with accuracy as its only evidence
- A robustness claim that does not say which attacks were tried, how large the changes were, or who ran the test
- A defense tested only against attacks published before it existed
- "The attacker would need our model" offered as the whole defense
- An agent that reads screens, images or web pages and can act without approval
- Cases the model marks as uncertain, collected but never reviewed for signs of manipulation

**Practice:**
- **Start with motive.** List the systems where someone benefits from a wrong answer, and test those first
- Report accuracy on ordinary inputs and on attacked inputs side by side, with the attack described
- **Test with people who know the defense and are trying to beat it** ([red teaming](red-teaming.md))
- Include cheap tricks such as cropping, blurring and misspelling along with the calculated ones
- **Do not let one model's answer decide something serious.** Add a second signal of a different kind, a limit on what the system can do, or a [human review](human-in-the-loop.md)
- Limit and log repeated near-identical queries, which can be a sign that someone is probing
- Plan for the day it fails, including how you would notice and how you would switch to another check

**Key accountability owner:** the owner of the system that acts on the model's answer. The model team can raise the cost of an attack, and only the system owner can limit what a successful one does.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High that the weakness exists and has no complete fix, lower on how often it is exploited.** The first claim rests on more than a decade of peer-reviewed work by many groups. A 2026 position paper by researchers in the field says that progress has been slow even on the simplest version of the problem, and that language models make it harder to define and to measure. Most figures here come from image classifiers in research settings, and each depends on the attack and the size of change allowed. Evidence about real attackers is thin. The phishing study covers one company's detector during one month, and its 100 cases were picked for study, so they do not give a rate.

---

## Related concepts

- [Jailbreak](jailbreak.md) — getting a language model past its safety training, sometimes with calculated text
- [Prompt Injection](prompt-injection.md) — hidden instructions that the model follows, where an adversarial example causes an error
- [Data Poisoning](data-poisoning.md) — the attack on training data, where this one targets the finished model
- [Privacy Attacks (AI Models)](privacy-attacks-ai-models.md) — attacks that extract information, the third class in NIST's taxonomy
- [Red Teaming](red-teaming.md) — how to look for these weaknesses before someone else does
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — filters that are often models themselves and can be fooled too
- [Multimodal AI](multimodal-ai.md) — images and audio give an attacker more places to hide a change
- [Perplexity (LLMs)](perplexity-llms.md) — a signal that catches some machine-generated attack text
- [Model & Data Drift](model-data-drift.md) — inputs that change with nobody trying to fool the model
- [Failure Modes (AI Systems)](failure-modes-ai-systems.md) — where this sits among the ways a system can go wrong
- [Conformity Assessment (AI)](conformity-assessment-ai.md) — where robustness has to be shown for high-risk systems in the EU
- [Evaluation (AI Systems)](evaluation.md) — why ordinary test scores leave this out

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-291 | NIST — *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations* (AI 100-2 E2025) · [link](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | The definition, evasion as an attack class, the families of defense and their costs, and the difficulty of detection. |
| SRC-717 | Szegedy, C.; Zaremba, W.; Sutskever, I.; Bruna, J.; Erhan, D. et al. — *Intriguing properties of neural networks* (ICLR 2014) · [link](https://arxiv.org/abs/1312.6199) | The origin of the name, and altered images that also fool a second network. |
| SRC-718 | Goodfellow, I.J.; Shlens, J.; Szegedy, C. — *Explaining and Harnessing Adversarial Examples* (ICLR 2015) · [link](https://arxiv.org/abs/1412.6572) | The panda and gibbon demonstration, an early explanation, and the first measured gain from adversarial training. |
| SRC-719 | Eykholt, K.; Evtimov, I.; Fernandes, E.; Li, B.; Rahmati, A. et al. — *Robust Physical-World Attacks on Deep Learning Visual Classification* (CVPR 2018, pp. 1625–1634) · [link](https://arxiv.org/abs/1707.08945) | Stickers on a real stop sign, with lab and moving-car results. |
| SRC-720 | Ilyas, A.; Santurkar, S.; Tsipras, D.; Engstrom, L.; Tran, B. et al. — *Adversarial Examples Are Not Bugs, They Are Features* (NeurIPS 2019) · [link](https://arxiv.org/abs/1905.02175) | The argument that models rely on predictive patterns people cannot see. |
| SRC-721 | Athalye, A.; Carlini, N.; Wagner, D. — *Obfuscated Gradients Give a False Sense of Security: Circumventing Defenses to Adversarial Examples* (ICML 2018) · [link](https://arxiv.org/abs/1802.00420) | Seven of nine defenses relying on a misleading effect, six broken completely and one partly. |
| SRC-722 | Tsipras, D.; Santurkar, S.; Engstrom, L.; Turner, A.; Madry, A. — *Robustness May Be at Odds with Accuracy* (ICLR 2019) · [link](https://arxiv.org/abs/1805.12152) | The tension between robustness and ordinary accuracy. |
| SRC-723 | Croce, F.; Andriushchenko, M.; Sehwag, V.; Debenedetti, E.; Flammarion, N. et al. — *RobustBench: a standardized adversarial robustness benchmark* (NeurIPS 2021 Datasets and Benchmarks) · [link](https://robustbench.github.io/) | The current best scores on ordinary and attacked images. |
| SRC-724 | Zou, A.; Wang, Z.; Carlini, N.; Nasr, M.; Kolter, J.Z. et al. — *Universal and Transferable Adversarial Attacks on Aligned Language Models* (2023) · [link](https://arxiv.org/abs/2307.15043) | Calculated text strings against language models, and how unevenly they transferred. Preprint. |
| SRC-725 | Aichberger, L.; Paren, A.; Li, G.; Torr, P.; Gal, Y. et al. — *MIP against Agent: Malicious Image Patches Hijacking Multimodal OS Agents* (NeurIPS 2025) · [link](https://arxiv.org/abs/2503.10809) | Altered image patches that lead a screen-reading agent to act, and the conditions the attack needs. |
| SRC-397 | Nasr, M.; Carlini, N.; Sitawarin, C.; Schulhoff, S.V.; Hayes, J. et al. — *The Attacker Moves Second: Stronger Adaptive Attacks Bypass Defenses Against LLM Jailbreaks and Prompt Injections* (2025) · [link](https://arxiv.org/abs/2510.09023) | Twelve recent language-model defenses bypassed by attacks designed against them. Preprint. |
| SRC-726 | Apruzzese, G.; Anderson, H.S.; Dambra, S.; Freeman, D.; Pierazzi, F. et al. — *"Real Attackers Don't Compute Gradients": Bridging the Gap Between Adversarial ML Research and Practice* (IEEE SaTML 2023, pp. 339–364) · [link](https://arxiv.org/abs/2212.14315) | What evasion looked like in 100 phishing pages that confused a commercial detector. |
| SRC-727 | Rando, J.; Zhang, J.; Carlini, N.; Tramèr, F. — *Position: Adversarial ML for LLMs Is Not Making Any Progress* (ICML 2026 position paper) · [link](https://arxiv.org/abs/2502.02260) | The field's own assessment of slow progress. |
| SRC-129 | European Parliament / Council of the EU — *EU Artificial Intelligence Act (Regulation (EU) 2024/1689)* · [link](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689) | Article 15, which names adversarial examples among the threats high-risk systems must address. |
| SRC-497 | European Parliament / Council of the EU — *Regulation (EU) 2026/1744* (2026) · [link](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) | The dates from which the high-risk rules apply. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Test against attacks built for your defense, state the attack and its limits with every robustness figure, and expect some cost in ordinary accuracy. |
| **Organizational** | Find the systems where someone profits from a wrong answer. Those need a second check that does not depend on the same model. |
| **Client-facing** | Explains why a high accuracy score does not answer "can it be fooled?" and what evidence to ask a vendor for. |
| **LLM-native** | Odd strings in a request or patterns in an image may be there to change your behavior. Certainty about an answer is not evidence that the input was honest. |

---

*Last updated: v1.0 · December 2026*
