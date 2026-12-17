# Shared writing standards

These standards describe writing that works for its reader. They are not a
checklist of features every piece must have. Apply the principles and forms
that fit the piece in front of you.

Writing and reviewing use the same standards. The task decides how to apply
them. Take one principle: **every reference resolves where it appears.**

| Mode | How the agent applies it |
| --- | --- |
| Plan | Order the outline so each idea is introduced before anything depends on it. |
| Draft | Introduce each term or scene before referring back to it. |
| Edit | After every cut, check that each "this", "it" and "the" still points at one thing on the page. |
| Revise | When a reader asks "which two?", fix that sentence and look for every other implied reference in the piece. |
| Review | A blind reader probes each definite reference at the point where it appears. Report it as a defect when most readers can't resolve it. |

If authoring and review had separate checklists, they would become two
competing definitions of good writing. Keep each principle with its reason,
an example and its exceptions, in this one place.

Companion files:

- [checks.yml](./checks.yml): the checks themselves. An author uses them as
  acceptance criteria, and a reviewer uses them as probes.
- [cases.yml](./cases.yml): routing and regression cases for both modes.
- [humanizer-house-rules.md](./humanizer-house-rules.md): the clean band
  (AI tells, punctuation, intensifiers), layered on the humanizer peer.

## Three layers

| Layer | Question | Where it lives |
| --- | --- | --- |
| 1. Universal principles | What makes writing clear to any reader? | This file |
| 2. Forms | What matters for this kind of piece? | This file |
| 3. Publication standards | What has this publication decided, and why? | The project: its style guide, editorial plan, brief and accepted decisions |

Layer 3 belongs to the project, not to this repository. Keep a
publication's locale, terms, voice and accepted exceptions in its own style
guide, and keep unpublished drafts and reader names out of these shared
files.

### Finding publication standards

Before planning, drafting or reviewing, look for:

- a brief naming the reader, the decision they face and the argument
- a style guide or editorial plan, with locale, voice, terms and banned words
- accepted decisions from earlier rounds (status notes, feedback logs)
- approved earlier pieces in the same series

If there's no brief, ask who the reader is and what the piece should change
for them. Don't guess at a thesis.

### Precedence

1. An accepted publication decision
2. The house rules
3. Form patterns
4. Universal principles

A model writer is evidence of what works, not a standard. Imitate the
structure of a model piece, not its idiom. A reader's comment is evidence,
not policy. Fix the defect it reveals. A word preference becomes a rule only
when the publication's owner accepts it. When two binding standards conflict,
flag the conflict. Don't silently pick one.

## Layer 1: universal principles

1. **Name the reader and state the claim early.** Write for one reader
   facing one decision. Put the claim where a reader who stops early still
   gets it: in the headline and dek of a short piece, and within the first
   quarter of a long one. *Example:* an essay arguing that support teams should
   own onboarding copy says so before its second illustration, not halfway
   through. *Exception:* a narrative opening can hold the claim
   back, provided the scenario is short and the reader can tell it's setup.

