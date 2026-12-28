<!--meta
category: Knowledge & Memory
short: Estimating which training examples shaped a model's answer. The result is a statistical estimate, not a receipt, which matters for any payment or copyright claim built on it
aliases: [TDA, data attribution, influence functions, fact tracing, which training data caused this answer, where did the model learn this, paying creators for training data]
tags: [Data Governance, Evaluation, Regulatory]
established: established
-->
[Applied AI Concepts](../README.md) › [Knowledge & Memory](../glossary/categories.md#knowledge--memory) › Training Data Attribution

# Training Data Attribution

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
A family of methods for estimating which training examples shaped a particular model output. They produce statistical estimates of influence, and they do not yet work as proof of where an answer came from.

---

## Technical definition

Training data attribution (TDA) asks a counterfactual question. **If this example had not been in the training set, how would the model's behavior have changed?** The exact way to find out is to remove the example, retrain the model and compare. For a large model that is far too expensive to do for every example, so the field consists mostly of ways to approximate the answer.

**The main approaches trade accuracy against cost.**

- **Influence functions** estimate the effect of an example from the model's gradients, without retraining. Koh and Liang brought the technique from 1970s statistics to modern machine learning in 2017.
- **Retraining-based and hybrid methods** train several models on different subsets of the data. TRAK (Park et al., 2023) needs only a handful of trained models to match methods that need thousands.
- **Methods that follow the training process** account for how the model was trained and in what stages, which simpler influence functions ignore (Bae et al., 2024).
- **Similarity methods** look for training examples that resemble the output, either in wording or in the model's internal representation. They are cheap, and resemblance is not the same as cause.

**Influence and evidence are two different things.** This is the finding that matters most for anyone using the results. Akyürek et al. (2022) tested whether TDA could find the training examples that taught a model a given fact. A standard keyword search that never looked at the model did better. Chang et al. (2025) explain why, working with an 8-billion-parameter model and more than 160 billion tokens of training text. Their method was best at finding the examples that *changed the model's prediction*. Keyword search was still better at finding the passages that *state the fact*. Some influential examples only reinforced a common name or a type of relationship. The two did move closer together as models grew.

**Results on small tests may not survive at scale.** The same study re-ran TRAK on a fact-tracing task. With a few hundred candidates per question it scored 0.401 on a scale where 1 is perfect. When it had to search the full set of 19.6 million sentences, the score fell to 0.001.

**How well these methods work on large models is disputed.** Basu et al. (2021) found influence estimates fairly accurate for shallow networks and often wrong for deeper ones. Grosse et al. (2023), at Anthropic, scaled influence functions to models of up to 52 billion parameters and found interpretable patterns. They also state that the estimates are a poor match for the original "what if we removed it" question, and that they could search only part of the training data. Li et al. (2025) tested influence functions on fine-tuned language models and report poor performance in most settings. A 2026 preprint adds that gradient-based scores can track the *format* of an answer more than its subject (Kim et al.).

**Text matching is a separate tool, and it is easy to confuse with attribution.** OLMoTrace finds passages in a model's full training data that match its output word for word, within seconds. It works because the models it covers have open training data. Its authors say the matches should not be read as causes of the output, or as support for it.

---

## Plain-language version

Imagine tasting a soup and trying to work out which ingredient gave it its flavor. The sure way is to cook it again without that ingredient and compare. With a large AI model, "cooking it again" means retraining the whole thing, which costs far too much to repeat for every page it learned from. Training data attribution is a set of shortcuts for estimating the answer.

The shortcuts can be useful. They help researchers see what kind of material pushes a model toward a behavior, and they can help find mislabeled or harmful examples.

They have a limit that surprises people. The page that most influenced an answer may not be the page that contains it. It might only have made a certain name or phrase more familiar. So a result from one of these tools is an informed estimate, and it cannot be read like a footnote.

That matters when money or blame is involved. People have proposed using these methods to pay writers and musicians whose work trained a model. The idea is being studied seriously, but today's estimates can disagree with each other, and people could game them.

---

## AI literacy notes

1. **Attribution gives an estimate, not a source.** It says what probably shaped the answer, with an error that is hard to measure on a large model.
2. **The most influential example may not contain the answer.** Influence and evidence are found by different tools.
3. **A chatbot can describe its training data in general, but it cannot trace a particular answer to it.** A model may correctly name datasets it was trained on, because that information was published and learned, or placed in its instructions. It may also get them wrong, so check against the developer's documentation. What it does not have is a record of which examples shaped the answer it just gave. That is a limit of how models work, and removing its guardrails would not change it. Links from a search or [retrieval](rag.md) step are different, because those documents were actually fetched.
4. **A word-for-word match shows the text was in the training data.** It does not show that the match caused the output.
5. **Outsiders usually cannot run these methods.** They generally need the model's internals and its training data, and most providers release neither in full.
6. **A good result on a small model may not carry over to a large one.** Ask what size of model and dataset was tested.
7. **Different methods can rank the same examples differently.** Part of the reason is that they answer slightly different versions of the question (Li et al., 2026 preprint), so the choice of method is part of the result.

---

## Governance notes

**Core question:** What decision will rest on this attribution, and has the method been tested on a model and dataset of this size for that purpose?

**Watch for:**
- An attribution score presented as proof that a work was used, or that it was not
- Payment or royalty schemes that treat scores as exact shares. A study of music models found that the design of the attribution rule significantly changes how income is distributed (Deng et al., working paper)
- Contributors who can raise their own share. In shared training setups, a single participant could inflate its measured contribution without harming the model (Gao et al., ICML 2026). A separate preprint proves that a standard fairness formula cannot also be fully protected against people splitting their data across false names (Burnat & Davidson, 2026)
- "Our system shows its sources" used to describe text matching, retrieval and attribution as if they were one thing
- Vendor claims of attribution with no method named and no access to the training data for checking
- Attribution offered in place of [provenance](data-provenance-lineage.md) records, which are simpler, more reliable and have to be kept from the start

**Practice:**
- Keep records of what went into the training set, with origin and license. Attribution cannot recover information that was never kept
- Name the method, the model, the data searched and the known error whenever a result is reported
- Check a sample of results by removing the top-ranked examples and retraining a smaller model, where that is affordable
- For a fine-tuned model, attribution is cheaper to run because the added dataset is small and known to you. Test it first even so, since influence functions performed poorly there in the study above
- Use results to guide an investigation, such as which data to review after a bad output, before using them to settle a dispute
- For a legal or payment decision, get specialist advice and treat the score as one piece of evidence. See [Copyright & AI Output](copyright-ai-output.md)

**Key accountability owner:** whoever owns the training or fine-tuning dataset, because attribution is only as useful as the record of what the dataset contains.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium-High.** The term and the question are well established, and most of the technical sources are peer-reviewed. That influence and factual evidence differ is supported by two peer-reviewed studies, which share authors at Google. **Confidence is lower on how well any method works for the largest models.** The published findings conflict, exact answers are not available to check against, and the largest study comes from a model developer. The evidence on payments is early. One source is a working paper, one is a preprint, and the peer-reviewed one covers training shared among several participants, not a commercial model. A 2025 report puts the obstacle to public use mainly on providers' unwillingness or inability to share training data. It gives its authors' judgment and was not peer-reviewed.

---

## Related concepts

- [Training Data](training-data.md) — the corpus these methods search, and the reason access to it decides who can check
- [Data Provenance / Lineage](data-provenance-lineage.md) — the record of what went in, kept from the start instead of estimated afterward
- [Copyright & AI Output](copyright-ai-output.md) — the claims attribution is often proposed to settle, and cannot settle alone
- [Explainability (XAI)](explainability-xai.md) — attribution explains a behavior by its training examples instead of its inputs
- [Mechanistic Interpretability](mechanistic-interpretability.md) — looks at what happens inside the model, where attribution looks at the data that shaped it
- [Data Leakage (AI Systems)](data-leakage-ai-systems.md) — word-for-word reproduction, which matching tools can detect more directly
- [Retrieval-Augmented Generation (RAG)](rag.md) — shows documents fetched for the answer, a different and more checkable kind of source
- [Hallucination](hallucination.md) — a citation made up from memory is not attribution
- [Fine-tuning](fine-tuning.md) — a smaller, known dataset makes attribution cheaper, though not necessarily accurate
- [Content Provenance & Watermarking (C2PA)](content-provenance-watermarking.md) — tracks where a finished piece of content came from, not what trained the model
- [AI Disclosure (Attribution)](ai-disclosure-attribution.md) — a different use of the word, about saying that AI was used
- [Machine Unlearning](machine-unlearning.md) — removing an example's influence, where this estimates it

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-543 | Koh, P.W.; Liang, P. — *Understanding Black-box Predictions via Influence Functions* (ICML 2017, PMLR 70, pp. 1885–1894) · [link](https://arxiv.org/abs/1703.04730) | Brings influence functions from statistics to modern machine learning, as an approximation of removing an example and retraining. |
| SRC-544 | Basu, S.; Pope, P.; Feizi, S. — *Influence Functions in Deep Learning Are Fragile* (ICLR 2021) · [link](https://arxiv.org/abs/2006.14651) | Estimates are fairly accurate for shallow networks and often wrong for deeper ones. |
| SRC-545 | Akyürek, E.; Bolukbasi, T.; Liu, F.; Xiong, B.; Tenney, I. et al. — *Towards Tracing Knowledge in Language Models Back to the Training Data* (Findings of EMNLP 2022, pp. 2429–2446) · [link](https://arxiv.org/abs/2205.11482) | Defines fact tracing and shows a keyword-search baseline beating the attribution methods tested. |
| SRC-546 | Park, S.M.; Georgiev, K.; Ilyas, A.; Leclerc, G.; Madry, A. — *TRAK: Attributing Model Behavior at Scale* (ICML 2023, PMLR 202, pp. 27074–27113) · [link](https://arxiv.org/abs/2303.14186) | Matches methods that need thousands of trained models using only a handful, and frames attribution as counterfactual prediction. |
| SRC-547 | Grosse, R.; Bae, J.; Anil, C.; Elhage, N.; Tamkin, A. et al. (Anthropic) — *Studying Large Language Model Generalization with Influence Functions* (2023) · [link](https://arxiv.org/abs/2308.03296) | Influence functions on models of up to 52 billion parameters, with the authors' own limits on what the estimates mean. ⚠️ Developer-authored preprint. |
| SRC-548 | Bae, J.; Lin, W.; Lorraine, J.; Grosse, R. — *Training Data Attribution via Approximate Unrolling* (NeurIPS 2024) · [link](https://arxiv.org/abs/2405.12186) | Accounts for the training process and its stages, which influence functions leave out. |
| SRC-549 | Chang, T.A.; Rajagopal, D.; Bolukbasi, T.; Dixon, L.; Tenney, I. — *Scalable Influence and Fact Tracing for Large Language Model Pretraining* (ICLR 2025) · [link](https://arxiv.org/abs/2410.17413) | Separates influence from factual evidence at the scale of a full pre-training corpus, and shows a method's score collapsing outside a small test. |
| SRC-550 | Liu, J.; Blanton, T.; Elazar, Y.; Min, S.; Chen, Y. et al. — *OLMoTrace: Tracing Language Model Outputs Back to Trillions of Training Tokens* (ACL 2025 System Demonstrations, pp. 178–188) · [link](https://arxiv.org/abs/2504.07096) | Word-for-word matching against full open training data, with the caution that a match is not a cause. |
| SRC-551 | Li, Z.; Zhao, W.; Li, Y.; Sun, J. — *Do Influence Functions Work on Large Language Models?* (Findings of EMNLP 2025, pp. 14367–14382) · [link](https://arxiv.org/abs/2409.19998) | Poor performance of influence functions on fine-tuned language models in most settings tested. |
| SRC-552 | Kim, S.; Jung, S.; Kim, S.; Oh, S.J.; Oh, A. — *Form Over Content In Gradient-Based Data Attribution Methods* (2026) · [link](https://arxiv.org/abs/2609.19589) | Gradient similarity follows answer format more than task. Preprint, tested on English question-answering benchmarks. |
| SRC-553 | Deng, J.; Jiang, X.; Zhang, S.; Zhang, S.; Lakkaraju, H. et al. — *Computational Copyright: Towards A Royalty Model for Music Generative AI* (working paper, 2023, revised 2025) · [link](https://arxiv.org/abs/2312.06646) | The case for attribution-based royalties, reporting that the approximations track retraining in its music tests and that the rule chosen changes who earns what. |
| SRC-554 | Gao, X.; Hui, B.; Sun, M.-T.; Ku, W.-S. — *On the Fragility of Data Attribution When Learning Is Distributed* (ICML 2026) · [link](https://arxiv.org/abs/2605.15520) | One participant can inflate its own measured contribution without reducing accuracy. |
| SRC-555 | Burnat, F.A.D.; Davidson, B.I. — *Quotient Semivalues for False-Name-Resistant Data Attribution* (2026) · [link](https://arxiv.org/abs/2605.07663) | Proves that exact Shapley fairness and full protection against false names are incompatible, and proposes a partial remedy. Preprint. |
| SRC-556 | Cheng, D.; Bae, J.; Bullock, J.; Kristofferson, D. — *Training Data Attribution (TDA): Examining Its Adoption & Use Cases* (2025) · [link](https://arxiv.org/abs/2501.12642) | Access to training data as the main obstacle to public use. A commissioned report, not peer-reviewed. |
| SRC-557 | Li, Z.; Zhao, W.; Zhang, P.; Sun, J. — *Which Influence Are We Estimating? The Role of Counterfactual Specifications in Data Attribution* (2026) · [link](https://arxiv.org/abs/2609.31214) | Methods can rank examples differently because they estimate different things, beyond approximation error. Preprint. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Choose the method by the question. Use attribution to study influence and search to find evidence, and validate on your own model size before relying on either. |
| **Organizational** | Keep provenance records now. Do not build payments, legal claims or public statements on attribution scores as if they were exact. |
| **Client-facing** | Explains why "which of your sources produced this answer?" has no exact answer for a trained model, and why a system that retrieves documents can do better. |
| **LLM-native** | A model has no access to which examples shaped its output. Naming a training source from memory is generation, not attribution. |

---

*Last updated: v1.0 · December 2026*
