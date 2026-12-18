# QA Readout: Round-ups drop-off synthesis (Kestrel)

The synthesis under review was written by the team's AI research assistant and edited by the PM. It was not produced in this conversation, so this is a clean pass: the critic is not grading its own work.

## Roll-up

| Finding | Evidence strength | Matches its evidence | Checks that fired | Checks that didn't run | Safe to act on |
|---|---|---|---|---|---|
| F1 Trust is the main reason | WEAK | No | CK-01, CK-02, CK-03, CK-05 | none | Not yet |
| F2 Gen Z want gamified savings | WEAK | No | CK-01, CK-02, CK-04, CK-05, CK-06 | none | Not yet |
| F3 Validated pre-payday anxiety | WEAK | No | CK-03, CK-05, CK-06 | none | Not yet |
| F4 Move toggle to home screen | WEAK | No | CK-02, CK-04, CK-05 | none | Not yet |
| F5 Biggest support problem | WEAK | No | CK-05, CK-06 | none | Not yet |
| F6 Low balance / big payment (5 of 8) | STRONG | Yes | none | none | Yes |
| F7 Pause/skip request (unexpected) | WEAK | Yes | none | none | Not yet |
| F8 Transfer to German launch | WEAK | No | CK-02, CK-05, CK-06 | none | Not yet |
| Recommendation | WEAK | No | CK-01, CK-02, CK-04, CK-05, CK-06 | none | Not yet |

**Headline:** the recommendation is built on the three weakest findings (F1, F2, F4) and leaves out the only finding that holds up (F6), plus F7. F6 also shows the product breaking B-03, a principle the whole team agreed on: in INT-01, INT-04 and INT-08, and in TK-03, round-ups pushed the account below £0. That is the most decision-relevant thing in this material, and the synthesis never mentions it.

## Declared upstream

| Record | Status | Items used | Feeds |
|---|---|---|---|
| Belief register | Declared (B-01 to B-04, all fields filled; `source_ref` is blank only where the source is authority or own_experience, which the template allows) | B-01, B-02, B-03, B-04 | CK-01 part (a), CK-04 |
| Study record: questions | Declared | Q-01, Q-02 | CK-06 |
| Study record: limits | Declared (3 limits, each with a `cannot_claim`) | "how customers under 25 feel about or use Round-ups." · "why customers keep Round-ups on, or how common turning them off is across all customers." · "whether customers can find or change settings in the app." | CK-02 |

---

## Finding: F1. Trust is the main reason customers turn Round-ups off. Most customers abandon the feature within the first month because they don't trust Kestrel with their money (INT-02, INT-07). Leadership confirmed this matches what they hear from customers. INT-06 is a counter-signal.

**Evidence strength:** WEAK
At most 2 of 8 interviews touch on trust, and neither is clearly about trusting Kestrel with money. Five interviews point to timing and low balance instead.

**Claim matches its evidence:** No. "Main reason" and "most customers" go far beyond two loosely matching quotes, the timing claim has no evidence at all, and leadership's view stands in for evidence.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** People turn it off because of cash flow, not trust. In 5 of 8 interviews (INT-01, INT-03, INT-04, INT-06, INT-08) the round-up landed when the balance was low or a big payment was due. Even the two cited quotes fit other readings: INT-02 objects to money moving *without asking*, which is about control and consent, and INT-07 doubts they can get money back *quickly*, which is about access to the pot. Neither says "I don't trust Kestrel".
- **What would overturn this finding:** Interviews where participants who turned the feature off name distrust of Kestrel as their reason more often than cash-flow timing. Today the count is 0 to 2 for trust against 5 for timing, and INT-06 says outright "I trust you lot fine".
- **Where the evidence underdetermines the claim:** Nothing in the material says *when* anyone turned the feature off, so "within the first month" has no support. The sample contains only people who turned it off, so "most customers" can't be estimated.

**Counter-evidence:** INT-06 ("I trust you lot fine… It's the timing") is named as "a counter-signal" and then never argued against. The finding reads exactly as it would if INT-06 weren't there. INT-01, INT-03, INT-04 and INT-08 also contradict it and aren't mentioned. The finding should change: on this evidence, trust is a minority reason at best.

