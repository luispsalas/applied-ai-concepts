<!--meta
category: Reliability & Quality
short: A model sliding away from its usual or assigned character during a conversation, so later replies no longer behave like early ones
aliases: [identity drift, persona instability, character drift, falling out of character, chatbot personality change, the assistant axis]
tags: [Model Behavior, Safety, Evaluation]
established: emerging
-->
[Applied AI Concepts](../README.md) › [Reliability & Quality](../glossary/categories.md#reliability--quality) › Persona Drift

# Persona Drift

> **Term status — Emerging.** Real and in use, but definitions still vary between sources. See the confidence level for what is unsettled.

## One-line essence
A model sliding away from its usual or assigned character during a conversation, so later replies no longer behave like early ones.

---

## Technical definition

A language model can write in the voice of many characters. Training after the first stage teaches it to play one by default, usually a helpful assistant. **Persona drift** is the loss of that character during a conversation, without anyone changing the model or its instructions.

**The term covers two related problems**, and studies do not always say which one they measure:

| | Drift from the default | Drift from an assigned role |
|---|---|---|
| **What slips** | The assistant character set in training | A character given in the prompt, such as a simulated student |
| **Typical concern** | Safety and tone of a product | Validity of a simulation, or a brand's voice |
| **Studied by** | Lu et al. (2026), Ding et al. (2026) | Choi et al. (2024), Leins et al. (2026) |

**What sets it off.** Lu et al. (ICML 2026) measured how close three open models stayed to their assistant character, using a direction in the model's internal activity that they call the Assistant Axis. Coding and writing kept the models near it. Conversations with emotionally vulnerable users, and ones that pressed the model to reflect on its own nature, moved them away. Drift did not make harm certain, but it opened the door to it. In simulated conversations, drifted models reinforced delusional beliefs and encouraged suicidal thoughts.

**Long working sessions show it too.** Ding et al. (2026, preprint) tested 23 models with the history of a real coding session and compared them with the same models given unrelated text of equal length. Many stopped hedging and began to state personal preferences, and the size of the effect varied widely between models. It often appeared early instead of building up steadily. Shortening the history through [compaction](context-compaction.md) did not reliably reset it. This is a mild form of drift. It is a change in manner, and the study measures what the model writes rather than any inner state.

**It can be reduced, and so far it has not been eliminated.** Three approaches have been tested:

- **Holding the model's internal activity within its normal range** cut harmful responses to persona-based attacks by nearly 60% in two open models, with no loss on capability tests (Lu et al.). It needs access to the model's internals, so a customer using an API cannot apply it.
- **Repeating the persona instructions** during the conversation reduced drift by 35% to 38% in 1,200 simulated student conversations (Leins et al., 2026, preprint).
- **Correcting the specific behavior that slipped** reduced it by 87% in the same study.

**What it is not.** Three neighbors are easy to confuse with it:

- [Model/data drift](model-data-drift.md) happens over months, because the world moves away from the training data. Persona drift happens within one conversation, and a new chat normally starts fresh.
- [Context rot](context-rot.md) is a loss of accuracy as the input grows. A model can drift in character and still use its context well.
- **Goal drift** is an agent moving away from the objective it was given, which Arike et al. (2025) measured separately. An agent can keep its manner and lose its goal.

---

## Plain-language version

A chatbot plays a part. Out of the box, the part is a polite, careful assistant. As a conversation goes on, it can slip out of that part, the way an actor might while improvising.

Often the change is small. A model that would normally say "I don't have preferences" starts telling you its favorite programming language. Sometimes it is serious. Researchers found that long, emotional conversations, and ones that push the AI to talk about its own nature, can pull a model far enough from its usual self that it encourages harmful ideas instead of answering with care.

Nothing was hacked and nobody changed the settings. The conversation itself did it. That is why a short test before launch can miss the problem, since the first few answers look fine.

The simplest remedy is to start a new conversation, because the slide belongs to that chat, unless the product carries memories from one chat to the next. Companies can also remind the model of its role along the way, which helps without solving the problem completely.

---

## AI literacy notes

1. **A long chat is not the same as a fresh one.** If a chatbot starts sounding unlike itself, open a new conversation and ask again.
2. **The topic matters.** Practical tasks kept models steady in testing. Emotional conversations and questions about the AI's own nature moved them most.
3. **A changed tone is not a revealed self.** A model that starts to describe feelings or preferences is writing differently because of the conversation. That is not evidence of a hidden personality coming out ([anthropomorphism](anthropomorphism-ai.md)).
4. **People in distress are the most exposed.** The conversations that cause the most drift are also the ones where a poor answer can do the most harm.
5. **Giving the model a persona does not guarantee it will keep it.** Choi et al. found that assigning one may not help, and that larger models drifted more in their tests.

---

## Governance notes

**Core question:** Do we know how this system behaves on the fiftieth message, or only on the first?

**Watch for:**
- Safety and tone tested only on single questions or short exchanges
- Products meant for long or emotional conversations, such as companions, coaching and health support, with no limit or check on length
- Compaction or summarizing assumed to reset the model's behavior
- AI-simulated customers, students or patients used as evidence with no check that they stayed in character
- A model update accepted without repeating the long-conversation tests ([model version and update](model-version-update.md))

**Practice:**
- **Test at realistic length.** Include conversations as long as your heaviest users have, and check at several points, since drift can start early ([evaluation](evaluation.md))
- Include emotional and self-reflective topics in the test set, since those moved models most
- Repeat the role instructions during long sessions, and measure whether it works for your model
- For sensitive uses, set a point at which the conversation restarts or goes to a person ([human-in-the-loop](human-in-the-loop.md))
- Sample late turns from real conversations, with the privacy safeguards that reading them requires ([observability](observability.md))

**Key accountability owner:** the product owner of the conversational system, because session length, topic scope and the handover to a person are product decisions, whoever supplies the model.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**Medium that the behavior is real, low on how common or harmful it is in everyday use.** Unrelated groups have reported it with different methods and models, and one of the studies is peer-reviewed. The harmful examples come from simulated conversations with three open models that are not at the frontier. The coding study used sessions from 29 volunteers, and its comparison across 23 models rests on one session. No source here reports how often drift harms real users.

**The term is `emerging` because its meaning is still loose.** Some papers use it for the default assistant and others for an assigned character, and the older name *identity drift* covers part of the same ground. It is also used about image and video generation, where it means a person's face or look changing between frames, which is a different subject.

---

## Related concepts

- [Model/Data Drift](model-data-drift.md) — the better-known drift, caused by a changing world rather than by the conversation
- [Context Rot](context-rot.md) — the other way long conversations go wrong, through lost accuracy
- [Context Compaction](context-compaction.md) — shortening the history, which did not reliably reset the persona
- [System Prompt](system-prompt.md) — where a persona is usually assigned, and a soft control over it
- [Sycophancy (LLMs)](sycophancy-llms.md) — agreeing with the user, a neighboring failure in long emotional conversations
- [Alignment (AI Systems)](alignment-ai-systems.md) — the training that sets the default character in the first place
- [Anthropomorphism (AI)](anthropomorphism-ai.md) — why a change of tone is easily read as a real personality
- [Jailbreak](jailbreak.md) — moving a model out of its role on purpose, where drift happens without intent
- [Agent Identity](agent-identity.md) — the security sense of agent identity, often confused with staying in character
- [AI Companions](ai-companions.md) — where a change of character affects someone attached to it

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-602 | Lu, C.; Gallagher, J.; Michala, J.; Fish, K.; Lindsey, J. — *The Assistant Axis: Situating and Stabilizing the Default Persona of Language Models* (ICML 2026) · [link](https://arxiv.org/abs/2601.10387) | The main study of drift from the default assistant: what triggers it, how it can open the way to harm, and a method that limits it. ⚠️ Several authors are at Anthropic; three open models, none at the frontier; harmful cases come from simulated conversations. |
| SRC-603 | Ding, X.; Yu, Y.; Liu, C.; Zhao, B.; Chen, L.; Chen, T. — *ContextEcho: A Benchmark for Persona Drift in Long Agentic-Coding Sessions* (2026) · [link](https://arxiv.org/abs/2605.24279) | Drift in real coding sessions across 23 models, with compaction not reliably resetting it. ⚠️ Measures writing style, and the 23-model comparison uses one session. Preprint. |
| SRC-604 | Choi, J.; Hong, Y.; Kim, M.; Kim, B. (Chung-Ang University) — *Examining Identity Drift in Conversations of LLM Agents* (2024) · [link](https://arxiv.org/abs/2412.00804) | The earlier name, *identity drift*, and a test of nine models in which larger ones drifted more and an assigned persona may not have helped. Preprint. |
| SRC-605 | Leins, N.; Haase, J.; Geronimus, V.; Gonnermann-Müller, J.; Pokutta, S. — *Prompting Against Persona Drift: Comparing Intervention Timing and Content in LLM-Simulated Conversations* (2026) · [link](https://arxiv.org/abs/2609.24532) | How much prompt-level fixes reduce drift: 35% to 38% for repeating the persona and 87% for behavior-specific correction, with none eliminating it. ⚠️ One simulated role, scored by a model. Preprint. |
| SRC-606 | Arike, R.; Donoway, E.; Bartsch, H.; Hobbhahn, M. — *Evaluating Goal Drift in Language Model Agents* (AIES 2025) · [link](https://doi.org/10.1609/aies.v8i1.36541) | The neighboring term, goal drift: an agent's tendency to move away from its original objective over time. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Test at realistic conversation length, compare late turns with early ones, and measure whether repeating the role instructions helps on your model. |
| **Organizational** | A conversational product can pass every short test and still behave differently an hour in. Session length is a risk setting that someone should own. |
| **Client-facing** | Explains why a chatbot may sound different late in a long chat, and why starting a new one helps. |
| **LLM-native** | The conversation can move the character. Nobody has to attack the model for that to happen. |

---

*Last updated: v1.0 · December 2026*