2. **Give each passage one role the reader can name.** Each passage does one
   job: set a scene, give evidence, make a claim, recommend an action, or
   define a term. Finish a scenario before you analyze it. Label imagined
   material once, at the start, and don't change who it belongs to halfway
   through ("the checkout I built" doesn't become "suppose you'd built a checkout"). If you go back
   to an earlier scene, name it, so the reader knows it's the same example
   and why it's back. *Test:* list each passage and its role. A passage with
   no role, or two neighboring passages that change role with no transition,
   will lose the reader. *Exception:* a closing callback to the opening scene
   is a return the reader expects.

3. **Let one example do the work.** One continuous example is easier to
   follow than several partial ones, because each new example asks the
   reader to set up a new context. Cut an example that appears once and
   carries no part of the argument. *Example:* if the scenario is a team
   migrating its billing system, the problems it runs into belong to that
   migration, not to an unrelated signup form.

4. **Make every reference resolve where it appears.** A definite noun
   phrase, a pronoun or a coined term promises that its referent is already
   on the page (the given-new contract: Williams, *Style*; Gopen and Swan,
   *The Science of Scientific Writing*). Don't refer back to something that
   was only implied. "The two threads" fails if two threads were never
   named. Readers arrive at different depths, so a term in the
   headline or dek has to resolve there, not three sections later.

5. **Give reasons and frames.** Every instruction to the reader ("try",
   "imagine", "read back") comes with its reason in the same or the next
   sentence. Name the pattern before a list of examples ("you'll find things
   like…"), so the reader knows what the examples are examples of.

6. **Keep the actor in the sentence.** In a sentence that carries the
   argument, name who does what, even if it repeats an earlier sentence.
   "Most of the meeting goes to explaining what you assumed" reads
   as a remark about meetings in general. "Most of the meeting goes to
   explaining to the vendor what you assumed" carries the argument.

7. **Drop the example's incidental details when you generalize.** When a
   sentence moves from the example to the general claim, remove what was
   true only of the example. "Especially when they're wrong at breakfast"
   depends on the reader remembering that the example app sends its digest
   at breakfast. "Every time you use it" doesn't.

8. **State a judgment directly, not as a figure of speech.** When a sentence
   says how to evaluate something, describe the evaluation. "Walk the shopper
   all the way home" compresses a method into a metaphor the reader has to
   decode. "Check whether a shopper who finds the order can get from there
   to tracking the delivery" says it.

9. **Use specific verbs and plain idiom.** Replace a generic verb (*did*,
   *made*, *handled*, *dealt with*) with the action when one exists,
   especially in the sentence that introduces an example. Avoid
   conversational idioms and stock figures of speech ("a good deal of",
   "left to its own devices", "drive you crazy"). When a reader flags one
   instance, treat the whole class: find and fix the others.

10. **Use one locale and check it systematically.** Use the publication's
    spelling and usage throughout. Readers notice a different spelling
    (*colour*, *organise*) as a typo, not a style. Check with a search,
    not by eye.

11. **Match each claim to its evidence.** Keep what you observed separate
    from what you advise and what you imagined. Don't present an imagined
    experience as firsthand. A labeled hypothetical is honest. An
    unlabeled one borrows credibility it hasn't earned.

## Layer 2: forms

### Perspective essay built around a scenario

- Tell the scenario first, in one block, in order. Then draw the takeaway
  from it, make the claim, give the real evidence together, and finish with
  the recommendation.
- Mark the change from imagined to real once ("I got a glimpse of this
  when…"). Keep real evidence out of the scenario and imagined material out
  of the evidence.
- A product's internal taxonomy (review categories, feature lists) can check
  that the essay covers the ground. Don't put it in the copy. To a reader it
  looks like a product pitch inside the argument.

### Headlines, deks and headings

These are the most read and least supported text in a piece. Many readers
see nothing else.

- The dek states what the piece does for the reader, in words the body
  delivers.
- Every adjective and claim in the headline or dek is argued in the body.
  An unearned adjective ("good benchmarks" in a piece about coverage)
  introduces a quality the piece never discusses.
- **Banned form: free-standing interrogative fragments.** A clause opening
  with *what, where, when, how, why, who, which* or *whose*, punctuated as
  a declarative sentence ("What measurement is worth." "Where the model
  fits."). The reader starts parsing a question and hits a period. State
  the content directly ("Measurement pays for itself when…"). Don't prepend
  "Here is". In a section heading the ban is absolute: no heading opens with
  an interrogative word, even as a complete sentence. A yes/no question
  opening with an auxiliary ("Can the model tell?") is allowed.

### Marketing copy

Headings and deks apply in full. For launch assets, use the
`marketing-review` skill where it's installed.

### Interface copy

Labels, buttons, errors, empty states and confirmations are read on screen,
next to the control and data they describe. They're part of the product
experience, so PX review judges them (`content_language`) with the code
and rendered state. Principles 6, 9 and 10 apply to a single string.
Principle 4 applies through the screen, not the text alone. **Don't send
interface copy to clarity-review's blind panel.** "Open" beside a file name
is clear on screen and meaningless on its own, so a blind reader would flag
nearly every label.

Whether the words match what the product does ("Queued" isn't "Sent")
also belongs to PX review, because it needs the code.

### Reference docs, specs and READMEs

Lead with what the reader can do with the document. Define terms before the
first section that depends on them. Use one name for one thing.

## Revising across rounds

- **Each round lists what it removes as well as what it adds.** Drafts that
  only accumulate requirements become jumpy. Several rounds of additions
  can leave a piece with a new example per round and a change of speaker
  every few paragraphs.
- **Log reader feedback before fixing it.** For each issue record the
  reader's words, where it was raised, the cause, the lesson and the
  resolution. Write the cause in terms of the principles above. The cause
  is what you fix. The reader's suggested wording is one possible fix.
- **Run an independent clarity review before each human read.** A reader's
  attention is costly. Don't spend it on defects a blind sub-agent can find.

## Evidence threshold by mode

- **Authoring:** a principle is enough reason to make a choice.
- **Reviewing:** breaking a principle isn't enough to establish a defect.
  A finding needs one of two things: most blind readers fail at that point,
  or the text breaks an explicit publication standard or banned form. A
  violation that only a heuristic flags, and no reader trips on, is `watch`.

Without this difference, a helpful authoring guide becomes a noisy reviewer.

## Learning from feedback

When reader feedback or review findings keep showing the same kind of
problem, change the guidance, not only the piece:

1. Log the issues and their causes in the piece's feedback file.
2. Propose a scoped rule with a reason, an example and the point where it
   stops applying.
3. The owner accepts, edits or rejects it. Repetition alone isn't approval.
4. Put an accepted rule in the right layer: here if it's universal or
   belongs to a form, or in the publication's style guide if it's specific
   to that publication.
5. Add a case to [cases.yml](./cases.yml) for both directions: the author
   applies the rule, and the reviewer catches a violation and stays quiet
   on a clean case.
