---
name: writing
version: 1.0.0
description: |
  Plan, draft, edit or revise prose for publication (essays, articles, posts,
  landing copy, specs, READMEs) using the shared writing standards, and route
  independent checks to clarity-review. Use when someone asks to outline,
  write, tighten, rewrite or address feedback on a piece meant for readers.
  Not for code comments, commit messages or chat replies.
license: MIT
compatibility: claude-code opencode
---

# Writing

One body of writing standards, applied in different modes. The task decides
the mode. The standards don't change.

Before any mode, read:

- `~/.px-skills/shared/writing/standards.md`: the
  three layers, precedence and evidence threshold
- `~/.px-skills/shared/writing/checks.yml`: the acceptance checks for
  every mode
- the publication's own standards: its brief, style guide, accepted decisions
  and status notes (see "Finding publication standards")

## Choose the mode

Pick the least invasive mode that meets the request.

| Request | Mode |
| --- | --- |
| "How should I structure…", "outline", no draft yet, or the structure itself is in question | **Plan** |
| "Write the draft", an agreed outline exists | **Draft** |
| "Tighten", "polish", "clean up", argument stays the same | **Edit** |
| "Address these comments", "fix the review findings", a reader got lost | **Revise** |
| "Is this clear?", "would a cold reader follow this?", before any human read | **Review**, via `clarity-review` |

Interface copy (labels, buttons, errors, empty states) isn't prose for this
skill. Write and review it with the product's PX skills (`px`, PX review),
which see the screen around it. Don't route it to `clarity-review`.

If a revise request shows that the structure is the problem (the reader
couldn't tell what passages were for, or the claim arrives too late), say
so and go back to Plan for the affected sections. Patching sentences won't
fix it.

## Plan

Don't write prose yet. Produce:

1. **Reader and decision.** One reader, the decision they face, and what the
   piece should change for them.
2. **Claim.** One sentence. Where it first appears.
3. **Out of scope.** What this piece is not trying to do. On a later round,
   also say what this round removes.
4. **Role map.** Each passage in order, its role (scene, evidence, claim,
   recommendation, definition) and what it establishes for later passages.
   Mark imagined material and who it belongs to.
5. **Examples.** Which example does the work, and why any others earn a place.

Check the map against the `opening` and `passage` checks. Agree it with the
author before drafting.

## Draft

Write from the agreed plan. Apply the Layer 1 principles and the form for
this kind of piece. Before handing off, run every check in `checks.yml` as
an acceptance criterion and fix what fails. Report which checks you ran and
which you couldn't (an unlabeled hypothetical can only be caught by the
author).

## Edit

Keep the argument and structure. Run the humanizer peer if it's installed,
with the house rules in
`~/.px-skills/shared/writing/humanizer-house-rules.md`.
Then read in order for given-new breaks, search for the locale and idiom
classes, and apply the house rules' regression check. List what changed. If
you find a structural problem, report it rather than restructuring.

## Revise

1. **Log first.** Next to the piece, write a feedback file with one entry per
   issue: the reader's words, where they were raised, the cause in terms of
   the standards, the lesson and the resolution. Record truncated or missing
   comments as open.
2. **Fix the cause, by class.** When a reader flags one instance, find the
   rest. Treat the reader's suggested wording as one possible fix.
3. **Separate defects from preferences.** Fix defects. For a preference,
   follow the publication standard. If there isn't one, apply it and record
   it as a decision for the owner. When the reader is wrong, say so and why.
4. **Account for the round.** In the piece's status note, list what was
   removed as well as what was added.
5. **Propose, don't impose.** Turn recurring lessons into proposed rules
   (reason, example, boundary, layer) under "Learning from feedback" in the
   standards. Don't edit the shared standards until the owner accepts.

## Review

Hand off to `clarity-review` in a fresh context. Pass the text and any
explicit publication standards only. Don't pass the brief, this
conversation, the author's rationale or a self-assessment, because the
reviewer's ignorance is what it measures with. For launch assets, also use
`marketing-review` where it's installed. Author checks are not an
independent review.

After the review, bring its findings back through Revise.
