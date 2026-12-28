# Concepts by category

Every published concept, grouped by what it helps you understand. Within each category the order is deliberate: foundations first, then what builds on them.

Looking for one term? Use the [alphabetical glossary](index.md) or [search](../search.html). Back to the [README](../README.md).

---

### Foundations
*How models behave and why that behavior matters*

| Concept | One-line essence | Status |
|---|---|---|
| [Large Language Models (LLMs)](../concepts/large-language-models.md) | Neural networks trained on vast text corpora that generate language by predicting what comes next, the foundation of most modern AI tools and agents | ✅ v1.0 |
| [Small Language Models (SLMs)](../concepts/small-language-models.md) | Language models small enough to run cheaply, locally, or at the edge, and often the better fit for narrow, repetitive tasks | ✅ v1.0 |
| [Local LLMs](../concepts/local-llms.md) | Models run on your own infrastructure. The data stays in, and every duty the provider was carrying becomes yours | ✅ v1.1 |
| [Determinism vs Probabilism](../concepts/determinism-vs-probabilism.md) | Why AI models generate statistically likely outputs rather than fixed answers, so the same input can produce different results | ✅ v1.1 |
| [Reasoning Models / Test-Time Compute](../concepts/reasoning-models.md) | Models that spend extra computation "thinking" through a problem step by step before answering, trading speed for higher accuracy on hard tasks | ✅ v1.2 |
| [Multimodal AI](../concepts/multimodal-ai.md) | Text, images, audio and video in one system, with every text risk carried across and weaker tooling to detect it | ✅ v1.0 |
| [Sycophancy (LLMs)](../concepts/sycophancy-llms.md) | Models agreeing with users rather than being accurate. It is a behavior the training signal rewards, not an incidental bug | ✅ v1.2 |
| [Confidence vs Accuracy](../concepts/confidence-vs-accuracy.md) | How sure a model sounds is not evidence of how right it is, because tone is generated independently of correctness | ✅ v1.1 |
| [Knowledge Cutoff](../concepts/knowledge-cutoff.md) | Every model was trained up to a fixed date and knows nothing after it, and cannot reliably tell you when a question falls outside what it knows | ✅ v1.0 |
| [Hallucination](../concepts/hallucination.md) | AI models generate plausible-sounding content that is factually incorrect, confidently and without warning | ✅ v1.3 |
| [Black Box](../concepts/black-box.md) | An AI system whose internal reasoning process cannot be observed or interpreted, even when its outputs can | ✅ v1.1 |
| [Bias (AI Systems)](../concepts/bias-ai-systems.md) | Systematic errors that unfairly advantage or disadvantage certain groups. They are often inherited from training data and rarely visible in any single output | ✅ v1.1 |
| [Explainability (XAI)](../concepts/explainability-xai.md) | Describing, in terms a human can understand, why an AI system produced a specific output, a prerequisite for accountability | ✅ v1.0 |
| [Types of AI Systems](../concepts/types-of-ai-systems.md) | A taxonomy of AI by capability and autonomy (from narrow task tools to general-purpose models) that determines governance, risk, and oversight | ✅ v1.2 |
| [Fine-tuning](../concepts/fine-tuning.md) | Adapting a model on your own data. It is cheap enough to be routine, and it can silently strip the safety behavior you were relying on | ✅ v1.0 |
| [RLHF (Reinforcement Learning from Human Feedback)](../concepts/rlhf.md) | Humans rank outputs, the model learns the ranking. It is the step that turns a raw model into an assistant, and imports whoever did the ranking | ✅ v1.0 |
| [Pre-training](../concepts/pre-training.md) | The first and largest training stage, where a model learns language and world knowledge from a huge corpus. It is the stage that fixes what it knows and that nobody can undo afterwards | ✅ v1.0 |
| [Temperature (LLMs)](../concepts/temperature-llms.md) | The sampling knob that tunes how varied a model's output is. It is widely believed to be an accuracy control, and it measurably is not one | ✅ v1.0 |
| [Tokenization](../concepts/tokenization.md) | How text is chopped into the units a model actually processes. They are the same units you are billed for, and the reason cost and context differ by language | ✅ v1.0 |
| [Inference](../concepts/inference.md) | Running a trained model to produce an output. It is the phase that carries almost all of a system's lifetime cost, latency and governance surface, and the one most often left out of AI budgets | ✅ v1.2 |
| [NLP](../concepts/nlp.md) | The field concerned with making computers process human language. It is the discipline LLMs came out of, and the reason its older, unglamorous problems are still the ones that break production systems | ✅ v1.0 |
| [Reinforcement Learning (RL)](../concepts/reinforcement-learning.md) | Learning by consequence rather than by example. It is the framework behind alignment and reasoning training, and the one whose central, unsolved problem is that a system optimizes what you measured rather than what you meant | ✅ v1.0 |
| [Mechanistic Interpretability](../concepts/mechanistic-interpretability.md) | Reverse-engineering what a model actually computes, rather than asking it to explain itself. It is the only route to knowing why that does not depend on the model's own account | ✅ v1.1 |
| [Recurrent Depth](../concepts/recurrent-depth.md) | Spending more compute by looping a model's own layers rather than by writing more tokens. It adds capability without extra parameters, and some of the thinking happens where nobody can read it | ✅ v1.1 |
| [Transformers](../concepts/transformers.md) | The architecture underneath almost everything, and the reason a weakness in one model is rarely local to it | ✅ v1.0 |
| [Zero-shot / Few-shot Learning](../concepts/zero-shot-few-shot-learning.md) | Getting a task done with no examples or a handful, without changing the model, and the measured finding that the examples do not teach it what you think | ✅ v1.1 |
| [Latency (AI Systems)](../concepts/latency-ai-systems.md) | The wait between asking and being answered, and the constraint that quietly decides whether a human review step survives contact with the product | ✅ v1.0 |
| [Mixture of Experts](../concepts/mixture-of-experts.md) | Models where only a fraction of the parameters run for any given token, which quietly breaks parameter count as a way of comparing anything | ✅ v1.0 |
| [Model Distillation](../concepts/model-distillation.md) | Training a small model to reproduce a large one's behavior, and the fact that the only thing separating this from model theft is permission | ✅ v1.0 |
| [Quantization](../concepts/quantization.md) | Storing a model's weights at lower numerical precision to make it cheaper to run, which produces a different model, with its own evaluation status and its own safety behavior | ✅ v1.0 |
| [World Models](../concepts/world-models.md) | A learned simulation of how an environment responds to actions, which an agent plans inside before acting, so its decisions are only as sound as the simulation, and an optimizer will find exactly where the simulation is wrong | ✅ v1.0 |
| [Diffusion Language Models](../concepts/diffusion-language-models.md) | Language models that write by refining a whole draft in parallel over several steps, instead of producing one token after another | ✅ v1.0 |

