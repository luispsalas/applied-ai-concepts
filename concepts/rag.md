<!--meta
category: System Architecture
short: A technique that grounds model outputs in retrieved, verifiable information
aliases: [RAG, retrieval augmented generation, search plus generation, document Q&A, grounded retrieval, cache-augmented generation, CAG, preloading the knowledge base]
tags: [Architecture, Data Governance]
established: established
-->
[Applied AI Concepts](../README.md) › [System Architecture](../glossary/categories.md#system-architecture) › Retrieval-Augmented Generation (RAG)

# Retrieval-Augmented Generation (RAG)

> **Term status — Established.** A recognized term of art, in independent use beyond any single originator.

## One-line essence
A technique that grounds language model outputs in retrieved, verifiable information, reducing hallucination by giving the model current, specific content to work from.

---

## Technical definition

Retrieval-Augmented Generation (RAG) is an architecture that combines a retrieval system with a language model in a two-stage pipeline. When a query arrives, the retrieval component searches an external knowledge base and selects the most relevant content. That content is injected into the model's context window alongside the original query, giving the model specific, current information to reason from, rather than relying solely on knowledge encoded during training.

Key components:

- **Retrieval layer:** indexes documents as vector embeddings; retrieves semantically similar content at query time using dense or hybrid (keyword + semantic) search
- **Context injection:** retrieved content is placed in the prompt before the model generates a response; how content is structured and ranked here is a context engineering decision
- **Knowledge base:** the document corpus being searched; its quality, currency, and access controls directly determine output quality and safety

RAG addresses two structural limitations of base language models:
1. **Knowledge cutoff:** training data has a fixed end date; the model has no awareness of events or documents after it
2. **Domain specificity:** model weights encode only what was in the training corpus; proprietary, confidential, or specialized documents are absent by default

A structural limitation that compounds both: **temporal ranking blindness**. Vector similarity has no awareness of document freshness or version status. When a knowledge base contains both a document and its superseded replacement, the older version can outrank the newer one, because vector search measures semantic distance, not recency. Three distinct temporal failure modes require different mitigations: *expiration* (documents whose validity has lapsed), *versioning* (superseded documents that coexist with their replacements), and *temporality* (time-bounded content valid only within a specific window). Addressing these requires architectural layers beyond basic retrieval: explicit document validity classification, post-retrieval reranking gated on both freshness and relevance thresholds, and decay profiles calibrated to content type (policy documents decay differently from mathematical reference material).

**When the knowledge base is small, retrieval can be skipped.** Chan et al. (WWW Companion '25) propose **cache-augmented generation (CAG)**: load all the relevant documents into a long-context model in advance, compute the model's internal state for them once (its key-value cache), and answer every question from that cached state with no retrieval step. The approach is meant for knowledge sources *"of limited, manageable size"*, and the authors state that it *"becomes impractical for significantly larger datasets."* On two question-answering benchmarks with an 8-billion-parameter model, it removed retrieval time and scored highest in most of their comparisons against sparse and dense retrieval. They also suggest hybrids that preload a core of documents and retrieve only for edge cases. The trade-off moves rather than disappears. CAG avoids retrieval errors, but it depends on the model using everything in a long context equally well, which is not guaranteed ([context rot](context-rot.md)).

**The coding agents studied so far skip vector retrieval.** In a source-code study of eleven coding harnesses (Barbaste et al., 2026, preprint), none retrieved code with vector embeddings. All used exact text search, syntax-aware parsing, file patterns and Markdown context files instead. That finding is about code, where names and structure are exact, and it does not carry over to knowledge bases of prose.

**How retrieval is scored changes what the score means.** A question that needs several facts can only be answered if every piece comes back. Tang and Yang built MultiHop-RAG (COLM 2024) to test this: 2,556 questions over a collection of news articles, most needing two to four pieces of evidence, plus 301 that the collection cannot answer. Their retrieval measure is the share of a question's evidence found among the top results. The best setup they tested, with a reranker, found on average 74.7% of the evidence in the top ten chunks and 66.3% in the top four, the more realistic case when only a few chunks fit in the model's context. Retrieval scores can also mislead about answers. Salemi and Zamani (SIGIR 2024) found that scoring retrieved documents against relevance labels for the question correlates only weakly with how well the whole system answers. Their method, eRAG, scores each document by the answer the model gives from that document alone, and it tracked answer quality more closely, improving the correlation (Kendall's τ) by 0.168 to 0.494 over the baselines.

**Most failures happen before the model writes anything, and they need different fixes.** Barnett et al. (CAIN 2024) report seven failure points from three RAG systems they built for research, education and biomedicine. In three of them the model never sees the answer. It is not in the documents, it is in a document that did not rank high enough, or it was retrieved and then dropped when the results were consolidated. In the other four the answer reached the model, which failed to extract it, ignored the requested format, answered at the wrong level of detail, or left part of it out. Their two conclusions bear directly on governance. A RAG system can only be validated while it is in use, and its robustness develops in operation rather than being designed in at the start.

**A system should be able to say "not in these documents", and capable models often do not.** Joren et al. (ICLR 2025) sorted model errors by whether the retrieved context was sufficient to answer the question. The larger models they tested (Gemini 1.5 Pro, GPT-4o, Claude 3.5) answered well when it was, but often gave a wrong answer instead of abstaining when it was not. Smaller models hallucinated or abstained often even when the context was sufficient. Using the sufficiency signal to decide when to abstain raised the share of correct answers among those given by 2 to 10% for Gemini, GPT and Gemma. Sufficiency is still not a clean gate, because the models also answered correctly 35 to 62% of the time from insufficient context.

**Retrieval or the whole document is a cost decision, and it can be made per question.** Li et al. (EMNLP 2024, Industry Track) compared RAG with giving long-context models the full text. With enough resources, long context scored higher on average, and RAG cost far less. Their Self-Route first gives the model only the retrieved chunks and lets it reply that the question is unanswerable from them. Only those questions go on to the full text. Performance stayed comparable to long context while cost fell by 65% for Gemini-1.5-Pro and 39% for GPT-4o. The decision to retrieve can also be learned. Self-RAG (Asai et al., ICLR 2024) trains a model to retrieve only when it needs to and to critique both the passages and its own output.

The acronym is sometimes expanded as *context-augmented generation*. That form has no settled meaning in the literature, so this wiki uses the cache-augmented sense.

---

## Plain-language version

Language models know only what they were trained on, which means their knowledge has a cutoff date and doesn't include your organization's internal documents, policies, or current data.

RAG solves this by connecting the model to a searchable knowledge base at the time of the query. Instead of asking the model to recall information from memory, RAG retrieves the relevant documents first and hands them to the model as reading material before it answers.

The result is a model that can reason over your specific information, not just general knowledge baked in during training. But the quality of those answers is only as good as the documents it's working from.

---

## AI literacy notes

RAG is one of the most widely deployed techniques for making language models useful in organizational contexts, because most organizational use cases require domain-specific or current information the model wasn't trained on.

Five things practitioners need to understand:

1. **RAG shifts the quality ceiling to the knowledge base.** A model working from a stale, inconsistent, or poorly organized knowledge base will produce stale, inconsistent, or poorly reasoned outputs. The retrieval architecture doesn't compensate for knowledge base quality. It inherits it.
2. **Retrieval is not search.** Semantic similarity retrieves content that is conceptually related to the query, which is not the same as content that is factually correct or complete. A retrieved chunk can be semantically relevant and still be the wrong answer.
3. **RAG reduces hallucination risk but does not eliminate it.** The model can still misinterpret, misquote, or confabulate based on retrieved content. Human verification remains necessary for consequential outputs.
4. **Temporal blindness is a structural failure mode, not a data quality gap.** Vector search measures angular distance between embeddings. It has no concept of document age or version status. Older documents with strong semantic overlap can consistently outrank their current replacements without any visible signal in the output. This is not solved by better knowledge base hygiene alone; it requires architectural mitigations: temporal reranking layers, explicit document validity metadata (current / expired / time-bounded), and decay profiles calibrated to content type.
5. **Retrieval is a choice, not a requirement.** When a knowledge base is small and stable enough to fit in a model's context, preloading it (cache-augmented generation) removes the retrieval step and its errors. The cost shifts to how well the model uses a long context, and to recomputing the cache whenever the documents change.

---

## Governance notes

**Core question:** Who owns the knowledge base that RAG retrieves from? And is it governed with the same rigor as any other organizational data asset?

**Watch for:**
- Knowledge base treated as set-and-forget: populated once, never updated, with no process for identifying stale or superseded content. RAG makes the knowledge base authoritative; governance must match that authority. **Temporal blindness compounds this**: vector similarity cannot distinguish document versions, so superseded content can outrank current content in retrieval without any visible signal in the output.
- Access controls not applied to retrieved content: if the retrieval system can surface restricted documents to unauthorized users, the RAG architecture becomes a data access bypass. What the model can retrieve is what the user can effectively read.
- Hallucination assumed solved: RAG reduces hallucination risk, it does not eliminate it. Removing verification steps on consequential outputs because "RAG grounds it" is a governance failure mode.
- Wrong answers logged as "hallucinations" without checking whether retrieval returned the evidence. Most failure points sit in retrieval and context assembly, so the fix usually belongs there and not in the prompt.
- A system that never answers "not in these documents". Capable models tend to answer anyway when the context is insufficient, so a system with no abstention path will turn missing content into confident errors.
- A retrieval change adopted on retrieval scores alone. Relevance labels can track answer quality only weakly, so a retrieval "winner" may not produce better answers.
- A whole knowledge base preloaded into context (cache-augmented generation) for users with different permissions. Retrieval can filter documents per user; a shared preloaded cache gives every user's questions access to everything in it. This follows from the mechanism rather than from a reported incident.

**Practice:**
- Treat the knowledge base as a governed data asset: versioned, owned, with a defined update cadence and explicit retirement criteria for outdated content.
- Apply the same access controls to retrieved content that you would apply to direct document access. The retrieval layer is a data access layer, so govern it accordingly.
- Test questions that need several facts against every piece of evidence they need, include questions the knowledge base cannot answer, and confirm a retrieval change end to end before adopting it.
- For a sample of failures, record which stage failed: missing from the corpus, not retrieved, dropped before the model saw it, or not used by the model. Give the system an explicit way to decline and test that it does so on questions the corpus cannot answer.
- If you preload instead of retrieving, build one cache per permission level, and rebuild it whenever the documents change, so the cache is never older than the knowledge base.

**Key accountability owner:** Knowledge base owner, the role responsible for the quality, currency, and access controls of the document corpus the retrieval system draws from.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High.** RAG has a canonical academic origin (Lewis et al., 2020) and is widely deployed in production. The core retrieval-injection-generation pipeline is stable. Implementation patterns (chunking strategies, re-ranking, hybrid search, agentic RAG) are active development areas. **Cache-augmented generation is newer and less tested:** one short conference paper, one 8-billion-parameter model, two question-answering benchmarks, and answers scored by similarity to reference answers. Read it as evidence that retrieval is optional for small knowledge bases, not as a general replacement for RAG. **The retrieval-evaluation findings come from two peer-reviewed papers:** one benchmark built on English news articles (MultiHop-RAG) and one method compared across several datasets (eRAG). Their figures depend on the embedding models, rerankers and data tested, so cite them for the direction of the effect, not as rates to expect elsewhere. **The failure-point, abstention and routing findings are peer-reviewed but narrow.** The seven failure points come from an experience report on three systems, not a measured sample. The abstention and routing results were tested on 2024 models, and both routing and sufficiency rely on a model judging whether its context answers the question. Two of the four papers are from Google researchers and test Google's models alongside others.

---

## Related concepts

- [Hallucination](hallucination.md) — RAG's primary motivation; reduces but does not eliminate hallucination risk
- [Context Engineering](context-engineering.md) — RAG is a dynamic context injection strategy; context engineering governs how retrieved content is structured and prioritized within the prompt
- [Persistent Synthesis](persistent-synthesis.md) — the knowledge base RAG retrieves from requires the same maintenance discipline as any managed knowledge system; accumulation without synthesis degrades RAG quality over time
- [Harness Paradigm](harness-paradigm.md) — the retrieval layer, knowledge base access controls, and logging of retrieved content are harness-layer design decisions
- [Grounding](grounding.md) — RAG is the most common technical implementation of grounding in production systems
- [Context Window](context-window.md) — the physical constraint that bounds how much retrieved content can be injected per query, and how large a knowledge base cache-augmented generation can preload
- [Context Rot](context-rot.md) — why a preloaded long context is not used uniformly, the main limit on skipping retrieval
- [Embeddings](embeddings.md) — the representation layer that makes semantic retrieval possible

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-020 | Lewis, P. et al. — *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks* (arXiv:2005.11401, 2020) · [link](https://arxiv.org/abs/2005.11401) | Canonical paper introducing the RAG architecture: retriever-generator pipeline, dense passage retrieval, knowledge-intensive NLP benchmarks. Foundational definition and architectural framing. |
| SRC-028 | Alexander, Emmimal P. — *RAG Is Blind to Time: I Built a Temporal Layer to Fix It in Production* (Towards Data Science, 2026) · [link](https://towardsdatascience.com/rag-is-blind-to-time-i-built-a-temporal-layer-to-fix-it-in-production/) | Production case study for RAG temporal blindness: vector similarity cannot distinguish document freshness or version status; three temporal failure modes (expiration, versioning, temporality); temporal reranking layer with two-axis document classification (validity states × document kinds); content-specific decay profiles; relevance gating to prevent fresh-but-irrelevant results. |
| SRC-052 | Karunakaran Ponon, Nidhin (Towards Data Science) — *How to Build an Efficient Knowledge Base for AI Models* (2026) · [link](https://towardsdatascience.com/how-to-build-an-efficient-knowledge-base-for-ai-models/) | Access controls on retrieved content and RAG as a data access layer: documents role-based access control applied at the chunk level and metadata-driven retrieval, so the knowledge base is a governed access surface, not a passive store. |
| SRC-025 | DAMA International — *DAMA-DMBOK* (2nd ed., 2017) · [link](https://www.dama.org/cpages/body-of-knowledge) | Knowledge base as a governed data asset: standard data-governance treatment (ownership, quality, access) applies to the retrieval corpus, framing RAG content as a managed asset subject to the same controls as any data store. |
| SRC-458 | Chan, B.J.; Chen, C.-T.; Cheng, J.-H.; Huang, H.-H. — *Don't Do RAG: When Cache-Augmented Generation is All You Need for Knowledge Tasks* (WWW Companion '25, short paper) · [link](https://arxiv.org/abs/2412.15605) | Cache-augmented generation: preload a limited, manageable knowledge base into a long-context model and cache its key-value state, answering without retrieval. On SQuAD and HotPotQA with Llama 3.1 8B, removed retrieval time and scored highest by BERTScore in most comparisons; impractical for significantly larger datasets; suggests preload-plus-retrieval hybrids. |
| SRC-486 | Barbaste, P.; Darrigol, T.; Vu, G.; Wiltberger, T. (Wavestone AI Lab) — *Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents. A Source-Code Study of Eleven Systems* (arXiv:2609.00006, 2026) · [link](https://arxiv.org/abs/2609.00006) | Scope limit: none of eleven coding harnesses retrieves code with vector embeddings (July 2026 releases). ⚠️ Preprint; about code, not prose knowledge bases. |
| SRC-504 | Tang, Y.; Yang, Y. — *MultiHop-RAG: Benchmarking Retrieval-Augmented Generation for Multi-Hop Queries* (COLM 2024) · [link](https://arxiv.org/abs/2401.15391) | Multi-hop retrieval benchmark: 2,556 queries over news articles, two to four evidence pieces each, 301 unanswerable; retrieval scored as the share of evidence in the top K; best result 74.7% of evidence in the top 10 and 66.3% in the top 4, with a reranker |
| SRC-509 | Barnett, S.; Kurniawan, S.; Thudumu, S.; Brannelly, Z.; Abdelrazek, M. — *Seven Failure Points When Engineering a Retrieval Augmented Generation System* (CAIN 2024) · [link](https://doi.org/10.1145/3644815.3644945) | Seven failure points from three case studies, three of them before the model sees the answer; validation feasible only in operation, robustness evolving rather than designed in. Experience report. |
| SRC-510 | Joren, H.; Zhang, J.; Ferng, C.-S.; Juan, D.-C.; Taly, A.; Rashtchian, C. — *Sufficient Context: A New Lens on Retrieval Augmented Generation Systems* (ICLR 2025) · [link](https://arxiv.org/abs/2411.06037) | Errors split by whether the context was sufficient: larger models often answer wrongly instead of abstaining when it is not; guided abstention raises correct answers among those given by 2–10%; 35–62% correct even from insufficient context. Google and university authors. |
| SRC-511 | Li, Z.; Li, C.; Zhang, M.; Mei, Q.; Bendersky, M. — *Retrieval Augmented Generation or Long-Context LLMs? A Comprehensive Study and Hybrid Approach* (EMNLP 2024, Industry Track) · [link](https://doi.org/10.18653/v1/2024.emnlp-industry.66) | Long context beats RAG on average when resourced, RAG costs far less; Self-Route sends only the questions the model marks unanswerable from retrieved chunks to the full text, cutting cost by 65% (Gemini-1.5-Pro) and 39% (GPT-4o). Google DeepMind authors. |
| SRC-512 | Asai, A.; Wu, Z.; Wang, Y.; Sil, A.; Hajishirzi, H. — *Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection* (ICLR 2024) · [link](https://arxiv.org/abs/2310.11511) | A model trained to retrieve on demand and to critique retrieved passages and its own output with reflection tokens. |
| SRC-505 | Salemi, A.; Zamani, H. — *Evaluating Retrieval Quality in Retrieval-Augmented Generation* (SIGIR 2024) · [link](https://doi.org/10.1145/3626772.3657957) | Query-document relevance labels correlate only weakly with downstream RAG performance; eRAG scores each document by the answer it produces and improves Kendall's τ by 0.168 to 0.494 |
| SRC-117 | Shi, Kezhan — *10 Common RAG Mistakes We Keep Seeing in Production* (Towards Data Science, 2026) · [link](https://towardsdatascience.com/10-common-rag-mistakes-we-keep-seeing-in-production/) | Production failure taxonomy across four components: document parsing, question interpretation, retrieval mechanisms, and answer generation. Key argument: parsing correctness precedes parameter tuning; structured, typed data flows outperform embedding-only approaches. Grounds the AI literacy note that retrieval is not search, and the governance note that the knowledge base is a governed asset, not a passive store. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Core architectural pattern for deploying language models on organizational data. Informs knowledge base design, retrieval strategy, chunking, and re-ranking decisions. |
| **Organizational** | The technique that makes "AI on our documents" feasible, and explains why the quality of those documents determines the quality of AI outputs. Reframes AI adoption as an information architecture problem. |
| **Client-facing** | Answers the question: "can the AI work with our internal information?", and explains what that requires in terms of knowledge base maintenance and access governance. |
| **LLM-native** | A foundational deployment pattern. Understanding RAG is a prerequisite for understanding most production AI systems that go beyond general-purpose chat. |

---

*Last updated: v1.6 · December 2026*
