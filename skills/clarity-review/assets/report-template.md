# Clarity review: <piece title or path>

- **Source:** `<path or "pasted draft">`
- **Reviewed by:** <agent / host>, <date YYYY-MM-DD>
- **Panel:** <e.g. "3× small/fast skimmers + 1× strong careful reader, per level"> · <`isolated` | `degraded (sequential)`>
- **Models:** <resolved ID per tier, e.g. "skimmer claude-haiku-5-5 ×3, strong claude-sonnet-5-5 ×1", or "unverified (alias: haiku)"> · <`pinned` for calibration and comparisons | `current` for routine review>
- **Standards:** shared writing standards <version or commit> · publication standards: <supplied file, or "none supplied">
- **Reviewer context:** <`text only` | `also saw: <what>`, panel verdicts take precedence>
- **Verdict:** <SHIP | FIX FIRST | REWORK OPENING> — <one line>

## Headline

<2–4 sentences: the confirmed L0 defects first (they cost the most readers), then
the most important deeper ones. If clean, say so plainly.>

## Per-entity resolution

| Entity | Appears @ | Resolves @ | Panel | Class | Note |
|---|---|---|---|---|---|
| `the map` | L0 | L2 | 4/5 NOT ESTABLISHED | `resolves-too-late` | readers can't tell map *of what* from the dek |
| `good benchmarks` | L0 | n/a | — | `unearned-claim` | body argues coverage, never quality |
| `<coined term>` | L1 | L1 | 5/5 RESOLVABLE | — | clean |

> `Panel` = agreement across the blind readers at the entity's appearance level.
> Majority `NOT ESTABLISHED` is a confirmed defect; a lone stumble is `watch`.

## "What is this about?" (panel, at L0 and L1)

- **L0 (dek only):** <range of reader answers — do they converge on the real thesis, or scatter?>
- **L1 (+intro):** <same>

> If readers can't state the contribution from L0/L1, that's a `contribution-unclear`
> blocker regardless of the entity table.

## Thread and role map (L2)

Informed role map, with the panel's reading where it differs.

| # | Passage opens | Role (informed) | Panel roles | Lost the thread here? |
|---|---|---|---|---|
| 1 | "Imagine your team…" | scene (imagined, labeled) | 4/4 imagined scene | 0/4 |
| 2 | "Back at the migration…" | scene returns, new premise | 2 evidence, 2 scene | 3/4 → `unclear-role` |

- **Claim first appears:** <passage # / % through the piece>, principle 1
- **Imagined material:** <labeled once at the start? same owner throughout?>

## Dek / title audit

- **D-1 contribution:** <pass/fail + why>
- **D-2 earned claims:** <list each adjective/claim → developed in body? y/n>
- **D-3 standalone parse:** <pass/fail + any unidentifiable reference>

## Given-new dangling referents (informed linear read of the body)

| Location (quote) | Dangling reference | Class | Severity |
|---|---|---|---|
| "…every result sounds like it competes with the last." | "the disagreement" never set up | `unmotivated-move` | blocker |

## Prioritized defects + suggested fixes

> Diagnosis only. Each fix is a proposal for the author, not an applied edit.
> Cite the standard each defect breaks (principle number or form).

1. **[blocker] `<class>` · <standard> — <entity/location>.** <what breaks> → *Suggested:* <fix>.
2. **[fix] …**
3. **[watch] …**

## Outside this gate

<Clean-band issues noticed in passing (idiom, locale, AI tells), for the
`writing` skill's Edit mode. Or "none noted".>

## Standards candidates

<A defect class that recurs, or a stumble no standard covers. Proposals only;
the owner decides. Otherwise "none this pass".>

- **Proposed rule:** <one sentence>
- **Reason:** <what readers tripped on, with the defect numbers above>
- **Example:** <before → after>
- **Stops applying when:** <boundary>
- **Layer:** <universal principle | form: … | publication style guide>