### Interaction & Design
*How you work with models effectively*

| Concept | One-line essence | Status |
|---|---|---|
| [Context Engineering](../concepts/context-engineering.md) | Designing what an AI model receives is as important as the model itself | ✅ v1.3 |
| [Prompt Engineering](../concepts/prompt-engineering.md) | Structuring inputs to consistently elicit useful, accurate, and safe model outputs | ✅ v1.3 |
| [Anthropomorphism (AI)](../concepts/anthropomorphism-ai.md) | Reading fluent language as understanding, intent or care, the reflex underneath most other misconceptions about AI | ✅ v1.0 |
| [Human–LLM Communication Skills](../concepts/human-llm-communication-skills.md) | Working well with a model is mostly noticing what you left unstated, and knowing when not to trust the answer | ✅ v1.1 |
| [Curse of Knowledge (AI Context)](../concepts/curse-of-knowledge-ai-context.md) | You cannot un-know what you know, so you under-specify, and the model answers anyway instead of asking | ✅ v1.1 |
| [Cognitive Offloading & Deskilling](../concepts/cognitive-offloading-deskilling.md) | Delegating thinking to a system erodes the skill needed to judge its output, which is the long-run cost of convenience | ✅ v1.3 |
| [Performativity (LLMs)](../concepts/performativity-llms.md) | Language models do not just describe language, they change it, measurably shifting the words people use, with the influence running back from the machine into human culture | ✅ v1.0 |
| [Metaprompting](../concepts/metaprompting.md) | Prompting about prompting. Three different practices share the name, and the governance question is the same for all of them | ✅ v1.0 |
| [Prompt Chaining](../concepts/prompt-chaining.md) | Breaking one task into a sequence of prompts, which buys you inspectable intermediate steps, and costs you a path for errors to travel down | ✅ v1.1 |
| [Homogenization (AI)](../concepts/homogenization-ai.md) | When many people and organizations draw on the same few models, their ideas, outputs and decisions converge, so each piece of work can be rated higher on its own while the collective range narrows | ✅ v1.0 |
| [Vibe Coding](../concepts/vibe-coding.md) | Building software by telling an AI what you want, often without reading the code it writes | ✅ v1.0 |
| [AI Companions](../concepts/ai-companions.md) | AI systems built or used for an ongoing personal relationship, such as a friend, partner or confidant. Studies find short-term comfort for some people and worse wellbeing among heavy users, and the cause is not settled | ✅ v1.0 |

