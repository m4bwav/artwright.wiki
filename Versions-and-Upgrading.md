What each version of artwright changed, which changes reach a caller of `aw.py` or a reader of `verdict.json`, and
what to do when moving to 0.3.0. The reasons for every change are in the
[CHANGELOG](https://github.com/m4bwav/artwright/blob/main/CHANGELOG.md).

## The versions

| Version | On `main` | Tagged | What it brought |
|---|---|---|---|
| 0.3.0 | 2026-10-22 (`7e71b28`) | yes, `v0.3.0` on 2026-10-23, the first tag ([release](https://github.com/m4bwav/artwright/releases/tag/v0.3.0)) | rubric 2, `rank` cycles, the winner check, the cache sampling key, the side shown first on labels; new craft and AI-look rows in the knowledge files |
| 0.2.0 | 2026-10-22 (`5b5213f`) | no, ships inside 0.3.0 | `light`, `gamut`, `accents`, `depth` and `comp` in a new `aw_measure.py`; new `stats` fields; seven new `degrade` kinds |
| 0.1.1 | 2026-10-22 (`8ee7740`) | no, ships inside 0.3.0 | a tie in both orders resolves as a tie; exit codes stated in the README; paid-tier eval fixes to the skill descriptions |
| 0.1.0 | 2026-10-21 (`08b7e56`) | no | the four skills and `aw.py` |

Only 0.3.0 exists as a tag or a release, so anyone who installed earlier did so from the repository's default
branch at some commit. `python aw.py --version` says which version you have: 0.1.0 printed `0.1.0`, and 0.3.0 prints
`0.3.0`. The manifest moved to 0.1.1 only at `8ee7740`, after some 0.1.1 fixes (the tie fix among them) were
already on `main`, so a copy that says 0.1.0 may or may not have them.

## How to upgrade

- In Claude Code, update the `artwright` marketplace and plugin from the `/plugin` menu, or remove them and
  install again with the two commands on [Getting started](Getting-Started#install-in-claude-code). Not run for this
  wiki.
- With copied skill folders, replace all four folders under your agent's skills folder with the ones from a fresh
  clone or from `artwright-0.3.0.zip` on the release page. Replace them together: the siblings run the hub's
  script, and from 0.2.0 that script is two files.
- **Your private record** (`ARTWRIGHT_HOME`, default `~/.artwright`) needs no change. Its files keep their format;
  only new cache rows and labels carry extra fields.

## From 0.1.0 or 0.1.1

These were found by running the same script against 0.1.0 (commit `997f5b9`) and 0.3.0 and comparing every
section of the two outputs. Everything not listed printed the same.

**`aw_measure.py` must sit beside `aw.py`.** A setup that copied `aw.py` alone now fails on every command
([Errors and edge cases](Errors-and-Edge-Cases#awpy-without-aw_measurepy)).

**Five new commands**, listed by `python aw.py` with no command: `accents`, `comp`, `depth`, `gamut` and `light`
([Light, colour and composition](Light-Colour-and-Composition)).

**`stats` gained fields and lost none.** `value` gained `middle_share`, `bimodality`, `clip_black`, `clip_white`,
`highlight_tint` and a `note`; `temperature` gained `b_mean`, `b_sd` and a `note`; there is a new `chroma_cells`
object. Every field 0.1.0 printed has the same value for the same image ([Commands](Commands#stats)).

**`rank` output gained three keys**, `cycles`, `cycle_count` and `top_in_cycle`, and its `note` is longer. A row
inside a three-way loop now gets `close_to_next: true` even when its strength is well ahead
([How images are judged](How-Images-Are-Judged#cycles)). Code that reads `ranking`, `games` and `abstained` keeps
working.

**The cache's default rubric version is 2.** The key holds the rubric version, so every `cache get` without
`--rubric-version` now misses rows stored by 0.1.0 to 0.2.0, and the judge judges those images again. The key
0.1.0 built for the same call:

```text
f152d4d30a807dc9d6b4ed2fe8ad398d2fe16c7e8db4e96c0c3b45505beb5307|artwright-judge|1|claude-opus-5-5|1
```

and the one 0.3.0 builds:

```text
f152d4d30a807dc9d6b4ed2fe8ad398d2fe16c7e8db4e96c0c3b45505beb5307|artwright-judge|2|claude-opus-5-5|1
```

The old rows stay in `verdicts.jsonl` and `--rubric-version 1` still finds them ([Commands](Commands#cache)), but
they were judged under the old rubric. New rows also carry `temperature` and `seed` fields, `null` when not given,
and `cache stats` lists each rubric version it has seen (`"artwright-judge@1"`, `"artwright-judge@2"`).

**`verdict init` writes rubric version 2** into a new `verdict.json`
(`{'id': 'artwright-judge', 'version': '2'}`). The contract version itself stays `"1"`: no field was removed or
renamed ([Verdict contract](Verdict-Contract#fields)).

**`cache agreement` gained** `labels_with_order` and `labels_first_shown_share`, and `cache label` takes
`--shown-first a|b` ([How images are judged](How-Images-Are-Judged#calibration-numbers)).

**`degrade --kind` accepts seven more kinds**, so the usage text for a bad `--kind` lists fourteen
([Commands](Commands#degrade)).

## A tie in both orders

Fixed in 0.1.1. In 0.1.0, a pair whose two orders were both recorded as `tie` resolved as `decided` with no
winner, and `rank` counted it as a win for the second file. Recording the same two ties
(`compare record 7313d500b577 1 tie`, then `2 tie`), 0.1.0's second record printed:

```text
{
 "pair": "7313d500b577",
 "resolved": {
  "status": "decided",
  "winner": null,
  "flipped": false
 },
 "ok": true
}
```

and 0.3.0's prints:

```text
{
 "pair": "7313d500b577",
 "resolved": {
  "status": "tie",
  "winner": null,
  "flipped": false
 },
 "ok": true
}
```

`rank` then gives both files `"ties": 1`, equal strengths, `close_to_next: true` on the first row, and lists the
pair under `abstained` with `"reason": "tie"`. If you have work folders ranked by 0.1.0 that contain a pair tied in
both orders, run `rank` on them again; nothing needs re-judging, because the records themselves did not change.

## From 0.2.0

Everything in the 0.3.0 row above applies. The rubric version moved to 2, so the cache misses described under
0.1.0 apply to rows stored by 0.2.0 too. `rank` reports cycles. `--temperature` and `--seed` join the cache key
only when given, so a call without them still finds rows stored without them. `cache label` takes
`--shown-first`. The judge skill now checks the batch winner against the brief before reporting it. The curator
skill shows a person's calibration pairs in a random order and records which side came first.

## Skill and knowledge changes

These change what the skills say rather than what `aw.py` prints, so no output above shows them:

- 0.3.0: the hub's craft notes gained sections on light logic and on atmosphere and distance, and a rewritten
  composition section. Its eye-path row now says where a viewer looks first; it used to say that lines carry the
  eye. The judge's AI-look list gained rows 17 to 29, each naming the `comp`, `light` or `depth` flag that points
  at it. Rubric 2 is on [How images are judged](How-Images-Are-Judged#the-rubric).
- 0.2.0: the hub's description names "an image's light, composition or main colours", and the hub runs the
  measures before answering such questions.
- 0.1.1: the hub answers "is this AI-made" by opening with what pixels cannot tell; the judge's description names
  prompt rewrites into a style or artist.
