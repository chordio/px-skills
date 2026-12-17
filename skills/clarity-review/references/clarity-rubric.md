# Clarity rubric (review procedure)

What `clarity-review` needs beyond the shared standards. The definitions of
clear writing (the given-new contract, one role per passage, banned forms and
the rest) live in `~/.px-skills/shared/writing/standards.md`, where the
`writing` skill uses them for authoring too. This file holds only what is
specific to reviewing: reveal levels, the probe protocol, the dek audit,
defect classes and severity. Don't restate a standard here. Link to it.

## Reveal levels

A reference resolves only if it resolves **at the level where it appears**,
because readers arrive at different depths.

- **L0**: title + dek/excerpt (or, with no frontmatter, the H1 and
  standfirst, else the first paragraph). The link-preview and social reader.
  *Most readers never leave L0.* A term the full piece explains well but that
  appears unexplained in the dek is still a defect.
- **L1**: + the intro (to the first `##`, or the first `---` break). The
  reader who started.
- **L2**: + the full body. The committed reader. The thread question runs
  here.

Weight defects by the level where they occur: an L0 defect costs the most
readers.

## Entity-probe protocol

1. **Collect** what must stand alone: definite references with a distant or
   absent antecedent; coined or technical terms; evaluative adjectives that
   imply a quality the piece may not develop (`good benchmarks`); pronouns
   with distant antecedents; the dek's central claim. (The script lists rough
   candidates. Curate them.)
2. **Locate** each entity's earliest **appearance** level.
3. **Probe** with the blind panel at that level: several readers, mixed
   tiers, biased to `NOT ESTABLISHED`.
4. **Score** by consensus: most readers `NOT ESTABLISHED` at the appearance
   level = confirmed defect. Lone stumble = `watch`. Glosses that disagree
   across readers = defect (the text supports several readings).

## Thread protocol (L2)

1. Split the body into passages at `##` headings or `---` breaks. If a
   section is long, split at the paragraph where the subject changes.
2. Each L2 reader names, for every passage, what it is doing in a few words,
   and quotes the point where they lost track of what a passage was for or
   how it connected to the one before.
3. **Score:** most readers lose the thread at the same transition, give the
   same passage incompatible roles, or describe one passage as both real and
   imagined = confirmed `unclear-role`. Readers rarely quote a jump they
   followed charitably, so the role labels are the stronger signal. In the
   first calibration run, no blind reader quoted the transition a human
   reader stopped at, but all of them labeled the opening passage
   "real, then imagined". Compare
   with your informed role map to name the cause (no transition, unlabeled
   hypothetical, owner change, unnamed return to a scene, claim too late).

## Dek / title audit (informed pass)

The dek and headline are the most read and least supported text in the
piece. Check them against the "Headlines, deks and headings" form:

- **D-1 Contribution.** Does the dek state what the piece *does for the
  reader*, in language the body delivers? "Here's the map" fails: map of
  what?
- **D-2 Earned claims.** For every adjective and claim, does the body argue
  that property? An unearned adjective introduces a quality the piece never
  discusses and dilutes the promise.
- **D-3 Standalone parse.** Reading only the dek, is anything referenced
  that a zero-context reader can't identify?

## Defect classes (locked vocabulary)

Classify each finding and cite the standard it breaks. Don't invent classes;
use `other` + explanation if nothing fits.

| Class | Standard | What it is | Example |
|---|---|---|---|
| `banned-form` | Form: headings | a sentence shape on the banned list | "What measurement is worth." as a standalone sentence or heading |
| `unestablished-referent` | Principle 4 | a definite reference or term used before it's introduced, or only implied | "the two threads" when two were never named |
| `resolves-too-late` | Principles 1, 4 | resolves, but below its appearance level | a coined term defined in §3 but first used in the dek |
| `unearned-claim` | Form: headings, D-2 | an adjective or claim the body never develops | "good benchmarks" in a coverage piece |
| `unmotivated-move` | Principles 5, 8 | a step, instruction or method with no reason or frame the reader can follow | "read only your own messages" (why?) |
| `ambiguous-referent` | Principles 4, 6 | resolvable to more than one thing, or the actor is missing; readers' glosses diverge | "explaining what you assumed" (to whom?) |
| `unclear-role` | Principles 2, 3 | readers can't tell what a passage is for, or lose the thread where it changes role, example or owner without a signal | a scene the piece left three passages ago returns under a new premise |
| `contribution-unclear` | Principle 1 | reader can't state what the piece is or does from L0 or L1 | dek that lists topics but no thesis |
| `other` | any | anything real that doesn't fit | + explanation |

Clean-band issues (idiom, locale, AI tells) aren't clarity defects. List
them under "Outside this gate" unless an explicit publication standard was
supplied, in which case classify them as `other` and cite the standard.

## Severity

- `blocker`: an L0 or L1 defect, a confirmed `unclear-role` that makes
  readers stop, or a body defect on the central claim. Fix before any human
  read.
- `fix`: a real defect deeper in the body. Fix before publishing.
- `watch`: a lone-reader stumble, a minor L2 ambiguity, or a principle
  violation no reader tripped on. Author's judgment.

## What this gate does NOT check

AI tells and surface style (humanizer and the house rules), factual accuracy
(a separate fact-check), whether imagined material is presented as firsthand
(only the author knows, see principle 11), and the strength of the idea or
the best choice of structure (`writing` Plan mode). A piece can pass clarity
and still be boring, wrong or badly argued. Clarity is necessary, not
sufficient.