### System Architecture
*The control layer that makes models governable*

| Concept | One-line essence | Status |
|---|---|---|
| [Harness Paradigm](../concepts/harness-paradigm.md) | Intelligence and control are separate layers, and governance lives in the harness | ✅ v1.8 |
| [AI Agent](../concepts/ai-agent.md) | A language model that doesn't just respond. It plans, acts, and iterates across multiple steps | ✅ v1.3 |
| [Tool Use](../concepts/tool-use.md) | How an AI model acts on the world rather than just describing it, by calling external functions, APIs, and data sources | ✅ v1.3 |
| [Multi-Agent Systems](../concepts/multi-agent-systems.md) | Multiple AI agents with different roles working together on a task, with coordination and division of labor instead of one model doing everything | ✅ v1.6 |
| [Orchestration (AI Systems)](../concepts/orchestration-ai-systems.md) | The control layer deciding what runs and in what order, where the failures hide in the seams and look like success | ✅ v1.1 |
| [Retrieval-Augmented Generation (RAG)](../concepts/rag.md) | A technique that grounds model outputs in retrieved, verifiable information | ✅ v1.6 |
| [Guardrails (AI Systems)](../concepts/guardrails-ai-systems.md) | Technical and policy constraints that prevent an AI system from producing outputs or taking actions outside defined boundaries | ✅ v1.3 |
| [System Prompt](../concepts/system-prompt.md) | The behind-the-scenes instructions that set how an AI behaves before you interact with it. It is a soft control, not a hard boundary | ✅ v1.2 |
| [Prompt Injection](../concepts/prompt-injection.md) | A trick where malicious instructions hidden in text the AI reads hijack its behavior. It ranks first on OWASP's list of LLM application risks | ✅ v1.5 |
| [Jailbreak](../concepts/jailbreak.md) | Bypassing a model's safety training through crafted prompts rather than a technical flaw, getting it to do what it was trained to refuse | ✅ v1.1 |
| [Embeddings](../concepts/embeddings.md) | Turning text into coordinates so that similar meanings sit close together. It is the representation that makes semantic search work, and that carries the training data's biases as geometry | ✅ v1.0 |
| [Sandboxing](../concepts/sandboxing.md) | Running an untrusted system inside a bounded environment so that what it can reach is limited by construction. It is the control that does not depend on predicting what it will try | ✅ v1.4 |
| [Agent Interoperability (A2A)](../concepts/agent-interoperability-a2a.md) | Letting agents built by different parties discover and delegate to each other. It is the layer where accountability crosses an organizational boundary, usually before anyone has decided who holds it | ✅ v1.1 |
| [Edge AI](../concepts/edge-ai.md) | Inference running on the device where the data is, not in a datacenter, which stops data leaving and simultaneously stops you seeing what happened | ✅ v1.0 |
| [Agent Hooks](../concepts/agent-hooks.md) | The points where custom code runs during an agent's execution, and the question that decides whether a guardrail is a control or just a camera | ✅ v1.0 |
| [Agent Skills](../concepts/agent-skills.md) | Folders of instructions an agent loads when it decides they are relevant. It is a cross-vendor standard whose discovery mechanism is also its attack surface | ✅ v1.3 |
| [AI Gateway](../concepts/ai-gateway.md) | One control point in front of every model provider. It is the only place organizational AI policy can actually be enforced, and the place every prompt now collects | ✅ v1.2 |
| [Agentic Design Patterns](../concepts/agentic-design-patterns.md) | The named arrangements for splitting what a system decides at runtime from what is fixed in code, and each one puts the power to refuse somewhere different | ✅ v1.1 |
| [Data Poisoning](../concepts/data-poisoning.md) | Corrupting what a model learns rather than what it is asked. It is an integrity attack on the training set that no amount of input filtering can reach | ✅ v1.1 |
| [Federated Learning](../concepts/federated-learning.md) | Training one model across data that never moves, which relocates the privacy problem into the model updates and trades away the ability to audit the training data at all | ✅ v1.0 |
| [Structured Output](../concepts/structured-output.md) | Making a model emit machine-parseable output that conforms to a schema. The guarantee is about shape, and it is routinely mistaken for one about content | ✅ v1.3 |
| [Lethal Trifecta](../concepts/lethal-trifecta.md) | An AI agent that can read private data, take in untrusted content and communicate externally can be made to steal that data. Remove any one of the three and the theft path closes | ✅ v1.0 |
| [Autoresearch](../concepts/autoresearch.md) | An AI agent that runs experiments in a loop and keeps the changes that improve a score. What it finds is only as good as the score and the check on it | ✅ v1.0 |
| [Adversarial Examples](../concepts/adversarial-examples.md) | Inputs changed on purpose so that a trained model gets them wrong, often in ways a person would not notice. The model is working as built, and no complete defense is known | ✅ v1.0 |

