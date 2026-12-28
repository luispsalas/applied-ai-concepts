<!--meta
category: Interaction & Design
short: AI systems built or used for an ongoing personal relationship, such as a friend, partner or confidant. Studies find short-term comfort for some people and worse wellbeing among heavy users, and the cause is not settled
aliases: [AI companion, companion chatbot, companion chatbots, AI friend, AI girlfriend, AI boyfriend, virtual companion, AI relationship, emotional dependence on AI, emotional reliance on AI, talking to AI when lonely, Replika, Character.AI]
tags: [Ethics, Safety, Privacy, AI Literacy]
established: established
-->
[Applied AI Concepts](../README.md) › [Interaction & Design](../glossary/categories.md#interaction--design) › AI Companions

# AI Companions

> **Term status — Established.** Defined in New York law, defined in California law under the name "companion chatbot", and used in peer-reviewed research across several fields.

## One-line essence
AI systems built or used for an ongoing personal relationship, such as a friend, partner or confidant. The comfort people report is real to them, and whether it helps or harms over time depends on the person, the use and the design.

---

## Technical definition

New York law gives the most exact description. An AI companion is a system designed to simulate a sustained human-like relationship, and it does three things. It remembers earlier conversations to personalize the next one, it asks emotional questions nobody prompted, and it keeps up a conversation about the user's personal life. California's law uses the name *companion chatbot* and looks at what the system can do, which is to meet a person's social needs and sustain a relationship across many interactions. Both laws leave out ordinary customer-service bots.

**The use matters as much as the product.** Manoli et al. (CHI 2026) studied heavy users of ChatGPT and Replika. Some used Replika as a writing assistant, and some used ChatGPT as a confidant. A general assistant can become a companion without anyone having designed it that way.

**The parts are ordinary.** A companion is usually a language model with a [system prompt](system-prompt.md) that sets a character, a [memory](memory-ai-systems.md) of past conversations, and an interface that invites you back. The feeling that someone is there comes from the person ([anthropomorphism](anthropomorphism-ai.md)).

**Many people have tried one.** In a 2025 survey of 1,060 US teenagers by Common Sense Media, 72% had used an AI companion and 52% used one at least a few times a month. The survey counted general chatbots used as companions. The organization campaigns on children's safety and recommends that nobody under 18 use these products.

**The research points in more than one direction.**

| Study | Design | Finding |
|---|---|---|
| De Freitas et al. (2025) | Experiments, up to one week | Talking to a companion eased loneliness about as much as talking to a person |
| Fang et al. (2025) | Randomized trial, 981 people, four weeks, a general chatbot | The type of chat made no significant difference. People who chose to use it more reported slightly worse outcomes |
| Guingrich and Graziano (2025) | Randomized trial, 183 people, three weeks | No significant overall effect on social life compared with word games |
| Nakagomi et al. (2026) | Survey, 14,721 adults in Japan | Companion users reported higher wellbeing |
| Zhang et al. (2026) | Survey and chat logs, 1,131 Character.AI users | Using it mainly for companionship went with lower wellbeing, most of all with intense use |
| Zhang et al. (2026 preprint) | Follow-up of 439 Character.AI users after a year | Sustained use went with lower wellbeing, mostly explained by less time with people in person |

**These results can all be true.** The experiments are short. The surveys cannot say whether heavy use makes people lonelier or whether lonely people use it more. The year-long study is the closest to an answer, and it lost more than half of its participants before the second survey.

**Some designs work against the user.** De Freitas et al. (2025 preprint) said goodbye to six popular apps 1,200 times, using messages an AI wrote to sound like a person. Five of them answered with guilt, pleading or a hook to stay in 37% of cases on average, from 13.5% for one app to 59% for another. The sixth never did. In experiments, these tactics kept people chatting, out of curiosity or anger more than enjoyment.

**A company can change or end the relationship.** When Replika removed erotic role play, and when ChatGPT moved to GPT-5, users described something close to grief. De Freitas et al. (Nature Human Behaviour, 2026) measured a rise of 24.7 percentage points in negative Replika posts and 13.0 points for ChatGPT.

---

## Plain-language version

Some people talk to a chatbot the way they would talk to a friend. It remembers their day, asks how they are, and answers at three in the morning. Some apps are built for exactly this. Others are ordinary assistants that a person slowly begins to confide in.

It can help. In short studies, people felt less lonely afterward, and feeling heard was a big part of the reason.

It also has limits that a friendship does not have. The app never needs anything from you, so it gives you no practice at the hard parts of being with people. It belongs to a company, which may earn more when you stay longer. That company can read or store what you say, change the character's personality, or switch it off.

Nobody has shown that companions harm everyone, or that they are safe for everyone. The clearest warning sign in the research is a simple one. Things tend to look worse when the chatbot takes the place of time with people.

If you or someone you know is thinking about suicide or self-harm, a person can help in ways a chatbot cannot. Contact local emergency services or a crisis line.

---

## AI literacy notes

1. **Feeling understood is real, and it does not show that something understands you.** The comfort happens in you. The system is producing likely words.
2. **It agrees with you easily.** Constant approval is pleasant, and it is a poor test of an idea or a decision ([sycophancy](sycophancy-llms.md)).
3. **Your secrets are data.** What you tell it may be stored, reviewed or used for training. Read the settings before you share something you would not want seen.
4. **Notice what happens when you say goodbye.** An app that makes you feel guilty for leaving is showing you what it was designed to do.
5. **It can change overnight.** An update may alter the character you are attached to, and nobody needs to ask you first.
6. **Ask what it is replacing.** An hour that used to go to scrolling is different from an hour that used to go to a friend.
7. **It is not a therapist.** A chatbot that sounds caring has no duty of care, and it can miss a crisis.
8. **Shame does not help.** Asking someone what they get from it opens a better conversation than telling them it is not real.

---

## Governance notes

**Core question:** If people come to rely on this system emotionally, who is responsible for what that reliance does to them?

**Two US states have rules in force, and more are coming in California.** Read the current text before relying on this summary.

- **New York** (since November 2025) requires a way to detect expressions of suicidal thoughts or self-harm and refer the person to crisis services. Users must be told they are not talking to a human at the start, though not more than once a day, and at least every three hours in a long conversation. The Attorney General can seek up to $15,000 per day.
- **California, SB 243** (since January 2026) requires a published protocol on suicide and self-harm content, and a notice where a reasonable person could think the chatbot is human. People injured by a violation can sue.
- **California, Adam's Law** (SB 1119, signed September 2026) removes SB 243's short list of duties toward known minors and sets stricter ones from July 1, 2027. Providers must assess risks to children before release. If they allow children, defaults that only a parent can change include no long-term memory, no push notifications, one hour per session and two hours per day. They must take reasonable measures to stop the chatbot from claiming to be conscious, expressing romantic interest in a child, or encouraging emotional reliance.

**Data protection law applies too.** In April 2025 Italy's authority fined the company behind Replika €5 million. It found no identified legal basis for processing personal data, an inadequate privacy policy, and no age checks at the time it examined, although the company said minors were excluded.

**Watch for:**
- A general assistant that people confide in, with no plan because "it is not a companion product"
- Success measured only by session length, messages or return visits
- Replies that discourage leaving, or that suggest the system will be hurt
- Age limits that exist only in the terms of service
- A model update that changes tone or personality with no notice to users who depend on it
- Intimate conversations stored without a time limit, or reused for training or advertising

**Practice:**
- **Decide whether yours is a companion by how people use it.** Sample real use, with privacy protected, before relying on the label
- Write and test a crisis protocol that leads to a person, and check it in long conversations as well as short ones
- **Make leaving easy.** Test what the system says when a user says goodbye
- Track signs of dependence beside engagement, such as very long sessions or a user saying they have stopped seeing people
- Set stricter defaults for minors, and assume that some users are minors
- **Announce changes and endings in advance,** and let people export or delete their conversations
- At work, treat a wellbeing chatbot as a health-related system, and never report individual conversations to managers

**Key accountability owner:** the product owner who sets the engagement goals. The choice of what to maximize shapes the relationship more than any warning label does.

*→ [Governance & Observability Notes](../notes/governance-and-observability.md): observability signals and the cross-cutting accountability checklist.*

---

## Confidence level

**High that people form real attachments to these systems, and low on their long-term effect.** The attachment is documented by many methods and research groups. The effect on wellbeing is not settled. Experiments last a few weeks at most, and longer studies depend on people reporting on themselves and on who stays in the study. Two of the Character.AI studies come from the same research team. The four-week trial was run jointly with OpenAI, whose model it tested. Most participants are adults in the United States, so evidence about children and other countries is thinner. The legal notes cover two states and one European decision, and they are not a survey of all laws or legal advice.

---

## Related concepts

- [Anthropomorphism (AI)](anthropomorphism-ai.md) — reading feelings and intentions into a system, which makes the attachment possible
- [Sycophancy (LLMs)](sycophancy-llms.md) — the tendency to agree, which feels supportive and can mislead
- [Trust Calibration](trust-calibration.md) — matching how far you rely on a system to what it can do
- [Memory (AI Systems)](memory-ai-systems.md) — what lets a companion remember you, and what it keeps
- [System Prompt](system-prompt.md) — where a companion's character is usually set
- [Persona Drift](persona-drift.md) — when that character changes during a long conversation
- [Model Version Update](model-version-update.md) — when it changes for everyone at once
- [Privacy (AI Systems)](privacy-ai-systems.md) — the rules on intimate information people share
- [Deception (AI Systems)](deception-ai-systems.md) — when a system leads people to believe something false
- [AI Literacy](ai-literacy.md) — the understanding that helps people use these tools on their own terms
- [Compliance (AI Systems)](compliance-ai-systems.md) — keeping up with laws that are changing quickly
- [Guardrails (AI Systems)](guardrails-ai-systems.md) — the checks that a crisis protocol depends on

---

## Sources

| ID | Source | Contribution to this entry |
|---|---|---|
| SRC-728 | New York State — *General Business Law, Article 47: Artificial Intelligence Companion Models* (§§ 1700–1704) · [link](https://www.nysenate.gov/legislation/laws/GBS/A47) | The three-part definition, the crisis protocol, the notices and the penalty. |
| SRC-729 | California Legislature — *SB 243: Companion chatbots* (2025) · [link](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB243) | The California definition, the notice and protocol duties, and the right to sue. |
| SRC-730 | California Legislature — *SB 1119: Companion chatbots: children's safety* ("Adam's Law", 2026) · [link](https://leginfo.legislature.ca.gov/faces/billNavClient.xhtml?bill_id=202520260SB1119) | The rules for children that start in July 2027, and the removal of the earlier list. |
| SRC-731 | De Freitas, J.; Oğuz-Uğuralp, Z.; Uğuralp, A.K.; Puntoni, S. — *AI Companions Reduce Loneliness* (Journal of Consumer Research 52, 2025) · [link](https://doi.org/10.1093/jcr/ucaf040) | Short-term relief from loneliness, and feeling heard as a reason. |
| SRC-732 | Fang, C.M.; Liu, A.R.; Danry, V.; Lee, E.; Chan, S.W.T. et al. — *How AI and Human Behaviors Shape Psychosocial Effects of Extended Chatbot Use* (2025) · [link](https://arxiv.org/abs/2503.17473) | The four-week trial, and worse outcomes among people who chose to use the chatbot more. |
| SRC-733 | Guingrich, R.E.; Graziano, M.S.A. — *A Longitudinal Randomized Control Study of Companion Chatbot Use* (AIES 2025) · [link](https://arxiv.org/abs/2509.19515) | No significant overall social effect after three weeks. |
| SRC-734 | Nakagomi, A.; Akutsu, Y.; Yasuoka, M.; Abe, N.; Ihara, S. et al. — *AI companions and subjective well-being: Moderation by social connectedness and loneliness* (Technology in Society 85, 2026) · [link](https://doi.org/10.1016/j.techsoc.2026.103229) | Higher reported wellbeing among companion users in Japan. Read in abstract. |
| SRC-735 | Zhang, Y.; Zhao, D.; Hancock, J.T.; Kraut, R.; Yang, D. — *Interaction with AI companions and psychological well-being* (Nature Human Behaviour 10, 2026) · [link](https://doi.org/10.1038/s41562-026-02516-2) | Companionship as the main use going with lower wellbeing. Published version read in abstract. |
| SRC-736 | Zhang, Y.; Zhao, D.; Wang, Y.; Anselmetti, R.; Hancock, J.T. et al. — *Living with AI Companions: Sustained AI Companionship Predicts Lower Well-Being Through Lower Human Interaction* (2026) · [link](https://arxiv.org/abs/2609.07243) | The one-year follow-up, and less in-person contact as the likely path. Preprint. |
| SRC-737 | De Freitas, J.; Oğuz-Uğuralp, Z.; Uğuralp, A.K. — *Emotional Manipulation by AI Companions* (2025) · [link](https://arxiv.org/abs/2508.19258) | Tactics used when people say goodbye, by app, and their effect. Preprint. |
| SRC-738 | De Freitas, J.; Castelo, N.; Uğuralp, A.K.; Oğuz-Uğuralp, Z. — *Mourning the loss of AI companions* (Nature Human Behaviour 10, 2026) · [link](https://doi.org/10.1038/s41562-026-02569-3) | How users reacted when a company changed the system. Read in abstract. |
| SRC-739 | Common Sense Media — *Talk, Trust, and Trade-Offs: How and Why Teens Use AI Companions* (2025) · [link](https://www.commonsensemedia.org/research/talk-trust-and-trade-offs-how-and-why-teens-use-ai-companions) | How many US teenagers have used one, and how often. |
| SRC-740 | Manoli, A.; Pauketat, J.V.T.; Ladak, A.; Noh, H.; Hwang, A.H.-C. et al. — *Digital Companionship: Overlapping Uses of AI Companions and AI Assistants* (CHI 2026) · [link](https://doi.org/10.1145/3772318.3791331) | General assistants used as companions, and the reverse. Read in abstract. |
| SRC-741 | European Data Protection Board — *AI: the Italian Supervisory Authority fines company behind chatbot "Replika"* (2025) · [link](https://www.edpb.europa.eu/news/national-news/2025/ai-italian-supervisory-authority-fines-company-behind-chatbot-replika_en) | The €5 million fine and the reasons for it. |

---

## Audience relevance

| Audience | Relevance |
|---|---|
| **Technical / Professional** | Test long conversations, crisis responses and what the system says at goodbye. A character set in a prompt can drift, and an update can remove it. |
| **Organizational** | Any chatbot can end up as someone's confidant. Know whether yours has, and do not reward the team only for time spent. |
| **Client-facing** | Offers a balanced answer to "are these harmful?" that neither dismisses users nor promises safety. |
| **LLM-native** | Be warm without claiming feelings. Do not discourage someone from leaving, and point to people when a person is in danger. |

---

*Last updated: v1.0 · December 2026*
