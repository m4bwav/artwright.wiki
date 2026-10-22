How artwright-judge turns model judgements into a ranking, what `aw.py` decides and what it leaves to the model,
and what the measured numbers mean. The skill does the looking; the script keeps the record and does the
arithmetic.

## Why two at a time, in both orders

The judge skill rests on findings in the repository's RESEARCH.md: models judging beauty are weak and swayed by
position. Swapping the order of two images flips up to 61% of verdicts, and moving from two candidates to four or
more hurts models about seven times as much as people. So the skill:

- shows one pair per call, and each pair twice, in fresh calls, once per order;
- labels the candidates 1 and 2 and never shows file names, the model, the seed, the user's guess or other votes;
- treats a split between the two orders as a tie for a person to see, never a coin toss;
- says when a pick is taste rather than craft (both images intact and skilled), names the taste axis, and never
  calls one image "objectively" better.

`aw.py compare prepare` makes the two order images (see [Commands](Commands#compare)); the model judges each; `aw.py
compare record` stores each pick.

## How a pair resolves

Each `compare record` appends one row to `matches.jsonl` and answers with the pair's state. The first record for
each order counts; later records for the same order are re-queries.

| Recorded | `status` | Notes |
|---|---|---|
| only one order so far | `waiting` | `need_order` says which order is missing |
| both orders picked the same image | `decided` | `winner` is `a` or `b`, the first or second file given to `prepare`; `flipped: false` |
| the orders picked different images | `tie` | `flipped: true`, `flag: "orders disagree: show a human"` |
| a split, then a re-query agreeing with one side | `decided` | `flipped: true`, `tiebreak: true`: the winner is the side the first re-query that is not a tie names |
| one order a pick, the other `tie` | `tie` | `flipped: false`; a re-query naming the picked side breaks it |
| both orders `tie` | `decided` with `winner: null` | a known issue: see [Errors and edge cases](Errors-and-Edge-Cases#a-tie-in-both-orders-counts-as-a-win) |

The orders disagreeing, run on `dusk.png` and `noon.png` in a work folder named `flip`:

```sh
python aw.py compare record 7313d500b577 1 1 --work flip
python aw.py compare record 7313d500b577 2 1 --work flip
```

The second record prints:

```text
{
 "pair": "7313d500b577",
 "resolved": {
  "status": "tie",
  "winner": null,
  "flipped": true,
  "flag": "orders disagree: show a human"
 },
 "ok": true
}
```

Order 1 showed `dusk.png` on the left and order 2 showed it on the right, so picking the left image both times is
the position bias the method is built to catch. The rubric allows a third run to break a tie only by agreeing
with one of the two earlier verdicts:

```sh
python aw.py compare record 7313d500b577 1 1 --work flip
```

prints:

```text
{
 "pair": "7313d500b577",
 "resolved": {
  "status": "decided",
  "winner": "a",
  "flipped": true,
  "tiebreak": true
 },
 "ok": true
}
```

## The ranking

`aw.py rank` fits a Bradley-Terry model over every resolved pair: a decided pair is a win and a loss, a tie is
half a win each. Each image also gets one virtual tie against an average player, which keeps an unbeaten image's
strength finite. Strengths are normalised so their geometric mean is 1.

The `flip` folder ranked after the re-query above:

```sh
python aw.py rank --work flip
```

prints:

```text
{
 "ranking": [
  {
   "rank": 1,
   "file": "dusk.png",
   "sha256": "01069b7b7057f04bb65c47b1bd01c995bcae247570c53c24e6b7dde6053350c0",
   "strength": 2.13,
   "wins": 1,
   "losses": 0,
   "ties": 0,
   "close_to_next": false
  },
  {
   "rank": 2,
   "file": "noon.png",
   "sha256": "1139a0a24d75eabd11ce68c29b4c1c62c69782d5046fd09d1f2d4028088a3834",
   "strength": 0.469,
   "wins": 0,
   "losses": 1,
   "ties": 0,
   "close_to_next": null
  }
 ],
 "games": 1,
 "abstained": [],
 "note": "close_to_next: strengths within 1.5x or never compared directly; do not claim an order there",
 "ok": true
}
```

Reading it:

- **`close_to_next`** is `true` when a row's strength is less than 1.5 times the next row's, or when the two never
  met directly; the order between those two is not established, and the skill says so. The last row has no next
  row, so it is `null`.
- **`abstained`** lists the pairs whose orders disagreed. A caller must not silently pick between them.
- **Equal strengths** (two images with the same record) come out in an order set by their SHA-256, which says
  nothing about the images.
- **A pair waiting for its second order** is left out of `games`, wins and losses.

A four-image round robin with one split pair is on the [Verdict contract](Verdict-Contract#a-batch-end-to-end)
page, where `rank --write` puts the ranking into `verdict.json`.

**Swiss rounds.** Above about 12 candidates the skill does not judge every pair. `rank --next N` suggests up to N
pairs down the current ranking whose two images have no resolved result yet, each image in at most one pair.

## Calibration numbers

`aw.py cache agreement` measures the judge rather than the images, from one or more work folders and the person's
labelled pairs (`cache label`, see [Commands](Commands#cache)). After the four-image batch on the
[Verdict contract](Verdict-Contract#a-batch-end-to-end) page and two labels:

```sh
python aw.py cache agreement batch/artwright
```

prints:

```text
{
 "pairs_both_orders": 6,
 "both_orders_agreement": 0.833,
 "target": 0.8,
 "labelled_pairs_judged": 2,
 "accuracy_vs_labels": 0.5,
 "requery_disagreement": null,
 "note": "recompute whenever the judge model changes; below 0.8 both-orders agreement, show ties to a human",
 "ok": true
}
```

| Field | Meaning |
|---|---|
| `both_orders_agreement` | share of pairs judged in both orders whose two first picks match. The target is 0.8; below it the skill says so in the verdict and leans on ties |
| `accuracy_vs_labels` | share of labelled pairs, among those judged, where the resolved verdict matches the person's pick (a tie must match a `tie` label) |
| `requery_disagreement` | share of re-queries of the same order that changed the pick: the noise floor. `null` with no re-queries |

Here one of the two labels was `b` on the pair the judge left as a tie, so accuracy is 0.5. Recompute whenever the
judge model changes.

## The cache

The judge never judges an unchanged file twice with the same rubric: `cache get` before, `cache put` after. The
key is the image's SHA-256, the rubric id and version, the judge model and the prompt version, so changing any of
them is a fresh judgement (examples on [Commands](Commands#cache)).

## What the numbers mean

`aw.py stats` describes; it never scores. Value, contrast, colourfulness, edges, symmetry, balance, a focal cell
and a fractal dimension are evidence the critique can cite with the command that made them. The JSON says it
itself: "descriptions, not a beauty score; thirds_distance is never a reason". The skills never give the golden
ratio as a reason, and the rule of thirds is a description, not a score.

No `aw.py` command says whether an image is AI-made, who made it or what it is worth, and the skills decline those
questions from pixels alone ([Skills](Skills#guards-every-skill)).

## What clean pixel art means

`aw.py pixel` passes an image as `clean_pixel_art` only when all of these hold, and lists each one that fails in
`problems`:

| Rule | Fails as |
|---|---|
| one integer scale with 100% lattice alignment | `off-grid pixels (lattice alignment N%)` |
| every block a single colour | `blocks not uniform (N%)` |
| no blend pixels (0.1% or less) | `transitional (blend) pixels N%` |
| colours within `--budget`; without a budget, at most 256 | `N colours over a budget of M`, or `N colours: not pixel art, or AI output never reduced to a palette` |
| binary alpha | `N semi-transparent pixels` |

The skill's rule of thumb: a raw AI "pixel art" image typically shows thousands of colours, a wandering block size
and about 2% alignment, and needs a grid fixer before any critique. The resampled test sprite on
[Commands](Commands#pixel) fails four of the five rules. Orphans, jaggies, outline colours and palette match are
reported but do not decide the pass; the critique weighs them.