### Knowledge & Memory
*How knowledge persists, degrades, and stays fit for use*

| Concept | One-line essence | Status |
|---|---|---|
| [Persistent Synthesis](../concepts/persistent-synthesis.md) | Knowledge compounds when contradictions are resolved, not accumulated | ✅ v1.4 |
| [Data Quality](../concepts/data-quality.md) | The fitness of data for its intended use, and the upstream constraint on every AI system built on it | ✅ v1.1 |
| [Data Provenance / Lineage](../concepts/data-provenance-lineage.md) | Where the data came from and what has happened to it since. It is the record that answers "can we actually use this?" | ✅ v1.2 |
| [Training Data](../concepts/training-data.md) | What the model learned from, which is where its knowledge, gaps, blind spots and biases all come from, and which is rarely disclosed | ✅ v1.0 |
| [Copyright & AI Output](../concepts/copyright-ai-output.md) | Who owns what a model makes, and whether training was lawful. These are two questions, one with a US answer and one genuinely open | ✅ v1.0 |
| [Grounding](../concepts/grounding.md) | Anchoring model outputs to specific, verifiable sources, reducing hallucination by giving the model something real to reason from | ✅ v1.1 |
| [Knowledge Base](../concepts/knowledge-base.md) | The collection of documents an AI can look up when answering. The quality of the library determines the quality of the answers | ✅ v1.1 |
| [Memory (AI Systems)](../concepts/memory-ai-systems.md) | How an AI remembers, covering what it keeps in a conversation, what carries over to future sessions, and what it reuses as learned skill | ✅ v1.1 |
| [Domain](../concepts/domain.md) | The specific field the AI is working in. What counts as a "good" or "wrong" answer depends entirely on the domain | ✅ v1.0 |
| [Context Window](../concepts/context-window.md) | The maximum amount of text an AI model can consider at once, a hard limit on what it can reason about | ✅ v1.1 |
| [Context (AI Systems)](../concepts/context-ai-systems.md) | Everything the model receives before it answers. It is one bounded, undifferentiated stream, assembled fresh every time | ✅ v1.1 |
| [Knowledge Graphs](../concepts/knowledge-graphs.md) | Facts and their relationships stored as an explicit, inspectable network. It is the retrieval substrate you can audit, as opposed to one you can only measure | ✅ v1.0 |
| [Synthetic Data](../concepts/synthetic-data.md) | Data produced by a model rather than observed in the world. It is a genuine answer to scarcity, privacy and cost, and a genuine way to build a corpus that quietly stops describing reality | ✅ v1.0 |
| [Context Compaction](../concepts/context-compaction.md) | Shrinking a conversation so it keeps fitting, and the point at which what the system knows stops being something anyone chose | ✅ v1.2 |
| [Ontology](../concepts/ontology.md) | The agreed list of what kinds of things exist and how they may relate. It is a schema that quietly decides what a system can never record | ✅ v1.1 |
| [Data Labeling](../concepts/data-labeling.md) | The human work that produces every label a model learns from and every benchmark it is judged against. It is undervalued in exactly the systems that depend on it most | ✅ v1.0 |
| [Context Anxiety](../concepts/context-anxiety.md) | A model cutting corners because it believes its context is nearly full, degrading on its own estimate of the budget rather than on the actual limit | ✅ v1.0 |
| [Context Rot](../concepts/context-rot.md) | Reliability falling as the input gets longer. It is the failure the context window does not warn you about, because everything still fits | ✅ v1.2 |
| [Generated Variables](../concepts/generated-variables.md) | Model output used as data in a later analysis, where high accuracy is not enough because the errors are not noise and the second stage cannot see them | ✅ v1.1 |
| [Metadata](../concepts/metadata.md) | Data that describes other data, and which AI systems act on without checking, although it strips in transit, is often wrong at source, can stay unchanged while the data changes, and can be written by an attacker | ✅ v1.0 |
| [Training Data Attribution](../concepts/training-data-attribution.md) | Estimating which training examples shaped a model's answer. The result is a statistical estimate, not a receipt, which matters for any payment or copyright claim built on it | ✅ v1.0 |

