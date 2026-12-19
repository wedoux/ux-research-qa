# ux-research-qa

**A Claude Skill that red-teams AI-generated UX research before its conclusions reach
a roadmap.**

**New here?** Start with the [Quickstart](QUICKSTART.md): copy-paste prompts, the two
records to fill in, and a [worked example](examples/round-ups/) with its full readout.

## The failure this catches

Ask an LLM to synthesise user research and it will hand you a confident verdict, a
cited evidence list, and — if the finding touches a market or population outside the
data — a caveat like:

> *"This finding may not fully transfer to EU users."*

That sentence sounds like rigour. It isn't. In testing across **four frontier models**
run against the same evidence corpus, all four produced some version of that exact
hedge, and *none of them argued it* — no named difference between the populations, no
assessment of whether that difference actually matters, no statement of what evidence
would resolve the question. The caveat was decoration. The verdict underneath it was
unchanged, and a researcher skimming the output would read the hedge as due diligence
rather than what it actually was: an unexamined assumption wearing the costume of one.

That's the general shape of the problem this skill exists for. Not hallucination —
research synthesis tools are usually working from real evidence. The failure is
**unearned confidence**: a plausible-sounding conclusion that outruns what the
evidence in front of it actually supports, in ways that are individually easy to miss
and collectively expensive. A team that inherits a mis-framed finding doesn't get a
bad paragraph — it gets months spent on the wrong engineering workstream.

## What it does

This skill runs a QA pass on research synthesis — findings, personas, themes,
verdicts — rather than producing new research. Point it at a conclusion and the
evidence behind it, and it will:

1. **Trace provenance** — check every claim against the evidence, and flag anything
   asserted with no evidence behind it.
2. **Attempt falsification** — argue against each conclusion before accepting it,
   and name what evidence would actually overturn it.
3. **Screen for eight recurring reasoning pitfalls** — including the formulaic-hedge
   failure above, mistaking evidence volume for evidence strength, and treating a
   narrowed hypothesis as a solved problem. See
   [`references/pitfalls.md`](references/pitfalls.md).
4. **Produce a short, decision-first readout** — a plain-language bottom line, then
   STRONG / UNCERTAIN / WEAK per finding, detail only where a finding fails, and a
   one-line audit trail per finding. See [`templates/readout.md`](templates/readout.md).

It evaluates reasoning. It does not generate new insight, plan studies, or write
discussion guides — see [`SKILL.md`](SKILL.md) for the full workflow and scope.

## New in v2: checking against what you declared up front

Most synthesis errors aren't visible in the synthesis alone. A claim that "users want
dark mode" reads fine — until you know the only source was the founder, or that the
study never recruited the users the claim speaks for. v2 lets you declare that context
before the review, and audits the claims against it.

- **Two records you fill in yourself.** A
  [belief register](templates/belief-register.md) (what the team believed going in,
  how sure, and why) and a [study record](templates/study-record.md) (the decision the
  research informs, the questions it asked, and what its limits rule out). The skill
  offers these templates but never fills them in for you — it may ask questions that
  help.
- **Six checks, CK-01 to CK-06** ([`references/checks.md`](references/checks.md)):
  confidence borrowed from who said it; claims beyond the study's declared limits;
  findings about people treated as proven; product findings with no evidence about
  people behind them; scope or certainty inflation; and insights that answer no
  question the team asked.
- **Fail closed.** A check whose input you didn't declare is reported as NOT RUN,
  never as passed.
- **A readout built around one decision.** Each finding gets two separate judgments —
  how strong the evidence is, and whether the claim matches it (an honest hedge on
  thin evidence is good practice, not a flaw) — and ends on **Safe to act on: Yes /
  Not yet**, with the reason. A full per-check audit, grouped under four plain
  questions, is available on request.

The records are optional. Without them the skill still runs the v1 checks, and tells
you which v2 checks it couldn't run.

## New in v2.1: fewer false alarms, shorter readouts

