# artwright

artwright is a plugin of four skills and one command-line script that give an AI agent an artist's eye. The agent
critiques art, names styles and movements with the traits that prove them, answers art-history and art-market
questions from sources, checks pixel art, and compares generated images two at a time, in both orders, blind to
file names. The script, `aw.py`, does the measuring: image sizes and token costs, contact sheets, colour and value
statistics, light, colour and composition measures, pixel-art checks, pair images, a Bradley-Terry ranking and the
`verdict.json` file that other plugins read.

It does not generate images, edit them, fix pixel grids, judge video or score brand fidelity. It judges, explains
and says what to change next.

The current release is 0.3.0, tagged `v0.3.0` on 2026-10-23, the first tagged release
([Versions and upgrading](Versions-and-Upgrading)). It installs as a Claude Code plugin straight from this
repository, and the skill folders, also in the release's zip, work in other agents that read skills. In Claude
Code, type these two commands.

```
/plugin marketplace add m4bwav/artwright
/plugin install artwright@artwright
```

## The smallest example

Before an agent reads an image, `aw.py info` says how big it is and what reading it costs. `dusk.png` is a
2000 x 1200 test image:

```sh
python aw.py info dusk.png
```

prints:

```text
{
 "items": [
  {
   "file": "dusk.png",
   "ok": true,
   "format": "png",
   "bytes": 16342,
   "size": [
    2000,
    1200
   ],
   "sha256": "01069b7b7057f04bb65c47b1bd01c995bcae247570c53c24e6b7dde6053350c0",
   "alpha": "none",
   "partial_alpha_pixels": 0,
   "unique_colours": 288,
   "tokens": {
    "standard": {
     "tokens": 1500,
     "read_at": [
      1400,
      839
     ]
    },
    "high": {
     "tokens": 3096,
     "read_at": [
      2000,
      1200
     ]
    }
   }
  }
 ],
 "ok": true
}
```

At that size the agent fits it first (`aw.py fit dusk.png -o dusk_1024.png` gives 814 tokens). Every command
prints one JSON object like this one, with `"ok"` saying whether it worked.

## Which page to read

- [Getting started](Getting-Started): install the plugin or the skill folders, check what decodes on your machine,
  run the first commands.
- [Skills](Skills): what each of the four skills does, what it refuses, and which sibling owns nearby requests.
- [Commands](Commands): every `aw.py` command and option, with real output.
- [Light, colour and composition](Light-Colour-and-Composition): `light`, `gamut`, `accents`, `depth` and `comp`,
  their flags, and the damage kinds that test them.
- [How images are judged](How-Images-Are-Judged): both orders, ties, the ranking, `close_to_next`, cycles, the
  rubric, and what the numbers from `stats` and `pixel` mean and do not mean.
- [Verdict contract](Verdict-Contract): the `artwright/verdict.json` file a calling plugin reads, and what
  `verdict validate` checks.
- [Errors and edge cases](Errors-and-Edge-Cases): every error message, odd inputs, and the known issues.
- [Recipes](Recipes): calling `aw.py` from Python or a shell, a batch end to end, a caller reading the verdict.
- [FAQ](FAQ): short answers, with links to the detail.
- [Versions and upgrading](Versions-and-Upgrading): what changed in each version and what to do about it.
- [Development](Development): the checks, the tests, the evals, CI and how a release is made.

## About the examples

Every output on these pages was printed by `aw.py` 0.3.0, from the `v0.3.0` tag at commit `2c13c08` (2026-10-23),
the same `aw.py` and `aw_measure.py` that the release zip holds. It ran
on Linux with Python 3.14.4 and Pillow 13.0.0, against images drawn in code for the run: `dusk.png` and `noon.png`
(snowy landscapes with a small fox), `sprite.png` (a 16 x 16 sprite drawn at 4x), `sprite_ai.png` (the same sprite
resampled off its grid), and 128 x 128 sprites in `renders/` and `batch/`. The same commands were also run on
Linux without Pillow and on Windows with Python 3.9 and no Pillow; where those runs differ, the page says so. File
hashes and pair ids belong to these drawn images, so yours will differ.

Elsewhere: the [README](https://github.com/m4bwav/artwright#readme), the
[CHANGELOG](https://github.com/m4bwav/artwright/blob/main/CHANGELOG.md), the
[command list in the repository](https://github.com/m4bwav/artwright/blob/main/skills/artwright/references/cli.md)
and the [issues](https://github.com/m4bwav/artwright/issues).