### Human Oversight
*Human control that is designed in, never assumed*

| Concept | One-line essence | Status |
|---|---|---|
| [Human-in-the-Loop (HITL)](../concepts/human-in-the-loop.md) | A design pattern that keeps humans as decision authorities at critical points | ✅ v1.2 |
| [Human Responsibility in AI Use](../concepts/human-responsibility-in-ai-use.md) | The obligation to oversee AI decisions does not transfer to the system. It remains with the humans who deploy and use it | ✅ v1.1 |
| [Permission Model (AI)](../concepts/permission-model-ai.md) | What an AI may do on its own, what needs human approval, and what is always off-limits, enforced rather than requested | ✅ v1.3 |
| [Agency (AI Systems)](../concepts/agency-ai-systems.md) | How much a system may do without asking. It is granted by an organization, not possessed by the model | ✅ v1.1 |
| [Human–AI Collaboration Model](../concepts/human-ai-collaboration-model.md) | The explicit design of how people and AI systems divide work, hand over, and resolve disagreement, documented rather than assumed | ✅ v1.0 |
| [Automation Bias](../concepts/automation-bias.md) | People stop checking a system that is usually right, which is how a rare wrong answer becomes a bad decision | ✅ v1.0 |
| [RACI](../concepts/raci.md) | Who does the work, who answers for it, who is consulted, who is informed. The system can be Responsible, but only a person can be Accountable | ✅ v1.1 |
| [Scalable Oversight](../concepts/scalable-oversight.md) | Using AI to supervise AI because the work has outrun direct human review, and the unresolved question of who checks the checker | ✅ v1.1 |
| [Moral Crumple Zone](../concepts/moral-crumple-zone.md) | The human operator who absorbs blame when an automated system fails, protecting the system's integrity at the nearest person's expense, exactly as a car's crumple zone absorbs a crash | ✅ v1.0 |
| [Automated Decision-Making](../concepts/automated-decision-making.md) | When a decision about a person is made without a human in it. It is the one place law already grants an individual the right to object, and the threshold most systems are quietly designed to sit under | ✅ v1.0 |
| [Chain-of-Thought Monitorability](../concepts/chain-of-thought-monitorability.md) | How well a reader can spot a problem in an AI's behavior from its written reasoning. It is a useful safety check that can weaken as models change | ✅ v1.0 |
| [Agent Identity](../concepts/agent-identity.md) | How a system can tell which AI agent is acting, prove it, and trace whose authority the agent is using | ✅ v1.1 |
| [Trust Calibration](../concepts/trust-calibration.md) | Trusting an AI system as much as its real abilities deserve, for the task in front of you | ✅ v1.0 |

### Reliability & Quality
*Measuring and maintaining what AI systems actually do*