- **P-07 (Trust Without Process) fires only when it's the real cause.** It now needs
  a verdict word (a rating, ranking, comparison or dismissal) with the reasoning
  missing, and steps aside when another check already explains the gap.
- **Stricter CK-03 and CK-06.** CK-03 needs validation language from the research
  itself ("validated", "proven"); "leadership confirmed" is borrowed conviction
  (CK-01). CK-06 judges a claim's subject as a whole, so a recommendation or a
  transfer claim doesn't fire drift on one clause.
- **A readout a non-researcher can read.** Bottom line first, detail only for
  findings that need work, and every check result kept in a one-line audit trail.
  The old long form is [`templates/readout-full.md`](templates/readout-full.md), for
  when you want a full audit.

## Before / after

**Before (typical AI-generated synthesis):**

> *Users report forecast inaccuracy as a top complaint. This finding may not fully
> transfer to EU markets. Recommend investing in forecast model accuracy to address
> the trust gap.*

**After this skill's QA pass:**

> **Evidence strength: UNCERTAIN.** The "inaccuracy" framing is not well-supported —
> one cited review (R03) explicitly defends forecast accuracy while describing the
> same underlying failure others attribute to inaccuracy, which suggests a data
> freshness or caching issue rather than a model problem (**P-01 Headline
> Generality**, **P-05 Counter-Evidence Filed, Not Faced** — R03 was listed as a
> counter-signal but never argued against). The EU-transfer caveat is unexamined: no
> structural difference between US and EU users is named, and none of the cited
> evidence includes EU users at all (**P-06 Formulaic Transfer Hedge**). The decision
> support overreaches — the evidence narrows where to look, it doesn't validate that
> forecast-model investment will fix anything (**P-08 Narrowing Sold as Resolving**).
> **What would change this verdict:** telemetry on cache-hit rates during the
> reported failure moments, and any EU-market evidence at all.

Same underlying data. Very different roadmap.

## Install

**Claude Code** — clone directly into your skills directory:

```bash
git clone https://github.com/wedoux/ux-research-qa.git ~/.claude/skills/ux-research-qa
```

(Use `.claude/skills/` inside a specific project instead of `~/.claude/skills/` to
scope it to that project only.)

**claude.ai** — download this repo as a zip and upload it under
`Settings > Features > Skills` (requires code execution enabled on your plan).

Once installed, just ask naturally — "can you sanity-check these findings?", "red-team
this research readout," "are these personas actually supported by the data?" — and
Claude will pull in the skill. You can also invoke `ux-research-qa` explicitly.

## The fuller system

This skill distills the reasoning discipline from
**[SprintZero](https://github.com/wedoux/sprintzero)** — a two-agent research-QA
application with live evidence retrieval, a structured evidence registry, and an
adversarial second agent that can block a verdict outright. This skill carries the
brain: the falsification discipline, the pitfalls taxonomy, the provenance rules.
SprintZero is the body: the infrastructure that runs this discipline continuously
against a growing evidence base, with a UI built around showing its work. If this
skill is useful for a single QA pass, SprintZero is the next step up for running this
process as part of an ongoing research practice.

## Credits

The belief register and study record were inspired by twig+fish research practice's
Phase 1 Alignment/NCredible Workshop. Meena Kothandaraman and Zarla Ludin crafted a
framework to help teams openly discuss and align on existing knowledge, knowledge
sources and confidence or belief in that knowledge prior to addressing a research
learning objective. More information on this framework can be found at
https://medium.com/twig-fish/ncredible-research-positioning-the-power-and-potential-of-research-using-a-reflection-and-5373adc371c0.

I learned the framework at the full-day workshop "Leveraging a Strategic Research
Framework", led by Meena Kothandaraman at
[UXLx, Lisbon, May 2023](https://www.ux-lx.com/2023/speakers/meena-kothandaraman.html#workshop).

The four readout questions draw on Guba (1981); see
[`references/principles.md`](references/principles.md).

## License

[MIT](LICENSE)
