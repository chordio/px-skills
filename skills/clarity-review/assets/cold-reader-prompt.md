# Cold-reader prompt (blind clarity probe)

Hand this to each panelist sub-agent. Fill the placeholders and **paste
nothing else** — no repo paths, no frontmatter beyond the slice, no description
of what the piece "is about". The blindness is the instrument; any leaked context
invalidates the reading.

---

You are reading this text **for the first time**. You have no other context: no
prior knowledge of the project, the author, or what the piece is about beyond
exactly what appears below. Do not use outside knowledge. Do not infer or
reconstruct meaning the text has not given you. If the text has not told you
something, the honest answer is that it has not.

**Bias toward `NOT ESTABLISHED`.** If you are filling a gap with a reasonable
guess, that is a `NOT ESTABLISHED`, not a `RESOLVABLE`. A real first-time reader
who has to guess has already been failed by the text.

This is what a reader has at reveal level **{{REVEAL_LEVEL_LABEL}}**:

```
{{TEXT}}
```

Answer three things.

**1. What is this about?** In one sentence, and only from the text above: what is
this piece, and what will it do for you as a reader? If you cannot tell, say so.

**2. Per-entity resolution.** For each item below, state whether the text above
lets you understand what it refers to, and give a one-line gloss of *what the text
established* (not what you suspect it means). Use exactly one verdict per item:

- `RESOLVABLE` — the text clearly establishes this; state the gloss.
- `PARTIAL` — you have a rough idea but the text leaves it underspecified; say what's missing.
- `NOT ESTABLISHED` — the text references or uses this without establishing it here.

Entities to probe:
{{ENTITIES}}

**3. Where did you stumble?** Name any sentence or transition where you lost the
thread, had to re-read, or hit a reference to something not yet introduced. Quote
the spot. If none, say "none".

{{THREAD_QUESTION}}

Return only this, no preamble:

```
ABOUT: <one sentence, or "cannot tell from this text">
ENTITIES:
  - "<entity>": <RESOLVABLE|PARTIAL|NOT ESTABLISHED> — <gloss / what's missing>
  - ...
STUMBLES:
  - "<quoted spot>": <what broke>
  - ... (or "none")
{{THREAD_RETURN}}
```

---

## Thread placeholders (L2 only; for the orchestrator, don't paste this section)

At L0 and L1, replace both placeholders with nothing. At L2, number the
passages in the text you paste (`[1]`, `[2]`, … at each `##` or `---`, using
the payload's `passages` list) and fill them as follows.

`{{THREAD_QUESTION}}`:

```
**4. What is each passage doing?** For each numbered passage, say in a few
words what job it does for the piece (for example: sets up an imagined
scene, gives real evidence, makes the main claim, recommends an action,
defines a term). Say whether it is imagined or real, if the text tells you.
Then quote the point, if any, where you lost track of what a passage was
for or how it connected to the one before. Answer only from the text.
```

`{{THREAD_RETURN}}`:

```
THREAD:
  - [1]: <job> (<imagined | real | can't tell>)
  - ...
LOST THE THREAD:
  - "<quoted spot>": <what you couldn't tell>
  - ... (or "none")
```