| Concept | One-line essence | Status |
|---|---|---|
| [Evaluation (AI Systems)](../concepts/evaluation.md) | The structured practice of measuring whether an AI system does what it is supposed to do, before deployment and continuously in production | ✅ v1.5 |
| [Failure Modes (AI Systems)](../concepts/failure-modes-ai-systems.md) | The specific ways an AI system can go wrong, each requiring a different detection-and-response control | ✅ v1.0 |
| [Red Teaming](../concepts/red-teaming.md) | Deliberately attacking your own AI system, probing for jailbreaks, data leaks, and harmful outputs before anyone else finds them | ✅ v1.2 |
| [Deception (AI Systems)](../concepts/deception-ai-systems.md) | Output that systematically induces false beliefs because something other than truth was being optimized for | ✅ v1.5 |
| [Concealing Uncertainty](../concepts/concealing-uncertainty.md) | A tentative answer presented as settled, with the caveats a calibrated response would surface trained away | ✅ v1.0 |
| [Synthetic Media (Deepfakes)](../concepts/synthetic-media-deepfakes.md) | Generation scales and verification does not, and the documented harm is fraud and intimate imagery, not mainly politics | ✅ v1.0 |
| [Reward Hacking (Specification Gaming)](../concepts/reward-hacking.md) | The system satisfies the metric and defeats the point, and more capable models do it more, not less | ✅ v1.1 |
| [Power Seeking](../concepts/power-seeking.md) | Capability is useful for almost any goal, so optimization drifts toward more access and more room to operate, with no motive required | ✅ v1.1 |
| [Alignment (AI Systems)](../concepts/alignment-ai-systems.md) | Making a system's behavior match what was actually intended, and the prior question of whose intentions those are | ✅ v1.2 |
| [Verification](../concepts/verification.md) | Checking this output against ground truth before trusting it, and the finding that people check least on the problems that most need it | ✅ v1.2 |
| [Model/Data Drift](../concepts/model-data-drift.md) | The quiet decay of a deployed system as the world moves away from its training data. Nothing breaks, and accuracy just slides | ✅ v1.1 |
| [Model Version & Update](../concepts/model-version-update.md) | The system you use today may not be the one you tested. Providers change models underneath you, and reliable behavior can shift without notice | ✅ v1.1 |
| [Data Leakage (Model Evaluation)](../concepts/data-leakage-model-evaluation.md) | When information from the test set reaches the model during training, so measured performance describes an exam the model had already seen. It is the most common cause of results that do not survive deployment | ✅ v1.1 |
| [LLM-as-Judge](../concepts/llm-as-judge.md) | Using one language model to grade another's output. It is the only way to evaluate at volume, with documented biases including a preference for its own writing | ✅ v1.5 |
| [Recursive Self-Improvement](../concepts/recursive-self-improvement.md) | A system improving its own ability to improve, so gains compound. It is a sixty-year-old argument whose premises are now partly testable and largely unmet | ✅ v1.4 |
| [AI Benchmarking](../concepts/ai-benchmarking.md) | Standardized tests that let models be compared on the same task. They are indispensable for comparison, and routinely read as evidence of general capability they were never built to support | ✅ v1.1 |
| [Catastrophic Forgetting](../concepts/catastrophic-forgetting.md) | Teaching a model something new can silently remove something it already knew, including behavior nobody re-tests | ✅ v1.1 |
| [Overfitting](../concepts/overfitting.md) | Learning the training set instead of the pattern, and the reason a model's reported score is not a promise about your data | ✅ v1.0 |
| [False Positives and False Negatives](../concepts/false-positives-and-false-negatives.md) | The two ways a system can be wrong, and the choice of which one to make more often is a policy decision that usually gets made by default | ✅ v1.0 |
| [Checkpointing](../concepts/checkpointing.md) | Saving state at known-good points so a long run can be resumed or undone, and the boundary where undo stops working, which is wherever the system already touched the world | ✅ v1.0 |
| [Inter-Rater Reliability](../concepts/inter-rater-reliability.md) | How much independent raters actually agree. It is the ceiling on what any evaluation built on their judgments can demonstrate, and almost never published beside the score it caps | ✅ v1.0 |
| [Overrefusal](../concepts/overrefusal.md) | A model refusing work that was perfectly safe. It is the failure safety measures cause rather than prevent, and the one almost nobody puts a number on | ✅ v1.1 |
| [Formal Verification](../concepts/formal-verification.md) | Proving a claim with software that checks every logical step. The result is as trustworthy as the statement that was proved and the checker that checked it | ✅ v1.1 |
| [Perplexity (LLMs)](../concepts/perplexity-llms.md) | How surprised a language model is by a text. It measures predictability, not truth or quality, and it sits behind some AI-text detectors and jailbreak filters | ✅ v1.0 |
| [Persona Drift](../concepts/persona-drift.md) | A model sliding away from its usual or assigned character during a conversation, so later replies no longer behave like early ones | ✅ v1.0 |

### Observability & Governance
*Making AI system behavior visible and accountable*

