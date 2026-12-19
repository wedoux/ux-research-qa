# Quickstart

There's no app. You talk to Claude, and the skill does the rest. This page gives
you the prompts to copy, and the two records that make v2 work.

## 1. Install

See [Install](README.md#install). On claude.ai, upload the zip from the
[latest release](https://github.com/wedoux/ux-research-qa/releases/latest).

## 2. Start a fresh conversation

Don't run the check in the chat where the synthesis was written. A model checking
its own output is grading its own homework.

## 3. Gather what you'll paste

| What | Needed? | Why |
|---|---|---|
| The findings you want checked | Yes | This is what gets checked. |
| The evidence they cite (excerpts, reviews, survey rows, tickets), with IDs like INT-01 | Yes | Without it, every claim is untraceable. |
| A [belief register](templates/belief-register.md) | Optional | Lets the skill tell your participants' views apart from your own, or your boss's. |
| A [study record](templates/study-record.md) | Optional | Lets the skill hold findings to the questions you asked and the limits of your sample. |

Fill in the two records yourself, ideally before you look at the findings. The
skill won't write them for you. Without them it still runs, and tells you which
checks it couldn't run.

## 4. Copy a prompt

**Full check**

```
Use the ux-research-qa skill to check the findings below before we act on them.
Check every finding against the evidence, the belief register and the study record,
and end with whether each one is safe to act on.

[belief register]
[study record]
[evidence]
[findings]
```

**Quick check, no records**

```
Use the ux-research-qa skill to sanity-check these findings against the evidence.
I haven't filled in a belief register or study record, so tell me which checks
couldn't run.

[evidence]
[findings]
```

**One finding**

```
Use the ux-research-qa skill on finding [F3] only. Give me the full audit readout
for it, and tell me what evidence would change the verdict.
```

**After you've revised a finding**

```
I've rewritten [F1] below. Re-run the ux-research-qa check on the new version and
tell me what changed in the verdict.

[revised finding]
```

**Full audit**

The default readout is short and written for whoever makes the decision. For the
long per-check form:

```
Run the ux-research-qa skill and give me the full audit readout.
```

## 5. Read the readout

Start with the bottom line: it says what you can act on now, in plain words. Then
the findings that need work, each with what's wrong and what would settle it. For
each finding you get:

- **Evidence strength:** STRONG, UNCERTAIN or WEAK. This rates the evidence, not
  your writing.
- **Claim matches its evidence:** Yes or No. An honest claim on thin evidence is a
  Yes.
- **Checks CK-01 to CK-06:** FIRES, CLEAR or NOT RUN. NOT RUN means an input was
  missing, never that the check passed.
- **Safe to act on:** Yes or Not yet, with the reason.

Every check result sits in the audit trail at the end. Ask for the "full audit
readout" if you want the long per-check form.

## 6. See an example first

[`examples/round-ups/`](examples/round-ups/) has a complete input, the readout the
skill produced, and the traps that were planted in it.
