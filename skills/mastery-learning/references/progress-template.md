# Progress file format

One file per learning goal. Plain Markdown so the learner can read it too.
Keep the sections in this order; fill in the angle-bracketed parts.

```markdown
# Mastery map: <goal, in the learner's terms>

- Targets: `<tip-id>` [, `<tip-id>` …]  (one tip for a single-skill goal; a
  list for a goal made of several skills; mark a hub as `<id>` (hub))
- Scope: <cases and steps in, as you stated them; anything left out because
  the skill doesn't include it, and why>
- Started: <YYYY-MM-DD>
- Updated: <YYYY-MM-DD>

## Resume here

- Path: `<tip-id>` > `<child-id>` > `<current-id>`  (the last entry is where
  to resume)
- Next: <the exact next thing to do: "diagnostic for `<id>`", "stage 2 of
  `<id>`", "gate for `<id>` (not started)">
- Half-done: <anything interrupted; a gate in progress counts as not started;
  every `learning` node, with its stage>
- Re-check first: <recently mastered nodes to re-test if it's been a while,
  and every belief still `corrected`>

## Nodes

| id | can-do statement | status | evidence |
|----|------------------|--------|----------|
| `<id>` | <verb phrase> | <status> | <date: what happened> |

## Node details

For each node that has been expanded, diagnosed or taught:

### `<id>`
- Sample problems: <2–4, differing one feature at a time>
- Stages: 1. <vanilla case> 2. <one twist> 3. <harder twist or combination>
- Expansion: <done YYYY-MM-DD; candidates rejected and why, or "no
  prerequisites">
- Method chosen: <only if B can be done by alternative methods>

## Edges

| from | to | type | coverage | reason |
|------|----|------|----------|--------|
| `<A>` | `<B>` | component / familiarity | all / some / — | <step of B where A is executed, or the idea in B's explanation that needs A> |

## Items used

Every diagnostic, probe, practice and gate problem, added before the next
one is sent, so later items can be checked for freshness and a disputed item
can be re-examined. Keys, planned items and notes on likely errors all
belong here; the file is a working record for an honest learner, not
something to hide answers from.

| date | node | stage / use | signature | problem (short) | key | result |
|------|------|-------------|-----------|-----------------|-----|--------|
| <date> | `<id>` | diag / probe / s2 practice / gate 3 of 5 | <structure fields> | <short text> | <answer or required features> | <pass / miss: what went wrong> |

## Notes

- Error patterns (inferred from working, never said): <the wrong rule> —
  seen on <items>; hypothesis until a second discriminating item confirms it
- Wrong beliefs stated: "<their words>" — owner `<id>`; surfaced at `<id>`
  (<date>); status open / corrected <date> / cleared <date>; tested by
  <items where the belief gives a different answer>
- <edges removed or changed and why, what explanation worked>

## Learner's standing corrections

- <how the learner has asked to be tutored; re-read when resuming>
- <promises you made them, e.g. "say 'Solana transaction' or 'Squads
  transaction', never bare 'transaction'">
```

## Status values