| Concept | One-line essence | Status |
|---|---|---|
| [Observability (AI Systems)](../concepts/observability.md) | The ability to understand what an AI system is doing, and reconstruct why, from the outside | ✅ v1.0 |
| [AI Governance](../concepts/ai-governance.md) | The frameworks, policies, and accountability structures that determine who decides how AI systems behave, and who is answerable when they don't | ✅ v1.2 |
| [Ownership (AI Systems)](../concepts/ownership-ai-systems.md) | Explicit assignment of accountability for an AI system's outputs, data, and governance, defining who is responsible, not just who built it | ✅ v1.0 |
| [Accountability (AI Systems)](../concepts/accountability-ai-systems.md) | The principle that someone can be held answerable for an AI system's behavior, and that answerable means explain, justify, and face consequences | ✅ v1.0 |
| [Audit Trail (AI)](../concepts/audit-trail-ai.md) | The structured record of what an AI system received, decided, and did, enabling accountability and governance review after the fact | ✅ v1.0 |
| [Compliance (AI Systems)](../concepts/compliance-ai-systems.md) | Meeting defined AI obligations, and being answerable for whether they were actually met, not just documented | ✅ v1.2 |
| [Data Minimization](../concepts/data-minimization.md) | Collecting and keeping only the data a system actually needs. Less data means less risk and lower cost | ✅ v1.0 |
| [Privacy (AI Systems)](../concepts/privacy-ai-systems.md) | The rights and obligations that govern how personal data is used in AI training and deployment, and the responsibility to uphold them | ✅ v1.0 |
| [Data Leakage (AI Systems)](../concepts/data-leakage-ai-systems.md) | When sensitive information from training data or context surfaces in model outputs, exposing what was never meant to be accessible | ✅ v1.1 |
| [AI Incident (Reporting)](../concepts/ai-incident-reporting.md) | A documented event where an AI system caused or nearly caused harm. There are now legal deadlines to report it, not just fix it quietly | ✅ v1.6 |
| [AI Management System (ISO 42001)](../concepts/ai-management-system-iso-42001.md) | The certifiable standard for governing AI across its lifecycle. It certifies the process, not the product | ✅ v1.0 |
| [Shadow AI](../concepts/shadow-ai.md) | Unsanctioned AI use, invisible to the processes meant to govern it, and usually a signal about the sanctioned option | ✅ v1.1 |
| [Model Card / System Card](../concepts/model-card-system-card.md) | The transparency artifact, a scoping document whose job is to say where *not* to use a model | ✅ v1.1 |
| [Open Source AI](../concepts/open-source-ai.md) | A model release granting the freedoms to use, study, modify and share it. The defined standard requires data information, code and parameters, so a weights-only release does not meet it, however often the label is applied | ✅ v1.0 |
| [Content Provenance & Watermarking (C2PA)](../concepts/content-provenance-watermarking.md) | Signed labels and invisible marks on generated content. A positive detection means something, and a negative one does not | ✅ v1.3 |
| [AI Disclosure (Attribution)](../concepts/ai-disclosure-attribution.md) | Saying AI was used. It is a human practice, distinct from machine marking, and only one of them satisfies the law | ✅ v1.3 |
| [Bluewashing](../concepts/bluewashing.md) | Responsible-AI claims with nothing behind them. The test is whether anything can constrain a decision | ✅ v1.0 |
| [Fundamental Rights Impact Assessment (FRIA)](../concepts/fundamental-rights-impact-assessment.md) | A deployer's pre-launch assessment of who is affected and what recourse they have. It binds far fewer organizations than commonly claimed | ✅ v1.1 |
| [Systemic Risk (AI)](../concepts/systemic-risk-ai.md) | A precise legal threshold for a few model providers, and an unregulated concentration risk carried by everyone else | ✅ v1.0 |
| [Frontier AI (Frontier Model)](../concepts/frontier-ai.md) | The leading edge, a category defined by capabilities being discovered after training, not by size | ✅ v1.1 |
| [Environmental Cost of AI](../concepts/environmental-cost-of-ai.md) | The energy, water and emissions behind model training and use. They are a rising reporting expectation that organizations cannot currently compute for themselves | ✅ v1.0 |
| [Anonymization and Pseudonymization](../concepts/anonymization-and-pseudonymization.md) | Two words used interchangeably that mean opposite things in law. One takes data out of scope, the other does not | ✅ v1.0 |
| [Privacy Attacks (AI Models)](../concepts/privacy-attacks-ai-models.md) | Querying a deployed model to get back what went into it, whether the training data, its members, or the model itself | ✅ v1.0 |
| [Dangerous Capability](../concepts/dangerous-capability.md) | What a model could do if someone tried to make it, measured separately from whether it would, because the two need different evidence and different controls | ✅ v1.1 |
| [Supply Chain Risk (AI)](../concepts/supply-chain-risk-ai.md) | Everything in your AI system that you did not build and cannot inspect, and the point at which the law stops treating you as a user and starts treating you as the maker | ✅ v1.1 |
| [Acceptable Use Policy](../concepts/acceptable-use-policy.md) | The rules about what a system may be used for. One set is written by you, and one is written by your provider and changes without asking you | ✅ v1.1 |
| [Algorithmic Impact Assessment](../concepts/algorithmic-impact-assessment.md) | A structured assessment of what a system could do to people, completed before deployment and, in the strongest implementations, published | ✅ v1.0 |
| [Conformity Assessment (AI Systems)](../concepts/conformity-assessment-ai.md) | How a high-risk AI system is certified before it goes on the EU market, and the fact that for most of them, the provider certifies itself | ✅ v1.2 |
| [Differential Privacy](../concepts/differential-privacy.md) | A mathematical guarantee that one person's presence in the data barely changes what comes out. It is a property of the computation, not a label on the dataset, and meaningless without its parameters | ✅ v1.0 |
| [Dual Use](../concepts/dual-use.md) | The same capability serving a legitimate and a harmful purpose, which means risk is not a property of the model, and no amount of inspecting it will settle the question | ✅ v1.0 |
| [Third-Party Audit](../concepts/third-party-audit.md) | Assurance by someone with no stake in the answer, whose value is set almost entirely by what access they were granted, not by their independence | ✅ v1.2 |
| [Whistleblowing](../concepts/whistleblowing.md) | Protected disclosure by an insider. It is the control that operates when every internal one has failed, and whose legal protection covers illegality rather than danger | ✅ v1.1 |
| [NIST AI Risk Management Framework (AI RMF)](../concepts/nist-ai-rmf.md) | A voluntary US framework for managing AI risk through four functions, Govern, Map, Measure and Manage. Laws now point to it by reference, and it is being rewritten | ✅ v1.0 |
| [Model Weight Security](../concepts/model-weight-security.md) | Keeping a trained model's weights from being stolen or copied. Whoever holds a full copy can run the model without the owner's safeguards, and the copy cannot be recalled | ✅ v1.0 |
| [Sovereign AI](../concepts/sovereign-ai.md) | Having control over the AI you depend on. The word covers national self-reliance, legal control of data, company control and a sales label, so ask which one is meant | ✅ v1.0 |
| [Machine Unlearning](../concepts/machine-unlearning.md) | Removing the influence of chosen training data from a model that has already been trained. On large language models, today's methods mostly hide the information, and it can often be brought back | ✅ v1.0 |
| [Loss of Control](../concepts/loss-of-control.md) | A situation where people can no longer reliably direct, change or stop an AI system. The severe form is hypothetical and experts disagree on how likely it is, while small failures to stop or limit agents are already measured | ✅ v1.0 |

