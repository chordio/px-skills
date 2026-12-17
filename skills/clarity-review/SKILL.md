---
name: clarity-review
version: 2.0.0
description: |
  Verify that a piece reads clearly to someone who arrives with NO context, the
  curse-of-knowledge defect that de-slopping and structural passes both miss.
  The independent review mode of the shared writing standards
  (~/.px-skills/shared/writing/): the `writing` skill authors against the same
  standards, this skill checks the result. Slices a piece into reveal levels
  (headline and dek / + intro / full), then dispatches a panel of blind
  cold-reader sub-agents that get ONLY the text under test and answer strictly
  from it (default NOT ESTABLISHED). They probe each load-bearing entity for
  whether it resolves where it first appears, and at full length they say what
  each passage is for, which catches jumpy structure. Adds an informed given-new
  read, a role map and a dek/title audit. Diagnoses and classifies; it does not
  rewrite. Use BEFORE any human read or publication of an article, blog post,
  landing page or other prose, when an opening "reads clean but isn't landing",
  or to vet a headline/dek in isolation. Invoke with a file path or pasted
  draft. Run it after humanizer.
license: MIT
compatibility: claude-code opencode
---

# clarity-review

## Goal

Decide whether a piece is *clear*, not merely *clean*. Clean is a property of a
sentence in isolation (no AI tells, tight grammar, good cadence). Clear is
**relational**: each sentence follows from the one before, each passage has a
job the reader can name, and every definite reference (`the map`, `the gap`,
`the two threads`) and coined term points at something the reader already
holds *at the point it appears*.

The output is a diagnosis: a per-entity resolution table, a thread and role
map, a dek/title audit, and a prioritized defect list with suggested fixes.
It **classifies and routes; the author applies the fix**, through the
`writing` skill's Revise mode. No silent rewrites.

## Shared standards, independent judgment

This skill is the review mode of one body of writing standards:

- `~/.px-skills/shared/writing/standards.md`: the principles and forms that
  define clear writing, the precedence rules and the evidence threshold
- `~/.px-skills/shared/writing/checks.yml`: the checks, used here as probes
- [references/clarity-rubric.md](references/clarity-rubric.md): what's
  specific to review (reveal levels, the probe protocol, defect classes,
  severity)

The `writing` skill authors against the same standards. The author and the
reviewer share standards, never reasoning. Review only the text and any
**explicit** publication standards you're given (a style guide, a locale, a
glossary). If you're handed the author's brief, outline, rationale or
conversation, don't read it. If you already hold that context, say so in the
report header and rely on the blind panel's verdicts over your own.

**Evidence threshold.** Breaking a principle isn't a defect by itself. A
finding needs one of two things: most blind readers fail at that point, or
the text breaks an explicit publication standard or a banned form. A
principle violation that no reader trips on is `watch`.

## The clean / clear / architecture split

| Band | Property | Caught by | Misses |
|---|---|---|---|
| **Clean** | sentence in isolation: no AI tells, tight grammar | humanizer + house rules (`writing` Edit mode) | dangling referents, unmotivated logic |
| **Architecture** | the spine: claim, section order, each section earns its place | `writing` Plan mode | breaks *inside* a paragraph |
| **Clear** *(this skill)* | relational: each sentence follows; each passage has a nameable role; every reference resolves where it appears | a blind cold-reader panel + given-new read + role map | the strength of the idea |

The role map sits on the border with architecture. This skill doesn't judge
whether the structure is the best one. It detects when a reader can't tell
what a passage is for, which is a clarity failure whatever the structure.

**Clean is not clear.** "Here's the map" is clean and unclear: the referent
doesn't exist yet for a cold reader. The cleaner the prose, the harder this
gate is to run, because smooth sentences carry the reader past the gap. Run
clarity-review **after** humanizer, not instead of it.

## Why a blind panel (the curse of knowledge)

