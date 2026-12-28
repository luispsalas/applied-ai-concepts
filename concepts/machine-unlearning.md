<!--meta
category: Observability & Governance
short: Removing the influence of chosen training data from a model that has already been trained. On large language models, today's methods mostly hide the information, and it can often be brought back
aliases: [unlearning, LLM unlearning, model unlearning, data removal from a model, right to be forgotten in AI, can a model forget my data, make the model forget, delete my data from the model]
tags: [Privacy, Data Governance, Regulatory, Safety]
established: established
-->
[Applied AI Concepts](../README.md) › [Observability & Governance](../glossary/categories.md#observability--governance) › Machine Unlearning

# Machine Unlearning

> **Term status — Established.** Named in a 2015 security paper, defined in NIST's glossary of adversarial machine learning, and used across a large independent research literature.

## One-line essence
Techniques for removing the influence of chosen training data from a model that has already been trained. On large language models, most current methods make the information harder to reach and do not reliably erase it.

---

## Technical definition

NIST describes machine unlearning as selectively removing the influence of specific training data points from a trained model. It gives two reasons to do it: to honor a person's request to have their records removed, and to take away knowledge or capabilities nobody wants the model to have. Cao and Yang gave the process its name in 2015. They added a third reason, which is recovering from data an attacker had planted.

**There are two families, and the difference between them matters more than any single method.**

- **Exact unlearning** retrains the model without the data, from the beginning or from a checkpoint saved before the data was used. The result is a model that never saw it. NIST notes that this gives the stronger privacy guarantee and costs more computation.
- **Approximate unlearning** adjusts the finished model's parameters to reduce the data's influence. It is far cheaper, and what it guarantees depends on the method.

**Exact unlearning can be made cheaper, but only if you plan for it before training.** SISA (Bourtoule et al., 2021) splits the training data into separate shards and trains one model on each, so a deletion request means retraining only the affected part. The authors measured it at 4.63 times faster than full retraining on one simple dataset and 1.36 times faster on ImageNet, with some loss of accuracy. A model that was not built this way cannot be converted afterward.

**On generative models, "unlearning" usually means something weaker.** Cooper et al. (NeurIPS 2025) separate two goals that share the name. *Removal* takes the data's influence out of the model. *Output suppression* makes the model less likely to say something. Most methods for generative models do the second. The authors point out that suppressing an output leaves the information in the model, and that removing one document does not stop the model from producing similar content it learned elsewhere.

**Tests keep finding that suppressed information comes back.**

- **Compressing the model can restore it.** Zhang et al. (ICLR 2025) looked at methods designed to preserve the model's usefulness. On average the models kept 21% of the knowledge they were meant to forget. After 4-bit [quantization](quantization.md), a routine step to make a model cheaper to run, they kept 83%.
- **A little further training can restore it.** Hu et al. (ICLR 2025) fine-tuned unlearned models on small sets of loosely related public text, and the forgotten material returned. Xu et al. (ICML 2026) found the same reversibility across several methods and report that forgetting which is both permanent and harmless to the rest of the model is exceptionally hard to achieve.
- **It does not undo an attack.** Pawelczyk et al. (ICLR 2025) found that existing methods failed to remove the effects of several kinds of [data poisoning](data-poisoning.md), even with a generous computing budget.

**There are costs on the other side too.** MUSE, a benchmark by Shi et al., tested eight methods on 7-billion-parameter language models. Most reduced memorization to some degree. Only one avoided severe privacy leakage, and the methods often made the model worse in general and coped badly with repeated requests.

**Outsiders cannot confirm that it happened.** Park et al. (2026 preprint) describe a provider that changes nothing in its model and only intercepts questions about the deleted records. Tests run through the public interface could not tell it apart from a model that had really been retrained.

---

## Plain-language version

Deleting a file is simple. You find it, remove it, and it is gone. A trained AI model does not keep files. What it learned from your document is spread across the whole model, mixed with everything else it read, and there is no single place to delete it from.

Machine unlearning is the attempt to do it anyway.

The honest way is to train the model again without your document. That works, and for a large model it is so expensive that it is rarely a realistic answer to one person's request.

The cheap way is to adjust the finished model until it stops talking about the thing. This is what people usually mean when they say a chatbot was made to "forget" something. It is a bit like asking someone never to mention a subject again. They may keep their word, but they still know, and the right nudge can bring it out. Researchers have done exactly that, sometimes just by compressing the model or giving it a little more training.

So when a company says your data was removed from its AI, there is a useful question to ask. Was the model retrained without it, or was it taught not to repeat it? The two are very different, and from the outside you cannot tell which one happened.

---

## AI literacy notes

1. **Deleting data from a database does not delete it from a model** that was already trained on it. They are two separate jobs.
2. **"The model no longer says it" and "the model no longer contains it" are different claims.** Most methods for language models support only the first.
3. **A filter is not unlearning.** Blocking an answer on its way out leaves the model unchanged.
4. **Forgetting can be undone by ordinary steps.** Compression and further training are things teams do for other reasons.
5. **Removing one source may not remove the fact.** If it appears in other documents, the model can still produce it.
6. **You cannot check it by asking the chatbot.** A refusal or a blank answer shows how the system responds and says nothing about what the model holds.
7. **The easiest data to delete is data that was never used for training.** Documents a system looks up at the moment of asking can be removed like any other file ([RAG](rag.md)).

---

## Governance notes

**Core question:** If someone asks us to delete their data and a model was already trained on it, what can we actually do, and what can we truthfully tell them?

**The legal position is open, so treat it as a question for counsel.** GDPR Article 17 gives people a right to have personal data erased, with exceptions such as legal obligations and some research. It does not mention AI models. The European Data Protection Board's Opinion 28/2024 says that a model trained on personal data cannot always be considered anonymous, and that this has to be judged case by case. Where data was processed unlawfully, it says authorities may order part of a dataset erased or, if that is not possible, the whole dataset or the model itself, subject to proportionality. The Opinion mentions unlearning once, as a technique controllers could assess when someone claims the model repeats their data. It does not say that unlearning satisfies an erasure request.

**Watch for:**
- A vendor saying data was "unlearned" or "removed from the model" without naming the method or the test
- An output filter reported to a customer or regulator as deletion
- Unlearning tested once, before the model was compressed or fine-tuned for release
- Evidence that consists only of the model declining to answer
- Unlearning used as the remedy for poisoned training data
- Repeated deletion requests handled one by one, with no check on what they do to overall quality
- An unlearned model released with open weights, where anyone can train it further ([open source AI](open-source-ai.md))

**Practice:**
- **Decide before training what may enter the weights.** Keep personal and licensed data that may have to be deleted in a store you control, where deletion works ([data minimization](data-minimization.md))
- Record which data trained which model version, so a request can be answered at all ([data provenance](data-provenance-lineage.md))
- **Say which claim you are making:** retrained without the data, adjusted to suppress it, or filtered at the output
- Test the exact version you will deploy, after compression and any later training, and include attempts to recover the information
- Batch deletion requests into scheduled retraining where retraining is part of the plan, and tell people the timetable
- Ask a vendor for evidence from inside the process, such as training records, since tests on the public interface cannot settle it

**Key accountability owner:** whoever approves data for training. By the time a deletion request arrives, the options that work best have already been taken or lost.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High that current methods for language models often leave recoverable traces; low on how any one method would do on your model.** The first claim rests on several research groups that used different techniques and mostly published at peer-reviewed venues. The figures come from research benchmarks and open models, many of them around 7 billion parameters, and should not be read as rates for commercial systems. The finding that outsiders cannot verify unlearning comes from one 2026 preprint tested mainly on image models. This is an active field, and newer methods claim better resistance to recovery. For models designed for it from the start, and for smaller traditional models, exact unlearning is well understood. The legal question is unsettled, and this entry is not legal advice.

---

## Related concepts

- [Pre-training](pre-training.md) — the stage where data is absorbed, and why it is so hard to take out
- [Training Data](training-data.md) — what a deletion request is aimed at
- [Privacy (AI Systems)](privacy-ai-systems.md) — the rights that make people ask for this
- [Data Minimization](data-minimization.md) — not collecting or training on the data in the first place
- [Privacy Attacks (AI Models)](privacy-attacks-ai-models.md) — how researchers test whether data is still there
- [Data Leakage (AI Systems)](data-leakage-ai-systems.md) — the disclosure unlearning is meant to prevent
- [Differential Privacy](differential-privacy.md) — limits what a model can learn about any one person during training
- [Data Poisoning](data-poisoning.md) — harmful training data that unlearning has so far failed to remove
- [Quantization](quantization.md) — a routine compression step that can bring forgotten information back
- [Fine-tuning](fine-tuning.md) — further training that can do the same
- [Catastrophic Forgetting](catastrophic-forgetting.md) — the opposite problem, where a model loses what it was meant to keep
- [Training Data Attribution](training-data-attribution.md) — estimating what each example contributed, a related and equally hard problem
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — output filters, which block an answer and leave the model as it was
- [Dangerous Capability](dangerous-capability.md) — knowledge that developers try to remove for safety reasons

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-291 | NIST — *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations* (AI 100-2 E2025) · [link](https://csrc.nist.gov/pubs/ai/100/2/e2025/final) | The definition, the two purposes, and the split between exact and approximate methods with their tradeoff. |
| SRC-706 | Cao, Y.; Yang, J. — *Towards Making Systems Forget with Machine Unlearning* (IEEE Symposium on Security and Privacy, 2015, pp. 463–480) · [link](https://doi.org/10.1109/SP.2015.35) | The origin of the name, and recovery from injected data as a reason to unlearn. Read in abstract. |
| SRC-707 | Bourtoule, L.; Chandrasekaran, V.; Choquette-Choo, C.A.; Jia, H.; Travers, A. et al. — *Machine Unlearning* (IEEE Symposium on Security and Privacy, 2021, pp. 141–159) · [link](https://arxiv.org/abs/1912.03817) | SISA training: how it works, its measured speed-ups and its cost in accuracy. |
| SRC-708 | Cooper, A.F.; Choquette-Choo, C.A.; Bogen, M.; Klyman, K.; Jagielski, M. et al. — *Machine Unlearning Doesn't Do What You Think: Lessons for Generative AI Policy and Research* (NeurIPS 2025) · [link](https://arxiv.org/abs/2412.06966) | The distinction between removal and output suppression, why neither replaces the other, and why existing models cannot be converted afterward. |
| SRC-709 | Shi, W.; Lee, J.; Huang, Y.; Malladi, S.; Zhao, J. et al. — *MUSE: Machine Unlearning Six-Way Evaluation for Language Models* (2024) · [link](https://arxiv.org/abs/2407.06460) | Eight methods tested on 7-billion-parameter models, with their privacy leakage and loss of general quality. |
| SRC-710 | Zhang, Z.; Wang, F.; Li, X.; Wu, Z.; Tang, X. et al. — *Catastrophic Failure of LLM Unlearning via Quantization* (ICLR 2025) · [link](https://arxiv.org/abs/2410.16454) | The rise from 21% to 83% of supposedly forgotten knowledge after 4-bit quantization. |
| SRC-711 | Hu, S.; Fu, Y.; Wu, Z.S.; Smith, V. — *Unlearning or Obfuscating? Jogging the Memory of Unlearned LLMs via Benign Relearning* (ICLR 2025) · [link](https://arxiv.org/abs/2406.13356) | Forgotten material returning after light fine-tuning on loosely related public text. |
| SRC-712 | Xu, X.; Yue, X.; Liu, Y.; Ye, Q.; Zheng, H. et al. — *Unlearning Isn't Deletion: Investigating Reversibility of Machine Unlearning in LLMs* (ICML 2026) · [link](https://arxiv.org/abs/2505.16831) | Reversibility across several methods, and how hard permanent, targeted forgetting is. |
| SRC-713 | Pawelczyk, M.; Di, J.Z.; Lu, Y.; Kamath, G.; Sekhari, A. et al. — *Machine Unlearning Fails to Remove Data Poisoning Attacks* (ICLR 2025) · [link](https://arxiv.org/abs/2406.17216) | Existing methods failing to remove the effects of poisoned data. Read in abstract. |
| SRC-714 | Park, S.; Kim, J.; Oh, S.; Hwang, S.; Kim, H. — *Unlearning Mimicry Attack: On the Limits of Black-Box Unlearning Verification* (2026) · [link](https://arxiv.org/abs/2612.30059) | Why tests through a public interface cannot confirm that a provider unlearned anything. Preprint. |
| SRC-715 | European Data Protection Board — *Opinion 28/2024 on certain data protection aspects related to the processing of personal data in the context of AI models* (2024) · [link](https://www.edpb.europa.eu/system/files/2024-12/edpb_opinion_202428_ai-models_en.pdf) | When a model can be considered anonymous, the corrective measures open to authorities, and the single mention of unlearning. |
| SRC-716 | European Union — *GDPR Article 17: Right to erasure ("right to be forgotten")* (Reg. (EU) 2016/679) · [link](https://gdpr-info.eu/art-17-gdpr/) | The right to erasure and its exceptions. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Test for recovery on the version you will ship, after quantization and fine-tuning. If deletion must be real, design for retraining before you train. |
| **Organizational** | Decide what may enter a model before training, because that is the point where control is cheapest. Do not promise deletion when what you have is suppression. |
| **Client-facing** | Gives an honest answer to "can you remove my data from the AI?" and the right follow-up question for a vendor. |
| **LLM-native** | A model that declines to discuss something may still hold it. Its own statement that it forgot is not evidence. |

---

*Last updated: v1.0 · December 2026*