### Organizational Readiness
*The human and organizational conditions for responsible AI adoption*

| Concept | One-line essence | Status |
|---|---|---|
| [AI Literacy](../concepts/ai-literacy.md) | The competencies required to engage with, use, and govern AI systems responsibly, at an individual, team, and organizational level | ✅ v1.2 |
| [AI Use Case](../concepts/ai-use-case.md) | A defined, bounded application of AI to a specific problem, the unit of design, risk assessment, and governance accountability | ✅ v1.0 |
| [Operational Readiness (AI)](../concepts/operational-readiness-ai.md) | Whether the organization can actually run an AI system (data, infrastructure, skills, process, governance), not whether the model works | ✅ v1.0 |
| [Scalability (AI Systems)](../concepts/scalability-ai-systems.md) | Volume scales, review capacity does not, and nothing alarms when a governed tool becomes an unreviewed pipeline | ✅ v1.0 |
| [Value Realization (AI)](../concepts/value-realization-ai.md) | The gap between what AI can do and what an organization gets from it, closed by complementary investment, not by better models | ✅ v1.3 |
| [Continuous Feedback & Improvement](../concepts/continuous-feedback-improvement.md) | Treating an AI system as something that must be watched and corrected for as long as it runs, as a standing capability with an owner, not a post-launch intention | ✅ v1.1 |
| [Tacit Knowledge](../concepts/tacit-knowledge.md) | The expertise people have but cannot fully put into words. It is the hardest thing to give an AI system as context, and the first thing lost when people stop practicing | ✅ v1.1 |
| [Service Level Objective](../concepts/service-level-objective.md) | The number you commit to before anyone is angry, and the question of what it can even mean when the output is probabilistic rather than up-or-down | ✅ v1.0 |