An editor who has read the piece can't un-know it. To that editor, `the map`
feels anchored even when the text never earned it, so clarity can't be
audited from the inside. The reliable instrument is a reader with no context.
This skill spawns **fresh sub-agents that see only the text under test**: no
surrounding context, no conversation, nothing but the slice. Ignorance is the
instrument.

## When to use

- Before any human read of a draft, so the reader's attention goes to what
  only a human can judge.
- Before publishing an article, blog post, landing page or other prose.
- In PR review of a writing change: run it on the piece in the diff.
- When a draft is clean but the opening "isn't landing", or a reader called
  it jumpy.
- To vet a headline or dek in isolation.

Don't use it on interface copy (labels, buttons, errors, empty states).
That copy is read on screen, and a blind reader would flag nearly every
label. PX review judges it, files clarity findings on standalone prose
under Content & language, and maps severity `blocker` → `high` and `fix` →
`medium`. It never posts `watch` items.

## Inputs

| Input | What |
|---|---|
| The piece | A markdown path or pasted draft text |
| Shared standards | `~/.px-skills/shared/writing/standards.md` and `checks.yml` |
| Publication standards | Only if supplied and explicit: style guide, locale, glossary |
| The rubric | [references/clarity-rubric.md](references/clarity-rubric.md) |
| Reader prompt | [assets/cold-reader-prompt.md](assets/cold-reader-prompt.md), the exact blind-reader instruction |
| Report shape | [assets/report-template.md](assets/report-template.md) |

## Process

1. **Slice the piece into reveal levels:**

   ```bash
   python3 ~/.claude/skills/clarity-review/scripts/build-clarity-payload.py \
     --file path/to/piece.md
   ```

   (or pipe a draft: `cat draft.md | python3 …/build-clarity-payload.py --stdin`.)
   It splits frontmatter from body and emits JSON with three slices: **L0**
   (title + dek/excerpt, what most readers ever see), **L1** (+ the intro,
   through the first `##`), **L2** (full), plus a heuristic list of
   `candidate_entities`. Pure stdlib, prints to stdout, writes nothing. If the
   piece has no `title`/`dek` frontmatter, L0 is empty: treat the H1 and
   italic standfirst, or the first paragraph, as L0. If the piece uses `---`
   breaks instead of `##` headings, treat everything before the first break
   as L1.

2. **Curate the entity list.** The script's candidates are noisy. Keep what
   *must* be understood where it appears: definite references with a distant
   or absent antecedent, coined or technical terms, evaluative adjectives that
   imply a quality the piece may not develop (`good benchmarks`), and the
   dek's central claim. For each, record the earliest reveal level where it
   **appears**.

3. **Dispatch the blind cold-reader panel.** For each reveal level (start with
   L0, the highest-leverage), spawn several fresh sub-agents using
   [assets/cold-reader-prompt.md](assets/cold-reader-prompt.md), passing
   **only** that slice's text and the curated entity list. At L2 the prompt
   also asks for the thread question. Each reader returns, per entity,
   `RESOLVABLE | NOT ESTABLISHED | PARTIAL` with a gloss of *what the text
   established*, a one-sentence "what is this about / what will it do for
   me", and at L2 a one-line role for each passage plus where they lost the
   thread.

4. **Run the informed passes yourself.** These complement the blind panel and
   don't replace it:
   - **Given-new linear read** of the body (principle 4): read top to bottom
     and flag every definite noun phrase or pronoun whose referent isn't yet
     on the page. Implied doesn't count.
   - **Role map** (principle 2): list each passage with one role (scene,
     evidence, claim, recommendation, definition). Flag passages with no
     role, changes of role with no transition, imagined material that isn't
     labeled or changes owner, and returns to an earlier scene that aren't
     named. Note where the central claim first appears (principle 1).
   - **Sentence probes:** run the `sentence` checks in `checks.yml` (reason,
     frame, actor, generalization, figure). These produce candidates. Only
     panel stumbles or explicit standards confirm them.
   - **Dek/title audit:** the rubric's D-1 to D-3.
   - **Banned-forms sweep:** the banned forms under "Headlines, deks and
     headings" in the standards. In a section heading the ban is absolute.

