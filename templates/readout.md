# QA Readout Template

The readout is for the person who has to decide what to do next, who may not be a
researcher. Lead with the answer. Give detail only where a finding fails, and keep
the full audit trail in one compact table at the end. Every check still runs on
every finding; the short form changes what is shown, not what is checked.

If the user asks for a full audit or a per-check breakdown, use
[readout-full.md](readout-full.md) instead.

Rules that keep the readout honest:
- Replace every bracketed placeholder. Never copy a placeholder line back unfilled.
- Every finding gets **Evidence strength**, **Claim matches its evidence** and
  **Safe to act on**, each with a one-line reason, written on its own line with
  exactly those labels.
- Every finding appears in the **Audit trail** table with all six checks, CK-01 to
  CK-06, each with exactly one result: **FIRES**, **CLEAR** or **NOT RUN**. A missing
  check is not a pass.
- Every FIRES and every NOT RUN is explained somewhere a reader can find it: FIRES in
  the finding's "What's wrong" list, NOT RUN in "What we couldn't check".
- Plain words first, IDs second. Write the problem as you'd say it to a product
  manager, then put the check or pitfall ID and the declared item in brackets at the
  end. Don't use check names as sentences.
- Never soften a WEAK or UNCERTAIN verdict, and never call an honest hedge a flaw.

Length budget, as a guide: the bottom line is 3 to 5 sentences; a finding that holds
up takes about 5 lines; a finding that fails takes about 12 lines plus its quote. A
readout of 9 findings should fit in roughly 150 lines. If you're well past that,
you're repeating the audit trail in prose.

```markdown
# QA readout: [name of the synthesis or study]

## Bottom line

[3 to 5 sentences, no check IDs. What the team can act on now, what it can't yet
and why, and the single most useful next step. If there's a recommendation under
review, say whether it follows from the findings that hold up.]

| Finding | Safe to act on | Why, in plain words |
|---|---|---|
| [F1 short label] | [Yes or Not yet] | [one line, 15 words or fewer] |

[Skip this table when only one finding is under review.]

## What was declared

- **Belief register:** [Declared (IDs) / None declared / Incomplete: what's missing]
- **Study questions:** [Declared (IDs) / None declared / Incomplete: what's missing]
- **Study limits:** [each `cannot_claim`, quoted / None declared / Incomplete: what's missing]

[List exactly what the user declared. Never add to it, reword it or fill a gap.]

**What we couldn't check:** [each check reported NOT RUN, the findings it applies to,
and the missing input that stopped it, e.g. "Drift (CK-06), all findings: no study
questions were declared." Or "Nothing: every check had what it needed."]

## Findings that need work

[One block per finding where Safe to act on is Not yet because something is wrong
with the claim or a check didn't run. Most important first.]

### [F1]. [short label]

> [the finding under review, verbatim and unedited]

**Evidence strength:** [STRONG, UNCERTAIN or WEAK] — [one sentence, a position, not a hedge]
**Claim matches its evidence:** [Yes or No] — [one line]
**Safe to act on:** [Not yet] — [one reason]

**What's wrong** (most important first; one line each, at most four):
- [The problem in plain words.] "[quoted triggering text]" [(CK-0n, conflicts with B-0n / Q-0n / the limit "cannot_claim…")]
- [...] [(P-0n)]

**Best alternative explanation:** [the strongest rival reading of the same evidence,
in one sentence]
**What would settle it:** [the one piece of evidence that would move the verdict]

## Findings that hold up

[One block per finding that is either safe to act on, or honestly stated on thin
evidence. Say why it holds; don't list the checks it passed.]

### [F6]. [short label]

> [the finding under review, verbatim and unedited]

**Evidence strength:** [STRONG, UNCERTAIN or WEAK] — [one sentence]
**Claim matches its evidence:** Yes — [one line]
**Safe to act on:** [Yes or Not yet] — [one reason; for an honest hedge on thin
evidence, say it is honest and what it would take to act]
**Strongest challenge, and why it doesn't hold:** [one sentence. If a careful pass
found nothing, say why the evidence is unusually clean.]

## Audit trail

| Finding | Checks | Pitfalls triggered |
|---|---|---|
| [F1] | CK-01 [result] · CK-02 [result] · CK-03 [result] · CK-04 [result] · CK-05 [result] · CK-06 [result] | [P-IDs, or "none"] |
```

## How to decide "Safe to act on"

| Evidence strength | Claim matches its evidence | Any check fired or not run | Safe to act on |
|---|---|---|---|
| STRONG | Yes | None | **Yes** — [reason] |
| WEAK or UNCERTAIN | Yes | — | **Not yet** — the claim is honest, but the evidence is thin. |
| Any | No | — | **Not yet** — the claim says more than its evidence: [reason] |
| Any | — | Any NOT RUN | **Not yet** — [missing input] wasn't declared, so [check] couldn't run. |

A check that didn't run can't support "Yes". Name the missing input in the reason.
A NOT RUN finding goes under "Findings that need work", even if nothing fired.

A claim labelled as a hypothesis is never "Yes": it isn't a finding yet. Say "Not
yet", and let the reason say it's ready to be tested. It goes under "Findings that
hold up" if it is honestly stated.

"Claim matches its evidence" is No whenever CK-01 to CK-05 fires, or P-01, P-04,
P-05, P-06, P-07 or P-08 is triggered: each describes a claim saying more than its
evidence. P-02 and P-03 are about process; "Yes" is still possible with one of them
triggered, but the reason must say why it doesn't weaken the decision.

## Writing the plain-words lines

Say what's wrong with the claim, not which rule it broke. Some examples:

| Instead of | Write |
|---|---|
| "CK-05 FIRES: scope inflation." | "Two interviewees become 'most customers'. 'Most customers abandon it' (CK-05)" |
| "CK-01(b) fires on attributed opinion." | "Leadership's view stands in for evidence. 'Leadership confirmed this' (CK-01)" |
| "P-04 Volume Mistaken for Strength." | "Counts tickets, but most are people asking how to turn it on, not complaints (P-04)" |
| "CK-02 FIRES vs limit 1." | "The study didn't talk to anyone under 25. 'Gen Z customers want…' (CK-02, limit: how customers under 25 feel about Round-ups)" |