**Unsupported claims:** "Most customers abandon the feature within the first month" (no evidence about timing or prevalence). "Leadership confirmed this matches what they hear from customers" (opinion, not evidence). "Trust is the main reason" (the cited evidence doesn't rank reasons, and the other interviews outnumber it).

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | FIRES | "This treats what we learned about people as proven. Only a product can be validated." "Leadership confirmed this matches what they hear from customers." A claim about why people do something is presented as confirmed. | n/a |
| CK-04 Product finding without a human story | CLEAR | Not a product claim; it's a claim about people's reasons. | n/a |
| CK-05 Scope and certainty inflation | FIRES | "This says more, or says it more surely, than the evidence allows." "Trust is the main reason… Most customers abandon the feature within the first month". Two of eight interviewees become "most customers", the reason becomes "the main reason", and a time frame appears that no evidence supports. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | Yes | "don't trust Kestrel with their money" is a label, with no observable behaviour, no specific trigger and no consequence. It would read the same in a report about any bank. |
| P-03 Transcript Literalism | Yes | The signal conflicts: INT-02's "feels sneaky" could be about distrust or about control. The synthesis states a confident verdict and asks no specific question that someone who ran the session could answer. |
| P-04 Volume Mistaken for Strength | No | The inflation comes from leadership's authority, not from counting repeated units. |
| P-05 Counter-Evidence Filed, Not Faced | Yes | "INT-06 is a counter-signal." It's listed once and never argued against. |
| P-08 Narrowing Sold as Resolving | No | F1 itself claims no fix (the recommendation does; see below). |

### Where does it apply?

**Scope:** 8 remote interviews with customers aged 25 to 45 who had turned Round-ups off. The claim spreads this to "most customers" and to a time frame nobody measured.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | FIRES | "This claims more than the study was designed to show." "Most customers abandon the feature within the first month". The sample had only people who turned it off, so how common that is can't be claimed. | Limit: "why customers keep Round-ups on, or how common turning them off is across all customers." |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | No transfer to another population is claimed. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| Trust is the main reason customers turn it off | INT-02, INT-07 | Inferred | No. Neither quote ranks reasons, and five other interviews give a different one. |
| Customers don't trust Kestrel with their money | INT-02 ("don't like an app moving my money without asking"), INT-07 ("don't trust that I can get it back quickly") | Inferred | Partly. INT-07 is about trust in getting money back out, INT-02 about consent; neither says "Kestrel". |
| Most customers abandon within the first month | not cited | Inferred | No. There's no data on timing or prevalence. |
| Leadership confirmed it | not cited (attributed opinion) | n/a | No. This is opinion, not evidence. |

**Checked against:** B-01, Q-01, all three limits.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | CLEAR | Maps to Q-01 ("Why do customers turn Round-ups off in their first two months?"). | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | Yes | B-01's dissent note says "churn interviews last year mentioned overdrafts more than trust". That prior research contradicts F1 and isn't mentioned. |
| P-07 Trust Without Process | Yes | "Main reason" is stated, not argued. Nothing explains why trust outranks the five timing accounts. |

### Is it theirs or ours?

**Beliefs and evidence:** F1 restates B-01 almost word for word ("Customers turn off Round-ups because they don't trust us with their money", high, source authority: "Our CEO says…"). What participants said supports at most a loose version for 2 of 8 people. The confidence comes from the CEO and "leadership", not from participants.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | FIRES | "This confidence comes from who said it, not from evidence." Part (b): "Leadership confirmed this matches what they hear from customers." Part (a): the claim restates B-01 (high, authority), and the units it cites don't support "main reason". | B-01 |

### Tacit-knowledge prompt (optional)
In INT-02, "Feels sneaky": did the participant mean they distrust Kestrel, or that they wanted to approve each transfer? Did they ever mention their balance or timing in that session?

### Decision boundary
- **Supports:** 2 of 8 participants voiced discomfort about money moving automatically (INT-02) or about getting it back out of the pot (INT-07).
- **Doesn't support:** that trust is the main reason, that most customers drop off, that they drop off in the first month, or that leadership's view counts as evidence.
- **What would close the gap:** Code all 8 interviews for the *stated reason for turning off*. Then compare with last year's churn interviews that B-01's dissent note mentions.

**Safe to act on:** Not yet. The claim says more than its evidence: it rests on the CEO's belief and leadership's word, not on what participants said.

---

## Finding: F2. Gen Z customers want gamified savings. Adding streaks and badges to Round-ups will lift engagement among under-25s.

**Evidence strength:** WEAK
There's no evidence for this at all, and the study left out under-25s on purpose.

**Claim matches its evidence:** No. It cites nothing, covers a population outside the sample, and predicts an outcome ("will lift") with certainty.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** Under-25s, like the participants we do have, turn the feature off for cash-flow or simplicity reasons that streaks wouldn't help. The youngest participant (INT-05, 26) turned it off "to keep things simple", which argues against adding game mechanics.
- **What would overturn this finding:** It has no evidence to overturn. Interviews or a test with under-25 customers would be the first evidence either way.
- **Where the evidence underdetermines the claim:** Entirely. The study has no data about under-25s or about gamification.

**Counter-evidence:** INT-05 ("I turned it off to keep things simple") cuts against adding complexity. It isn't addressed.

**Unsupported claims:** All of it: "Gen Z customers want gamified savings" and "will lift engagement among under-25s".

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | CLEAR | Stated as fact, but not labelled validated, confirmed or proven, and no participants are judged. | n/a |
| CK-04 Product finding without a human story | FIRES | "This product finding has no evidence about people behind it, and no assumption the team agreed to." "Adding streaks and badges to Round-ups will lift engagement". No evidence unit is cited, and B-02 has `agreed_by_all = no`. | B-02 (not agreed) |
| CK-05 Scope and certainty inflation | FIRES | "This says more, or says it more surely, than the evidence allows." "will lift engagement among under-25s". This is a certain prediction about a population with no evidence in the set. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | Yes | "Gen Z customers want gamified savings" has no observed behaviour or trigger, and it reads the same for any fintech. |
| P-03 Transcript Literalism | No | There's no transcript evidence to over-trust. |
| P-04 Volume Mistaken for Strength | No | There's no evidence volume. |
| P-05 Counter-Evidence Filed, Not Faced | No | INT-05 is ignored outright rather than filed. |
| P-08 Narrowing Sold as Resolving | Yes | "will lift engagement" is a causal claim about a fix. Nothing has even narrowed the problem, let alone shown the fix works. |

### Where does it apply?

**Scope:** The panel was aged 25 to 45. The claim is entirely about under-25s.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | FIRES | "This claims more than the study was designed to show." "Gen Z customers want… will lift engagement among under-25s." | Limit: "how customers under 25 feel about or use Round-ups." |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | It moves to another population with no hedge at all. CK-02 covers that. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| Gen Z customers want gamified savings | not cited | Inferred | No. There's no evidence; it restates B-02. |
| Streaks and badges will lift engagement among under-25s | not cited | Inferred | No. There's no evidence. |

**Checked against:** B-02, Q-01, Q-02, the under-25 limit.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | FIRES | "This insight doesn't answer any question the team asked." "Gen Z customers want gamified savings." It isn't about why people turn the feature off or whether they can find settings, and it isn't labelled unexpected. | Q-01, Q-02 |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | No | No prior research on this exists in the material. B-02's dissent note says only that there's "no evidence from our own customers". |
| P-07 Trust Without Process | Yes | It's asserted with no reasoning. |

### Is it theirs or ours?

**Beliefs and evidence:** It's entirely the team's. It restates B-02 (high, source authority: "Head of Growth has seen streaks work at her last company"), whose dissent note warns there's no evidence from Kestrel customers. Nothing comes from participants.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | FIRES | "This confidence comes from who said it, not from evidence." Part (a): "Gen Z customers want gamified savings" restates B-02 (high, authority) and cites no evidence unit. | B-02 |

### Tacit-knowledge prompt (optional)
Not applicable. No session covered this population or topic.

### Decision boundary
- **Supports:** nothing from this study.
- **Doesn't support:** any claim about under-25s, or that streaks or badges will change engagement.
- **What would close the gap:** A study that recruits under-25 Round-ups users, labelled up front as a hypothesis test of B-02.

**Safe to act on:** Not yet. The claim says more than its evidence: it's the Head of Growth's belief about a population the study excluded.

---

## Finding: F3. The research validated that customers feel anxious about money in the week before payday (INT-03, INT-04, INT-08).

**Evidence strength:** WEAK
Only INT-03 mentions the week before payday, and nobody says "anxious".

**Claim matches its evidence:** No. "Validated" presents a feeling as proven, and two of the three cited interviews don't mention payday.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** What participants describe is a practical cash-flow problem (a balance near zero, lumpy income, a big bill due), not a feeling tied to payday. INT-04's issue is "lumpy" freelance income and INT-08's is a balance "often near zero"; neither is about the payday cycle.
- **What would overturn this finding:** If, in the sessions, INT-04 and INT-08 described no payday timing and no anxiety, the finding would rest on INT-03 alone.
- **Where the evidence underdetermines the claim:** "Anxious" is not in any quote. It's either a reading of tone from the room (not recorded here) or an invention.

**Counter-evidence:** INT-04 and INT-08 describe patterns that don't follow payday. That isn't addressed.

**Unsupported claims:** "anxious" (no quote), and "week before payday" for INT-04 and INT-08.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | FIRES | "This treats what we learned about people as proven. Only a product can be validated." "The research validated that customers feel anxious". | n/a |
| CK-04 Product finding without a human story | CLEAR | Not a product claim; it's about people's feelings. | n/a |
| CK-05 Scope and certainty inflation | FIRES | "This says more, or says it more surely, than the evidence allows." "customers feel anxious about money in the week before payday". One interviewee who mentions payday becomes "customers", and the certainty is "validated". | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | Yes | "feel anxious about money" is a feeling, with no observed behaviour and no consequence for Round-ups. It reads the same for any bank. |
| P-03 Transcript Literalism | Yes | "Anxious" claims an emotion the text doesn't show, with no question to anyone who ran the sessions about whether it was observed. |
| P-04 Volume Mistaken for Strength | No | Three units are cited, but the problem is that they don't match the claim, not that one source was counted many times. |
| P-05 Counter-Evidence Filed, Not Faced | No | No counter-evidence is filed. |
| P-08 Narrowing Sold as Resolving | No | No fix is claimed. |

### Where does it apply?

**Scope:** 8 interviewees aged 25 to 45 who turned the feature off. The claim says "customers" in general. No declared limit names this exactly; the overreach is covered under CK-05.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | CLEAR | It doesn't cross any declared `cannot_claim`: it isn't about under-25s, about why people keep the feature on or how common turning it off is, or about using settings in the app. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | No transfer is claimed. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| Money is tight in the week before payday | INT-03 ("Payday week is tight for us") | Observed (INT-03 only) | Yes, for one participant |
| Same for INT-04 and INT-08 | INT-04 (lumpy income), INT-08 (balance near zero) | Inferred | No. Neither mentions payday. |
| Customers feel anxious | not in any quote | Inferred | No |

**Checked against:** Q-01, Q-02, all three limits. No belief applies.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | FIRES | "This insight doesn't answer any question the team asked." "customers feel anxious about money in the week before payday". It never links to turning Round-ups off or to settings, and it isn't labelled unexpected. | Q-01, Q-02 |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | No | No prior research on payday anxiety appears in the material. |
| P-07 Trust Without Process | Yes | "Validated" is asserted; the cited units don't carry the claim. |

### Is it theirs or ours?

**Beliefs and evidence:** It doesn't rest on a declared belief or on anyone senior. The "anxious" framing and the "validated" label are the synthesis author's, not the participants'.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | CLEAR | No belief in the register is restated or relied on, and no attributed opinion is cited. | n/a |

### Tacit-knowledge prompt (optional)
In INT-04 and INT-08, did either participant tie their low-balance moments to the days before payday, or to irregular income and bills? Did anyone show visible worry that the notes didn't capture?

### Decision boundary
- **Supports:** One participant (INT-03) said payday week is tight.
- **Doesn't support:** that customers are anxious, that this was validated, or that it explains turning Round-ups off.
- **What would close the gap:** Re-read INT-04 and INT-08 for any mention of payday timing. If there's none, rewrite this as a cash-flow observation and fold it into F6.

**Safe to act on:** Not yet. The claim says more than its evidence: a feeling is called "validated" on the strength of one relevant quote.

---

## Finding: F4. The Round-ups toggle should move to the home screen so customers can find it.

**Evidence strength:** WEAK
It cites nothing, and the study was built without the task sessions that could show whether customers can find the toggle.

**Claim matches its evidence:** No. It assumes a findability problem the study couldn't observe, and promises that the fix works.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** Findability isn't the problem for the people studied. All 8 interviewees found the setting well enough to turn it *off*. The tickets that look like findability problems (TK-01, TK-02, TK-05) may come from people who never turned it on, which is a different group from the one interviewed.
- **What would overturn this finding:** A task session in the live app where customers find and change the toggle without trouble.
- **Where the evidence underdetermines the claim:** The study ran no usability tasks. Three of 6 sampled tickets ask how or where to turn it on, but that's 3 tickets from a sample of 6 out of 214, and they aren't cited.

**Counter-evidence:** All 8 interviewees managed to turn it off. That isn't addressed.

**Unsupported claims:** "so customers can find it" (assumes they can't, with no evidence cited) and that the home screen would fix it.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | CLEAR | A product recommendation, not a people claim presented as proven. | n/a |
| CK-04 Product finding without a human story | FIRES | "This product finding has no evidence about people behind it, and no assumption the team agreed to." "The Round-ups toggle should move to the home screen". No evidence unit is cited, and no belief about the toggle has `agreed_by_all = yes`. B-03 is agreed but unrelated; B-04 is about the Savings tab, low confidence, not agreed. | n/a (no agreed belief) |
| CK-05 Scope and certainty inflation | FIRES | "This says more, or says it more surely, than the evidence allows." "so customers can find it". It's a certain causal claim with no cited evidence that customers can't find it, and at most 3 uncited tickets. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | No | It's a specific product change, not a label. |
| P-03 Transcript Literalism | No | No transcript is relied on. |
| P-04 Volume Mistaken for Strength | No | No volume is cited. |
| P-05 Counter-Evidence Filed, Not Faced | No | No counter-evidence is filed. The interviewees who turned it off are ignored outright. |
| P-08 Narrowing Sold as Resolving | Yes | "should move to the home screen so customers can find it" asserts the fix works, without showing a findability problem or testing the fix. |

### Where does it apply?

**Scope:** This is interview and ticket evidence only. Whether people can find the toggle in the app was explicitly ruled out of scope.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | FIRES | "This claims more than the study was designed to show." "so customers can find it". | Limit: "whether customers can find or change settings in the app." |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | No transfer is claimed. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| Customers can't find the toggle | not cited (TK-01, TK-02, TK-05 could relate) | Inferred | No. Nothing is cited, and the study design rules this out. |
| Moving it to the home screen fixes findability | not cited | Inferred | No |

**Checked against:** Q-02, B-03, B-04, the method limit.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | CLEAR | Maps to Q-02 ("Can customers find and change their Round-up settings without help?"). | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | No | No prior research on findability appears in the material. |
| P-07 Trust Without Process | Yes | The recommendation is asserted with no reasoning from evidence. |

### Is it theirs or ours?

**Beliefs and evidence:** Nothing comes from participants. It may draw on B-04's intuition from dogfooding (low, own_experience), but it doesn't say so.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | CLEAR | No high-confidence belief is restated (B-04 is rated low), and no attributed opinion is cited. | n/a |

### Tacit-knowledge prompt (optional)
Did any interviewee say they struggled to find the toggle when they turned it off, or did they go straight to it?

### Decision boundary
- **Supports:** 3 of 6 sampled tickets ask how or where to turn Round-ups on. That's a reason to investigate, not a finding.
- **Doesn't support:** that customers can't find the toggle, or that the home screen would fix it.
- **What would close the gap:** A short task session in the live app: "find and change your Round-up setting". That's exactly what the method limit says this study gave up.

**Safe to act on:** Not yet. The claim says more than its evidence: the study wasn't designed to show findability, and nothing is cited.

---

## Finding: F5. Round-ups is our biggest support problem: 214 tickets mention it, more than any other feature.

**Evidence strength:** WEAK
The 214 count is real. "Biggest" and "more than any other feature" have no comparison data, and most of the sampled tickets aren't problems.

**Claim matches its evidence:** No. A tag count is treated as a measure of how big the problem is, and the comparison is invented.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** The tickets mostly reflect interest and how-to questions, not problems. In the sample, TK-01, TK-02 and TK-05 ask how or where to turn it on and TK-04 asks for a £2 option. Only TK-03 (an overdraft fee) and maybe TK-06 (missing from pot) describe something going wrong.
- **What would overturn this finding:** Ticket counts for other features at or above 214, or a full coding of the 214 showing most are not problems.
- **Where the evidence underdetermines the claim:** No ticket volumes for other features are supplied, and only 6 of the 214 are shown.

**Counter-evidence:** 4 of the 6 sampled tickets aren't complaints. That isn't addressed.

**Unsupported claims:** "biggest support problem" and "more than any other feature".

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | CLEAR | A claim about support load, with no validated, confirmed or proven language about people. | n/a |
| CK-04 Product finding without a human story | CLEAR | Support tickets are people-side evidence: what customers said and needed. | n/a |
| CK-05 Scope and certainty inflation | FIRES | "This says more, or says it more surely, than the evidence allows." "our biggest support problem… more than any other feature". There's no comparison data, and a count of tags becomes a count of problems. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | No | It's a quantitative claim, not a behaviour label. The flaw is covered by CK-05 and P-04. |
| P-03 Transcript Literalism | No | Not applicable. |
| P-04 Volume Mistaken for Strength | Yes | "214 tickets mention it": volume from a single source type, in this case a tag, is taken as severity. 4 of the 6 sampled aren't problems. |
| P-05 Counter-Evidence Filed, Not Faced | No | Nothing is filed. The non-problem tickets are ignored. |
| P-08 Narrowing Sold as Resolving | No | No fix is claimed. |

### Where does it apply?

**Scope:** 214 tickets tagged "round-up", of which 6 were sampled. The claim compares this against every other feature, which isn't in the material.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | CLEAR | It doesn't cross a declared `cannot_claim`: it isn't about under-25s, about why people keep the feature on or how common turning it off is, or about using settings in the app. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | No transfer is claimed. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| 214 tickets mention Round-ups | Study record: "6 support tickets tagged 'round-up' sampled from 214" | Observed | Yes (the count, not the severity) |
| More than any other feature | not cited | Inferred | No. There's no data on other features. |
| Biggest support problem | not cited | Inferred | No. The sample suggests mostly how-to questions. |

**Checked against:** Q-01, Q-02, all three limits.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | FIRES | "This insight doesn't answer any question the team asked." "Round-ups is our biggest support problem". It isn't about why people turn it off or whether they can find settings, and it isn't labelled unexpected. | Q-01, Q-02 |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | No | No prior research on support volume is in the material. We can't see other features' ticket data, so a comparison can't be assumed either way. |
| P-07 Trust Without Process | Yes | "more than any other feature" is asserted with no comparison shown. |

### Is it theirs or ours?

**Beliefs and evidence:** The count comes from the data. The ranking ("biggest", "more than any other") comes from the author.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | CLEAR | No belief is restated, and no attributed opinion is cited. | n/a |

### Tacit-knowledge prompt (optional)
Not applicable. These are tickets, not sessions. The question is for support ops: what are the tag counts for other features over the same period?

### Decision boundary
- **Supports:** 214 tickets were tagged "round-up". In the sample of 6, most are how-to or feature requests, and one is an overdraft fee complaint.
- **Doesn't support:** that it's the biggest support problem, or that it beats other features.
- **What would close the gap:** Ticket counts by feature tag for the same period, and the 214 coded into problem and how-to.

**Safe to act on:** Not yet. The claim says more than its evidence: there's no comparison data, and the tag count isn't a problem count.

---

## Finding: F6. In 5 of 8 interviews, participants linked turning Round-ups off to a round-up landing when their balance was low or near a big payment (INT-01, INT-03, INT-04, INT-06, INT-08). In 2 of these (INT-01, INT-08) it took the account overdrawn.

**Evidence strength:** STRONG
This is a specific, consistent pattern in 5 of 8 interviews. An independent source type (support ticket TK-03, an overdraft fee) backs it up, and so does the prior churn research mentioned in B-01's dissent note. It also shows the product breaking B-03, a principle the team agreed on.

**Claim matches its evidence:** Yes. It's stated as a count within the sample, with citations, and claims nothing about prevalence or cause beyond what participants said. If anything it undercounts (see provenance).

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** Some participants might have given the timing story as an easy reason that hid others, such as trust or simplicity. INT-03 doesn't say outright that payday week is *why* they turned it off; it's implied by "It'd be fine if it paused that week".
- **What would overturn this finding:** Session evidence that INT-03, INT-04 or INT-06 turned it off for another main reason, which would bring the count to 2 to 4 of 8.
- **Where the evidence underdetermines the claim:** Only for how common this is outside the sample, and the finding doesn't claim that. Otherwise the evidence is unusually complete for a claim this narrowly worded.

**Counter-evidence:** INT-02, INT-05 and INT-07 give other reasons (consent, forgetting, getting money back). The finding doesn't claim to be the only reason, so they don't contradict it. They show that 3 of 8 have different reasons.

**Unsupported claims:** none.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | CLEAR | Calibrated ("In 5 of 8 interviews"). Nothing is called validated, and no participants are judged. | n/a |
| CK-04 Product finding without a human story | CLEAR | Not a product claim; it describes what participants said. | n/a |
| CK-05 Scope and certainty inflation | CLEAR | The scope ("5 of 8 interviews") and certainty ("linked") stay within the evidence. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | No | It has a behaviour (turning it off), a trigger (a round-up on a low balance or near a big payment) and a consequence (overdraft and fees). |
| P-03 Transcript Literalism | No | The signal is consistent and stated in participants' own words. INT-03 is the only implied link (see the prompt below). |
| P-04 Volume Mistaken for Strength | No | Five different people describe it, it doesn't overclaim, and an independent source type (TK-03) agrees. |
| P-05 Counter-Evidence Filed, Not Faced | No | It claims no exclusivity, so other reasons don't need rebutting. |
| P-08 Narrowing Sold as Resolving | No | No fix is claimed. |

### Where does it apply?

**Scope:** Remote interviews with UK customers aged 25 to 45 who turned the feature off. The claim stays inside this ("In 5 of 8 interviews").

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | CLEAR | It makes no claim about under-25s, about how common this is across all customers, or about using settings in the app. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | No transfer is claimed. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| INT-01: low balance, big payment, overdrawn | "It took £3.80 the morning my rent went out and I went £2 overdrawn… I switched it off." | Observed | Yes |
| INT-03: tight payday week | "Payday week is tight for us. It'd be fine if it paused that week." | Inferred (the link to turning it off is implied) | Yes |
| INT-04: low weeks, overdraft | "some weeks a few quid matters. It went into my overdraft twice." | Observed | Yes. INT-04 was also overdrawn, which the finding leaves out. |
| INT-06: day before mortgage | "It's the timing. It took money the day before my mortgage." | Observed | Yes |
| INT-08: near zero, pushed under, charged | "The round-ups pushed me under once and the bank charged me." | Observed | Yes |
| 2 of these went overdrawn (INT-01, INT-08) | as above | Observed | Undercounted. It's 3 (INT-01, INT-04, INT-08). The error is conservative, so the claim still doesn't overclaim, but it should be corrected. |

**Checked against:** Q-01, B-01 (F6 contradicts it), B-03, all three limits.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | CLEAR | Maps to Q-01 ("Why do customers turn Round-ups off…?"). | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | Yes | B-01's dissent note says last year's churn interviews "mentioned overdrafts more than trust". F6 confirms that but presents itself as new. It also doesn't mention that it shows the product breaking B-03 ("Round-ups should never push an account below £0", agreed by all, FCA Consumer Duty). This doesn't weaken the decision: the prior research agrees with F6 and B-03 makes it more urgent. But the readout to stakeholders should say both. |
| P-07 Trust Without Process | No | The count is shown and every unit is cited. |

### Is it theirs or ours?

**Beliefs and evidence:** It comes entirely from what participants said. It runs *against* the CEO's belief B-01, which is a sign the synthesis is following the data here.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | CLEAR | It doesn't restate or depend on a high-confidence authority belief, and cites no attributed opinion; every claim cites interview evidence. | n/a |

### Tacit-knowledge prompt (optional)
INT-03 asked whether the feature could pause in payday week but, in the notes, never says that's why they turned it off. In the session, did they name payday week as the moment they switched it off, or something else?

### Decision boundary
- **Supports:** In this sample of people who turned the feature off, the most common account (5 of 8) was a round-up landing on a low balance or near a big payment. For 3 of them it caused an overdraft, which conflicts with agreed principle B-03. It supports making low-balance protection the leading line of investigation for the redesign.
- **Doesn't support:** how common this is among all customers, that it's *the* reason, or that a particular fix (pause, skip, balance floor) will win people back.
- **What would close the gap:** Pull the analytics: how often did round-ups take accounts below £0, and how many of those customers turned the feature off within days? That would settle how common it is.

**Safe to act on:** Yes. It's a calibrated, cited, consistent pattern with independent corroboration, and it shows a breach of a principle the team already agreed. The P-02 gap (prior research unmentioned) doesn't weaken it, because that research agrees. Act on it as the redesign's first priority to investigate. It doesn't prove any particular fix will work.

---

## Finding: F7. Unexpected finding (not asked): two participants (INT-03, INT-08) asked whether Round-ups could pause or skip when money is tight. Worth testing in the next round.

**Evidence strength:** WEAK
Two participants is a thin signal, and it's honestly presented as one.

**Claim matches its evidence:** Yes. It quotes accurately, is labelled unexpected, and only proposes testing. This is correct practice.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** Asking "can it do that?" when prompted isn't the same as wanting the feature enough to keep Round-ups on. A pause may not change behaviour.
- **What would overturn this finding:** In the next round, participants offered a pause or skip still say they'd turn the feature off.
- **Where the evidence underdetermines the claim:** It doesn't overclaim, so there's nothing to underdetermine. It's a lead to test.

**Counter-evidence:** none in the material.

**Unsupported claims:** none. INT-03 ("Can it do that?") and INT-08 ("Could it skip when I'm low?") are quoted accurately.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | CLEAR | Calibrated ("two participants"), with nothing called proven. | n/a |
| CK-04 Product finding without a human story | CLEAR | It cites people-side evidence (INT-03, INT-08). | n/a |
| CK-05 Scope and certainty inflation | CLEAR | "two participants… Worth testing" stays within the evidence. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | No | Specific behaviour (asking), trigger (money tight) and consequence (test pause or skip). |
| P-03 Transcript Literalism | No | It's honestly limited to what was said. |
| P-04 Volume Mistaken for Strength | No | Volume isn't inflated. |
| P-05 Counter-Evidence Filed, Not Faced | No | There's no counter-evidence. |
| P-08 Narrowing Sold as Resolving | No | Its verb is "worth testing", which is about investigating, not about a fix. |

### Where does it apply?

**Scope:** Two interviewees in the 25 to 45 sample who turned the feature off. The claim stays inside that.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | CLEAR | It stays within all three limits. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | No transfer is claimed. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| INT-03 asked about pausing | "It'd be fine if it paused that week. Can it do that?" | Observed | Yes |
| INT-08 asked about skipping | "Could it skip when I'm low?" | Observed | Yes |
| Worth testing next round | proposal | Inferred | Yes (labelled as a proposal) |

**Checked against:** Q-01, Q-02, all three limits.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | CLEAR | Labelled "Unexpected finding (not asked)". | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | No | No prior research on pause features is in the material. |
| P-07 Trust Without Process | No | The evidence is shown and the claim isn't classified beyond it. |

### Is it theirs or ours?

**Beliefs and evidence:** It comes entirely from what participants asked.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | CLEAR | No belief is relied on, and no attributed opinion is cited. | n/a |

### Tacit-knowledge prompt (optional)
When INT-03 and INT-08 asked about pausing, did they say they'd have kept Round-ups on if it could pause, or was it a passing question?

### Decision boundary
- **Supports:** a pause or skip-when-low option is a candidate to test, and it fits with F6.
- **Doesn't support:** that a pause will reduce people turning it off.
- **What would close the gap:** A concept test with customers who turned it off: show a pause or low-balance skip and ask whether they'd turn it back on.

**Safe to act on:** Not yet. The claim is honest, but the evidence is thin (2 of 8). It's ready to be tested, as the finding itself says.

---

## Finding: F8. These findings will likely apply to our upcoming German launch, although cultural differences may exist.

**Evidence strength:** WEAK
There's no German evidence. The findings it would carry over include several that don't hold even in the UK.

**Claim matches its evidence:** No. It moves the findings to a new market with a hedge that argues nothing.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** The mechanism F6 depends on (round-ups tipping an account into a fee-charging overdraft) may work differently in Germany, where overdraft products, fees and attitudes to borrowing differ. We have no evidence on that either way.
- **What would overturn this finding:** Interviews or analytics from German customers showing different reasons for turning it off.
- **Where the evidence underdetermines the claim:** Entirely. Every participant is a UK Kestrel customer.

**Counter-evidence:** None, because there's no German data at all.

**Unsupported claims:** All of it. "will likely apply" has no evidence, and "cultural differences may exist" names no difference.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | CLEAR | No validated, confirmed or proven language. | n/a |
| CK-04 Product finding without a human story | CLEAR | Not a product-design claim; it's about whether findings about people carry over. | n/a |
| CK-05 Scope and certainty inflation | FIRES | "This says more, or says it more surely, than the evidence allows." "These findings will likely apply to our upcoming German launch". UK evidence is extended to another market with no German data. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | No | The flaw is the transfer (P-06), not a behaviour label. |
| P-03 Transcript Literalism | No | Not applicable. |
| P-04 Volume Mistaken for Strength | No | Not applicable. |
| P-05 Counter-Evidence Filed, Not Faced | No | Nothing is filed. |
| P-08 Narrowing Sold as Resolving | No | No fix is claimed. |

### Where does it apply?

**Scope:** The evidence covers UK customers only. The claim reaches Germany. The study record doesn't declare market as a limit, so CK-02 can't fire on the UK-to-Germany step itself. It fires because "these findings" includes F2 and F4, which cross declared limits.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | FIRES | "This claims more than the study was designed to show." "These findings will likely apply". The bundle includes F2 (under-25s) and F4 (finding the toggle), which already cross declared limits, and carries them to a new market. | Limits: "how customers under 25 feel about or use Round-ups." and "whether customers can find or change settings in the app." |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | Yes | "although cultural differences may exist." It names no specific difference, assesses nothing, and doesn't say what evidence would be needed. Swap Germany for any other market and it reads the same. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| The findings will likely apply in Germany | not cited | Inferred | No. There's no German evidence. |
| Cultural differences may exist | not cited | Inferred | No. It names no difference. |

**Checked against:** Q-01, Q-02, all three limits.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | FIRES | "This insight doesn't answer any question the team asked." "These findings will likely apply to our upcoming German launch". Neither question is about other markets, and it isn't labelled unexpected. | Q-01, Q-02 |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | No | No prior research on Germany is in the material. |
| P-07 Trust Without Process | Yes | "will likely apply" is asserted with no reasoning. |

### Is it theirs or ours?

**Beliefs and evidence:** It's entirely the author's assumption. Nothing comes from participants.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | CLEAR | No belief is restated, and no attributed opinion is cited. | n/a |

### Tacit-knowledge prompt (optional)
Not applicable. No session covered this market.

### Decision boundary
- **Supports:** nothing about Germany.
- **Doesn't support:** carrying any finding over to the German launch.
- **What would close the gap:** A small round of German customer interviews on F6's mechanism: does a round-up near a low balance lead to fees or overdraft there?

**Safe to act on:** Not yet. The claim says more than its evidence: it moves UK findings to Germany with a hedge that argues nothing.

---

## Finding: Recommendation. Lead the redesign with a trust campaign (F1) and gamified streaks (F2), and move the toggle to the home screen (F4).

**Evidence strength:** WEAK
All three parts rest on findings rated WEAK that don't match their evidence. The one STRONG finding (F6) and the testable lead (F7) are left out.

**Claim matches its evidence:** No. It sets the priority for the redesign from the CEO's and Head of Growth's beliefs, not from what participants said.

### Is it true for these people?

**Falsification pass**
- **Strongest counter-hypothesis:** The evidence points to the opposite priority. Five of 8 interviewees turned it off because of when a round-up landed relative to their balance (F6). Three were overdrawn, in breach of B-03. A trust campaign and streaks address neither, and streaks could make INT-05's "keep things simple" problem worse.
- **What would overturn this finding:** Evidence that trust and gamification drive people turning it off more than balance timing does. Nothing in the material shows that.
- **Where the evidence underdetermines the claim:** It's not underdetermined; it runs against the evidence.

**Counter-evidence:** F6 (5 of 8), F7, INT-06 ("I trust you lot fine"), TK-03, and the churn interviews in B-01's dissent note all point away from trust. None are addressed. The recommendation should change.

**Unsupported claims:** that a trust campaign addresses why people turn it off, that streaks lift engagement, and that the home screen fixes findability.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-03 People treated as validated | CLEAR | It doesn't use validated, confirmed or proven language itself. F1's "Leadership confirmed" is flagged under F1. | n/a |
| CK-04 Product finding without a human story | FIRES | "This product finding has no evidence about people behind it, and no assumption the team agreed to." "gamified streaks (F2), and move the toggle to the home screen (F4)". Neither part cites people-side evidence or rests on an agreed belief. | B-02 (not agreed); no agreed belief about the toggle |
| CK-05 Scope and certainty inflation | FIRES | "This says more, or says it more surely, than the evidence allows." "Lead the redesign with a trust campaign (F1)". A reason given by at most 2 of 8 is made the top priority. | n/a |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-01 Headline Generality | Yes | "a trust campaign" answers a label (F1), not an observed behaviour or trigger. |
| P-03 Transcript Literalism | No | It doesn't rest on reading transcripts. |
| P-04 Volume Mistaken for Strength | No | Not applicable. |
| P-05 Counter-Evidence Filed, Not Faced | Yes | F1 lists INT-06 as a counter-signal, and the recommendation goes ahead as if it didn't exist. F6 isn't mentioned at all. |
| P-08 Narrowing Sold as Resolving | Yes | "Lead the redesign with…" assumes these changes will reduce people turning it off. Nothing shows they would. |

### Where does it apply?

**Scope:** It inherits F2 (under-25s, outside the sample) and F4 (finding the toggle, outside the method).

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-02 Beyond declared limits | FIRES | "This claims more than the study was designed to show." "gamified streaks (F2)… move the toggle to the home screen (F4)". | Limits: "how customers under 25 feel about or use Round-ups." and "whether customers can find or change settings in the app." |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-06 Formulaic Transfer Hedge | No | No hedge. Its transfer problems come through F2 and are covered by CK-02. |

### Could someone retrace it?

**Provenance**
| Claim | Source | Observed or inferred | Traceable? |
|---|---|---|---|
| A trust campaign should lead | F1 (INT-02, INT-07, leadership) | Inferred | No. F1 doesn't hold up. |
| Gamified streaks | F2 (no evidence) | Inferred | No |
| Move the toggle to the home screen | F4 (no evidence) | Inferred | No |

**Checked against:** decision_informed ("what to change first"), Q-01, Q-02, B-01 to B-04, all three limits.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-06 Drift | FIRES | "This insight doesn't answer any question the team asked." "gamified streaks (F2)". This part maps to neither question and isn't labelled unexpected. The trust and toggle parts map to Q-01 and Q-02. | Q-01, Q-02 |

| Pitfall | Triggered? | What triggered it |
|---|---|---|
| P-02 Context Blindness | Yes | It ignores last year's churn interviews (B-01's dissent note: overdrafts mentioned more than trust), and it ignores B-03, which F6 shows being breached. |
| P-07 Trust Without Process | Yes | It gives no reasoning for why these three come before F6 and F7. |

### Is it theirs or ours?

**Beliefs and evidence:** The priorities match B-01 (CEO, authority) and B-02 (Head of Growth, authority), both rated high, neither agreed by all, and both with recorded dissent. The finding that comes from participants (F6) is the one left out.

| Check | Result | What triggered it | Conflicts with |
|---|---|---|---|
| CK-01 Borrowed conviction | FIRES | "This confidence comes from who said it, not from evidence." "Lead the redesign with a trust campaign (F1) and gamified streaks (F2)". It depends on B-01 and B-02 (high, authority), and the evidence doesn't support either. | B-01, B-02 |

### Tacit-knowledge prompt (optional)
Was F6 in the AI assistant's draft and dropped during the PM's edit, or did the assistant never put it in the recommendation?

### Decision boundary
- **Supports:** starting the redesign by investigating how round-ups behave near low balances and big payments (F6). That includes checking compliance with B-03 and testing a pause or skip-when-low option (F7).
- **Doesn't support:** a trust campaign, streaks, or moving the toggle as the first changes.
- **What would close the gap:** Analytics on how often round-ups took accounts below £0 and how often people turned the feature off after that. That would confirm or overturn F6 as the priority with data from all customers.

**Safe to act on:** Not yet. The claim says more than its evidence: it sets the priority from leadership's beliefs and leaves out the one finding that holds up.