5. **Synthesize by consensus.** An entity that **most** of the panel marks
   `NOT ESTABLISHED` at the level where it appears is a confirmed defect. A
   lone stumble is `watch`. An entity whose resolution level is *later* than
   its appearance level is `resolves-too-late`. Glosses that disagree across
   readers are a defect. A role defect is confirmed when most L2 readers lose
   the thread at the same transition, or give the same passage different
   roles.

6. **Write the report** with [assets/report-template.md](assets/report-template.md).
   Every defect cites the principle or form it breaks and gets a suggested
   fix, framed as a proposal for the author.

7. **Surface the headline:** confirmed L0 defects first (they cost the most
   readers), then role defects (they make readers stop), then the rest.

8. **Propose standards changes.** If a defect class recurs, or nothing in the
   standards covers what readers tripped on, add a standards candidate to the
   report in the format under "Learning from feedback" in the standards. A
   candidate is a proposal. Don't edit the standards.

Clean-band issues you notice in passing (idiom, locale, AI tells) go in the
report's "Outside this gate" line for Edit mode. Don't classify them as
clarity defects unless an explicit publication standard was supplied.

## Cold-reader panel

The composition is what makes the panel catch defects:

- **Blind.** Each reader gets only the slice text and entity list. A fresh
  sub-agent starts with no context, so blindness is free. Just don't leak
  context into the prompt.
- **Literal, biased to NOT ESTABLISHED.** A capable model is *too good* at
  charitably reconstructing meaning from thin cues, which hides the defect.
  The prompt forces answers from the text only, with no inference or outside
  knowledge, and defaults to NOT ESTABLISHED when uncertain.
- **Several readers, mixed tiers.** Run several readers per level and look at
  agreement. Include **weaker, cheaper models**: a less capable reader
  stumbles roughly where a distracted human skimmer does, which is the
  failure you care about. The strongest model is the *worst* proxy for
  whether a real reader will get lost. Vary the sub-agent model where the
  host supports it (several small, fast readers plus one strong reader).
- **Record and pin models.** Model aliases (`haiku`, `sonnet`) move to new
  versions, and each new version reads implied references more charitably,
  so the same text can pass that failed last month. Record the resolved
  model ID of every reader in the report header. For routine reviews, the
  current small model is the right skimmer. For calibration, regression
  runs on `~/.px-skills/shared/writing/cases.yml`, or before/after
  comparisons of a draft, pin explicit model IDs (for example
  `claude-haiku-5-5` as the skimmer and `claude-sonnet-5-5` as the strong
  reader) and keep them identical across the runs you compare. If the host
  can't report the resolved ID, write `unverified (alias: haiku)`.
- **Reveal-leveled.** Probe each entity at the level where it first appears.
  Most readers never leave L0. A term that only resolves at L2 but appears in
  the dek is misplaced, however well the full piece explains it later.

*Upgrade path:* route the same panel through a multi-provider setup for
cross-model diversity, and wire it as an advisory PR gate on your
publications directory.

## Find / fix split

This skill **diagnoses**. It names defects, classifies them, cites the
standard and proposes fixes. The author applies them through the `writing`
skill's Revise mode, which logs each issue before fixing it. Never let a
clarity pass silently rewrite the piece.

## Cross-tool portability

- **No sub-agent primitive?** Run readers sequentially in one context, but
  between readers **fully drop the prior slice and re-read only the next**.
  Blindness is the point, so a reader must not carry what an earlier reader
  saw. Start each with "Forget everything prior; you are seeing this for the
  first time." This is weaker than true isolation. Note it in the report
  header as `panel: degraded (sequential)`.
- **Output format is the contract.** Keep the per-entity table columns as the
  template specifies so reports stay comparable across pieces.