| status | meaning |
|--------|---------|
| `unknown` | in the graph, not yet tested on its own. Correct parts of failed problems leave a node `unknown` (record them as evidence). |
| `not-mastered` | failed its own diagnostic; prerequisites being checked |
| `learning` | on the frontier and being taught, or failed its gate |
| `mastered` | passed its own diagnostic or its mastery gate |
| `implied` | credited because a node above it was passed cleanly; known, but the first to fall back if there's trouble |
| `conditional` | passed slowly, shakily or by multiple choice, credited by such a pass above it, or with evidence that only just nets positive; treated as known, re-test if it causes trouble. (A pass you have marking doubts about isn't a pass: settle it first.) |
| `familiar` | passed a familiarity check (for nodes needed only as familiarity) |
| `self-reported` | learner said they know it and declined a check, or reported an offline self-check; not known, and nothing above it can be mastered until it passes a check |
| `untestable-in-chat` | a performance chat can't observe (speaking, motor skills); taught with an offline self-check, never credited |

**Known** = `mastered`, `implied` or `conditional` (and `familiar`,
for a familiarity edge). The frontier is
the nodes not known whose prerequisites are all known; spacer and review items
come from known nodes.

## Conventions

- `id`s are short kebab-case slugs (`eval-sqrt-expr`) and never change once
  assigned, so evidence and edges stay valid across sessions.
- Edges are direct only. Every edge has a reason, and is recorded whatever
  its prerequisite's status.
- `coverage` is for component edges: `all` if every typical B problem executes
  A, `some` if only some do (say which in the reason). Familiarity edges use
  `—`.
- `evidence` is brief: `2026-10-08 diag: pass`, `2026-10-08 gate: 5/5`,
  `2026-10-08 diag: fail, dropped sign of b`, `2026-10-08 seen correct in
  diag of quad-formula (evidence only)`.

## Example

```markdown
# Mastery map: Solve quadratic equations with the quadratic formula

- Targets: `quad-formula`
- Scope: real and repeated roots; equations given in any arrangement. Left
  out: complex roots (the target is real solutions; "no real roots" is in
  scope).
- Started: 2026-10-08
- Updated: 2026-10-08

## Resume here

- Path: `quad-formula` > `eval-sqrt-expr`
- Next: stage 2 of `eval-sqrt-expr`
- Half-done: none
- Re-check first: `neg-arith` (fresh item squaring a negative, in a new
  setting)

## Nodes

| id | can-do statement | status | evidence |
|----|------------------|--------|----------|
| `quad-formula` | Solve ax² + bx + c = 0 with the quadratic formula | not-mastered | 2026-10-08 diag: fail, wrong discriminant |
| `std-form` | Rearrange a quadratic equation into ax² + bx + c = 0 | mastered | 2026-10-08 diag: pass |
| `move-terms` | Move terms across an equation by adding or subtracting on both sides | implied | via `std-form` |
| `eval-sqrt-expr` | Evaluate an expression containing a square root, e.g. (3 + √(9 + 16))/2 | learning | 2026-10-08 diag: fail; stage 1 passed |
| `neg-arith` | Add, subtract, multiply and square negative numbers | not-mastered | 2026-10-08 diag: pass; a stated belief the same day (Notes) counts against it: net zero; refuted, fresh item next |
| `order-of-ops` | Evaluate an expression using order of operations | unknown | 2026-10-08 seen correct in diag of `eval-sqrt-expr` (evidence only) |

## Node details

### `eval-sqrt-expr`
- Sample problems: (3 + √25)/2; (−1 + √(4 + 32))/4; (6 − √(49 − 13))/3
- Stages: 1. perfect square under the root 2. sum or difference under the
  root first 3. negative terms outside the root
- Expansion: done 2026-10-08; `order-of-ops` kept; "simplify surds" rejected
  (no sample problem needs it)

## Edges

| from | to | type | coverage | reason |
|------|----|------|----------|--------|
| `std-form` | `quad-formula` | component | some | needed when the equation isn't given in standard form |
| `eval-sqrt-expr` | `quad-formula` | component | all | final step evaluates (−b ± √(b² − 4ac))/2a when there are real solutions |
| `neg-arith` | `quad-formula` | component | all | computing −b and b² − 4ac with signed values |
| `move-terms` | `std-form` | component | all | every rearrangement moves terms across |
| `order-of-ops` | `eval-sqrt-expr` | component | all | evaluating under the root before dividing |

## Items used

| date | node | stage / use | signature | problem (short) | key | result |
|------|------|-------------|-----------|-----------------|-----|--------|
| 2026-10-08 | `quad-formula` | diag | b<0, c<0, irrational roots | 3x² = 2x + 4 | (1 ± √13)/3 | miss: b² = −4 |
| 2026-10-08 | `eval-sqrt-expr` | diag | sum under root, integer result | (−1 + √(4 + 32))/4 | 5/4 | miss: added outside root first |

## Notes

- Wrong beliefs stated: "b² is −9 when b is −3" — owner `neg-arith`
  (squaring a negative); surfaced at `quad-formula` (2026-10-08); status
  open (refuted 2026-10-08); tested by: none yet that it changes, so
  `neg-arith`'s re-close item squares a negative, and a later session re-checks it before
  it's `cleared`
- Not edges: factoring (never used when applying the formula), completing the
  square (derivation only).

## Learner's standing corrections

- "Just say Correct and move on."
```
