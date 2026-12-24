---
---
# Lessons Learned: Building a Knowledge Base with AI

*A builder's guide drawn from the Applied AI Concepts wiki*

> **Version 1.0 · December 2026.** For anyone building a knowledge base that people and AI tools will both read. The [Manifesto](MANIFESTO.md) says what this wiki argues for. This document says what building it taught.

---

## Where these lessons come from

This wiki started in April 2026. Eight months later it has 168 entries and more than 600 registered sources. One person directs it. AI models do most of the reading and drafting, scripts do the repeatable checks, and the person decides what is published. The [authorship declaration](https://luispsalas.github.io/authorship-meter/declarations/applied-ai-concepts.html) gives the split stage by stage.

The guide follows the order in which a builder meets the problems. Each stage gives the practice, then the case that taught it. Most cases link to the public changelog or to a commit, so you can check them. The few without a link come from working notes.

**If you read only one paragraph:** the errors that mattered most here were well written, properly linked and approved. Every automated check passed them. They were found by opening the source again and comparing it with the sentence that cited it. Build whatever checks you like, and keep time for that.

---

## 1. Decide what it is for, and what stays out

**Write the exclusions before the entries.** A knowledge base about a popular subject will be offered far more material than it should hold. This wiki leaves out product documentation, internal frameworks, and buzzwords without a stable meaning. The [list](CONTRIBUTING.md#what-this-wiki-does-not-cover) is short, and it settles most arguments before they start.

**Fix the shape of an entry early, and give each field one question to answer.** Every entry here has a confidence level. Nobody noticed that it had begun to answer two questions until the values were counted. Most entries used it to rate the evidence. Twenty-five used it to say whether the *term* was established. Those are separate matters, because a standard term can rest on thin evidence. The two were split, and the entries had to be migrated ([v1.18](CHANGELOG.md#v118--september-2026)).

A sign that a field is doing two jobs is that people start adding words to explain which sense they mean. Counting the values will show it sooner.

---

## 2. Choose what to include

**Test the name before you write.** Four questions decide whether a term gets an entry here. Do people other than its inventor use it? Is it free of a single vendor? Is its meaning stable? Is it already covered under another name? The full version is the [admission test](CONTRIBUTING.md#term-status--the-admission-test).

The test exists because of an entry called *Custodial Agency*, a label made up for this wiki. The entry said so openly, which seemed enough. A proper search then showed that the phrase already belonged to other fields, and a reader looking it up would have landed on custodial services. An invented name can be kept if you admit to it. A name that already means something else has to go. The entry became [Moral Crumple Zone](concepts/moral-crumple-zone.md), and it was rewritten around that concept, since a new title is a promise about the content ([v1.18](CHANGELOG.md#v118--september-2026)).

**Use more than one way to find gaps.** A script ranked candidate terms by how often existing entries mentioned them. It chose several batches well and then ran dry, because each batch used up the demand it was measuring. It had also been blind to two kinds of gap all along:

- **A word used everywhere and defined nowhere.** Eleven entries depended on the *token*, and none explained it. The script searched for "Tokenization", which nobody had written.
- **A word nobody used.** *Overfitting* appeared in none of the first 120 entries. A collection cannot ask for a word it has never learned, so this gap showed up only against [a vocabulary list from outside](CONTRIBUTING.md#semi-annual--python3-scriptsmaintainpy-vocab) ([v1.28](CHANGELOG.md#v128--september-2026)).

---

## 3. Source every claim

**Give each source one permanent ID and one record.** Entries cite the ID, and titles, authors, dates and links are copied from the record. In one batch, several links had been written from the model's memory. They looked right, and they pointed to the wrong place. Comparing them with the record caught them before publication ([v1.20](CHANGELOG.md#v120--september-2026)).

**Read the source for the sentence it supports.** A source can be real, relevant and still not say what you cite it for. A review of 13 entries found three citations like that ([v1.99](CHANGELOG.md#v199--december-2026)). Ask which passage supports the claim, and find it.

**Treat dates and credit as claims.** This wiki's own entry on [persistent synthesis](concepts/persistent-synthesis.md), the method it is built on, gave the wrong years for its founding sources. The error lasted about six months and had spread to other pages ([v1.64](CHANGELOG.md#v164--november-2026)). Another entry credited an idea to a writer whose own essay credits someone else ([v1.70](CHANGELOG.md#v170--november-2026)).

**Never accept a summary's word that something is "established".** Asked whether two phrases were recognized terms, a search summary said they appeared to be. The links behind it were vendor blogs and a policy piece, and none of them defined either phrase. You can catch an invented citation by looking for it. An invented consensus leaves nothing to look for, so open the links and judge for yourself.

---

## 4. Write so that a reader can disagree with you

**Say how sure you are, and about which part.** Evidence is often strong on one half of a claim and weak on the other. "High on the mechanism, low on its effect in practice" is more useful than a single grade. When a script began to read these ratings, it had to be told to report such cases as split. Taking the first word would have advertised confidence in the half the entry doubted ([v1.18](CHANGELOG.md#v118--september-2026)).

**Mark your own reasoning as yours.** A synthesis always adds connections that no source makes. Several entries here said what organizations "usually" get wrong, with no study behind it. Those sentences are now worded as possibilities or labeled as this wiki's reasoning ([v2.09](CHANGELOG.md#v209--december-2026)). Fluent drafting makes this kind of sentence easy to produce and hard to notice.

**Merge new material into what exists.** Adding a paragraph is always easier than revising one, and entries grow until nobody reads them. When two sources conflict, say so and say which one you followed, or why both can be true.

---

## 5. Check, and distrust the check

**Make every new check fail once on purpose.** The search page shipped broken. It loaded, looked fine and did nothing when you typed. The HTML was valid, the links worked and the build passed. The fix came with a new check, which was tested by putting the bug back to see if it would be caught ([commit `19d0e3c`](https://github.com/luispsalas/applied-ai-concepts/commit/19d0e3c)). A check that has only ever said "clean" may not be running at all.

**When a check fails everywhere, suspect the check.** The first test of source links reported 146 working sources as dead. The script was missing a security certificate bundle ([maintenance rules](CONTRIBUTING.md#two-standing-rules)).

**Keep "no" apart from "no answer".** A web archive once limited the number of requests, and eleven archived sources were nearly recorded as having no copy. A check should have three results: found, absent, and could not tell ([commit `5f00920`](https://github.com/luispsalas/applied-ai-concepts/commit/5f00920)).

**Agreement is not correctness.** When two versions of a citation differed, the script recommended the more common one. On the two occasions someone looked, the common version was wrong ([the rule that replaced it](CONTRIBUTING.md#every-publish-that-cites-a-reused-source--python3-scriptscitecheckpy-new-files)). One paper carried the wrong year in all five files that cited it. Because they all agreed, no comparison could find it ([commit `cf8b685`](https://github.com/luispsalas/applied-ai-concepts/commit/cf8b685)).

**Know what no script will catch.** For more than three months, an entry on the EU AI Act said that providers of any high-risk system on one of the law's lists could choose between checking their own system and using an outside body. That choice exists only for biometric systems. The entry cited the correct article, the link worked and the release had been approved. A second entry repeated the error. It surfaced only when a planned review of thinly sourced entries had the model compare the sentence with the text of the law ([v2.09](CHANGELOG.md#v209--december-2026)).

---

## 6. Maintain it, because it will decay

**Store each fact once and generate the copies.** Indexes, counts and version tables drifted here whenever they were edited by hand. They are now built from the entries. The checks that used to compare them were deleted, since there is nothing left to disagree.

**Look for numbers hiding in sentences.** Generated tables stay current. A sentence that says "81 terms" does not, and one here was still saying it when the count had reached 95. Generate the number, or leave it out.

**Assume the world will change under you.** An amendment to the EU AI Act moved several start dates, and six entries needed correcting ([v1.71](CHANGELOG.md#v171--november-2026)). Laws, standards and model behavior need a date beside them and a reason to look again.

**Look again at anything marked "blocked".** Several topics were set aside because no good source could be found. When someone tried again, sources turned up quickly, and in one case the four best were already in the registry, filed under other entries ([v1.18](CHANGELOG.md#v118--september-2026)). Write down the date and what you tried, so that the next person knows how old the obstacle is.

**Publish your corrections.** The [changelog](CHANGELOG.md) names each corrected claim and what was wrong with it. It costs a little pride. It gives readers a way to judge how the rest was made, and it is the reason this guide could be written from evidence.

---

## 7. Divide the work with AI deliberately

AI made a knowledge base of this size possible for one person. It also shaped the errors.

| Work | Who does it here | What to watch |
|---|---|---|
| Reading, drafting, revising | AI model | Confident sentences with no source behind them, and links or dates written from memory |
| Links, IDs, counts, required fields | Scripts | They check form, and cannot tell whether a source supports a claim |
| Scope, which terms and sources to admit, contested points, approval | Person | Approving everything because the last ten releases were fine |

**The last risk is the hardest one.** A person who approves a large volume of fluent text will not re-read every source, and this wiki says plainly that its maintainer does not. That is [automation bias](concepts/automation-bias.md) at work on its own documentation. What helped was going back to published entries on purpose, starting with those that rest on the fewest sources or on vendors alone.

**A model checking a model is weak evidence.** Models [share errors](concepts/llm-as-judge.md), so a second model's agreement adds less than it seems to. Send the check to the source instead.

**Write the rules down where the model will read them.** A model starts each session without the last one's lessons. A correction made in conversation is lost, and one written into the project's rules is applied next time. Much of this document began as those notes.

---

## If you are starting now

You don't need this wiki's tooling to begin. The scripts came later, each one after a problem. A sensible first version is:

1. One page saying who it is for and what it leaves out.
2. A template with the claim, its sources, how sure you are, and the date.
3. A source list with permanent IDs.
4. Ten entries, written slowly, with every citation opened and compared.
5. A changelog that includes corrections.
6. A date in the calendar to re-read what you published first.

Add a script when you have made the same mistake twice.

---

## What this guide does not show

- **It is one case.** One maintainer, one subject and eight months. A team would meet problems that never arose here, such as disagreement between editors.
- **It does not measure readers.** Nobody has tested whether people understand AI better after using the wiki.
- **It counts only the errors that were found.** Some of the corrections above took months to surface, so others are probably still there. If you find one, please [report it](CONTRIBUTING.md#how-to-suggest-a-new-term-or-correction).
- **It is a list of what worked and failed here.** Published research on this way of working is thin and recent, and the [Persistent Synthesis](concepts/persistent-synthesis.md) entry covers what exists.

---

*AI models drafted this document from the project's records. The maintainer set its scope and approved it. Version 1.0 · December 2026*
