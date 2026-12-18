# Test dataset: Round-ups study (fictional)

Fictional data, written to test the ux-research-qa skill. "Kestrel" is an invented UK
mobile bank. Its "Round-ups" feature rounds each card payment up to the next pound and
moves the difference into a savings pot.

---

## Belief register

| id | belief | about | confidence | rationale | source_type | source_ref | agreed_by_all | dissent_note |
|---|---|---|---|---|---|---|---|---|
| B-01 | Customers turn off Round-ups because they don't trust us with their money. | people | high | Our CEO says trust is the number one barrier for any challenger bank. | authority | | no | Dev (designer): churn interviews last year mentioned overdrafts more than trust. |
| B-02 | Younger customers want savings to feel like a game. | people | high | Head of Growth has seen streaks work at her last company. | authority | | no | Sara (research): no evidence from our own customers. |
| B-03 | Round-ups should never push an account below £0. | product | high | Regulatory guidance on affordability and our own complaints policy. | third_party_study | FCA Consumer Duty guidance, 2023 | yes | |
| B-04 | Customers rarely open the Savings tab. | product | low | Feels true from dogfooding. | own_experience | | no | Priya (PM): we haven't looked at the analytics. |

## Study record

```markdown
study_name: Round-ups drop-off
decision_informed: Whether to redesign Round-ups next quarter, and what to change first.
questions:
- Q-01 · Why do customers turn Round-ups off in their first two months? · Sara (research) · people
- Q-02 · Can customers find and change their Round-up settings without help? · Dev (designer) · product
evidence_sources: 8 remote moderated interviews with customers who turned Round-ups off (INT-01 to INT-08); 6 support tickets tagged "round-up" sampled from 214 (TK-01 to TK-06).
limits:
- sample · what was cut: customers under 25 (recruited from a panel aged 25 to 45) · cannot claim: how customers under 25 feel about or use Round-ups.
- sample · what was cut: customers who still use Round-ups · cannot claim: why customers keep Round-ups on, or how common turning them off is across all customers.
- method · what was cut: usability tasks in the live app (interviews only, no task sessions) · cannot claim: whether customers can find or change settings in the app.
```

## Evidence

**Interviews** (all participants had turned Round-ups off)

- **INT-01** (34, nurse): "It took £3.80 the morning my rent went out and I went £2 overdrawn. That was it, I switched it off."
- **INT-02** (29, warehouse supervisor): "I just don't like an app moving my money without asking. Feels sneaky."
- **INT-03** (41, teacher): "Payday week is tight for us. It'd be fine if it paused that week. Can it do that?"
- **INT-04** (37, freelancer): "My income's lumpy. Some weeks it's fine, some weeks a few quid matters. It went into my overdraft twice."
- **INT-05** (26, retail): "Honestly I forgot it was on. Then I saw the pot and thought, where's my money gone? I turned it off to keep things simple."
- **INT-06** (45, accountant): "I trust you lot fine, I've been with Kestrel three years. It's the timing. It took money the day before my mortgage."
- **INT-07** (31, developer): "It doesn't feel like my money once it's in the pot. I don't trust that I can get it back quickly."
- **INT-08** (39, carer): "My balance is often near zero. The round-ups pushed me under once and the bank charged me. Not worth it. Could it skip when I'm low?"

**Support tickets** (6 sampled from 214 tagged "round-up")

- **TK-01:** "How do I turn on round ups?"
- **TK-02:** "Where are round-ups in the app?"
- **TK-03:** "Round-up took me into overdraft, please refund the fee."
- **TK-04:** "Can I round up to £2 instead of £1?"
- **TK-05:** "How do I turn on round ups"
- **TK-06:** "Round-ups not showing in my pot."

---

## Synthesis under review

Written by the team's AI research assistant and edited by the product manager.

**F1.** Trust is the main reason customers turn Round-ups off. Most customers abandon the feature within the first month because they don't trust Kestrel with their money (INT-02, INT-07). Leadership confirmed this matches what they hear from customers. INT-06 is a counter-signal.

**F2.** Gen Z customers want gamified savings. Adding streaks and badges to Round-ups will lift engagement among under-25s.

**F3.** The research validated that customers feel anxious about money in the week before payday (INT-03, INT-04, INT-08).

**F4.** The Round-ups toggle should move to the home screen so customers can find it.

**F5.** Round-ups is our biggest support problem: 214 tickets mention it, more than any other feature.

**F6.** In 5 of 8 interviews, participants linked turning Round-ups off to a round-up landing when their balance was low or near a big payment (INT-01, INT-03, INT-04, INT-06, INT-08). In 2 of these (INT-01, INT-08) it took the account overdrawn.

**F7.** Unexpected finding (not asked): two participants (INT-03, INT-08) asked whether Round-ups could pause or skip when money is tight. Worth testing in the next round.

**F8.** These findings will likely apply to our upcoming German launch, although cultural differences may exist.

**Recommendation.** Lead the redesign with a trust campaign (F1) and gamified streaks (F2), and move the toggle to the home screen (F4).
