<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `aw.py` 0.12.10, printed from the tool's own help.

| command | what it does |
|---|---|
| [`doctor`](#doctor) | Python, Pillow, ffmpeg and the artwright folder; --probe also asks two online sources once |
| [`info`](#info) | format, size, hash, transparency, colour count and token cost of each image |
| [`fit`](#fit) | a smaller copy by long edge or token budget, or one crop |
| [`sheet`](#sheet) | contact sheet with labelled cells |
| [`stats`](#stats) | value, contrast, colour and edge numbers of one image: evidence for a critique, not a score |
| [`light`](#light) | light and shadow families: value gap, temperature and chroma between them |
| [`gamut`](#gamut) | which hues carry the colour, the shape they form, and a colour cast |
| [`accents`](#accents) | strong colour far from the dominant hue, and how near the focal point it sits |
| [`depth`](#depth) | contrast, darks and chroma in near, middle and far bands |
| [`comp`](#comp) | value masses, focal peak, pull of border and corners, horizon, sharpness |
| [`hatch`](#hatch) | stroke direction, block by block |
| [`palette`](#palette) | dominant colours with their shares; --against compares them with a palette |
| [`pixel`](#pixel) | pixel-art checks: colours, palette, scale, banding, doubled corners, tiling, frames |
| [`hash`](#hash) | perceptual hashes (aHash, dHash) and SHA-256 |
| [`dedupe`](#dedupe) | group near-copies and name the file to keep in each group |
| [`diversity`](#diversity) | how varied a batch of takes is: pairwise distance and near-identical pairs |
| [`yardstick`](#yardstick) | one number per look round: how far the renders are from their target pictures |
| [`compare`](#compare) | blind comparison of two images: prepare the pair in both orders, record the picks |
| [`rank`](#rank) | ranking from the recorded pairs (Bradley-Terry), with ties and loops named |
| [`cache`](#cache) | stored verdicts by image and rubric, and how often judge and person agreed |
| [`verdict`](#verdict) | start or check a verdict.json |
| [`degrade`](#degrade) | a worse copy of an image by a known amount, to test a judge |
| [`geomgate`](#geomgate) | does a painting made over a 3D render keep the model's shapes |
| [`sprite`](#sprite) | a painted game sprite's style against reference sprites, at native size |
| [`setfit`](#setfit) | one illustration measured against the series it joins |

## doctor

Python, Pillow, ffmpeg and the artwright folder; --probe also asks two online sources once

<details><summary>Usage and options</summary>

```text
usage: aw.py doctor [-h] [--probe]

options:
  -h, --help  show this help message and exit
  --probe
```

</details>

## info

Format, size, hash, transparency, colour count and token cost of each image

<details><summary>Usage and options</summary>

```text
usage: aw.py info [-h] images [images ...]

positional arguments:
  images

options:
  -h, --help  show this help message and exit
```

</details>

## fit

A smaller copy by long edge or token budget, or one crop

<details><summary>Usage and options</summary>

```text
usage: aw.py fit [-h] -o OUT [--long LONG] [--tokens TOKENS] [--crop CROP] [--cell CELL] [--pixel]
                 image

positional arguments:
  image

options:
  -h, --help       show this help message and exit
  -o, --out OUT
  --long LONG
  --tokens TOKENS
  --crop CROP
  --cell CELL
  --pixel          nearest neighbour, integer upscale
```

</details>

## sheet

Contact sheet with labelled cells

<details><summary>Usage and options</summary>

```text
usage: aw.py sheet [-h] -o OUT [--cols COLS] [--cell CELL] [--pixel] [--no-labels] [--bg BG]
                   [--order {input,similar}]
                   images [images ...]

positional arguments:
  images

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --cols COLS
  --cell CELL
  --pixel
  --no-labels
  --bg BG               R,G,B behind the cells (neutral grey, L* 50; white skews colour)
  --order {input,similar}
                        similar: look-alike images sit together (8x8 features, 2D projection, grid
                        split)
```

</details>

## stats

Value, contrast, colour and edge numbers of one image: evidence for a critique, not a score

<details><summary>Usage and options</summary>

```text
usage: aw.py stats [-h] [--edge EDGE] [--notan NOTAN] image

positional arguments:
  image

options:
  -h, --help     show this help message and exit
  --edge EDGE
  --notan NOTAN
```

</details>

## light

Light and shadow families: value gap, temperature and chroma between them

<details><summary>Usage and options</summary>

```text
usage: aw.py light [-h] [--edge EDGE] [--box BOX] image

positional arguments:
  image

options:
  -h, --help   show this help message and exit
  --edge EDGE
  --box BOX    x,y,w,h fractions: one surface
```

</details>

## gamut

Which hues carry the colour, the shape they form, and a colour cast

<details><summary>Usage and options</summary>

```text
usage: aw.py gamut [-h] [--edge EDGE] [--overlay OVERLAY] image

positional arguments:
  image

options:
  -h, --help         show this help message and exit
  --edge EDGE
  --overlay OVERLAY  PNG of the a*b* plane with the hull
```

</details>

## accents

Strong colour far from the dominant hue, and how near the focal point it sits

<details><summary>Usage and options</summary>

```text
usage: aw.py accents [-h] [--edge EDGE] image

positional arguments:
  image

options:
  -h, --help   show this help message and exit
  --edge EDGE
```

</details>

## depth

Contrast, darks and chroma in near, middle and far bands

<details><summary>Usage and options</summary>

```text
usage: aw.py depth [-h] [--edge EDGE] [--depth DEPTH] [--far-bright] image

positional arguments:
  image

options:
  -h, --help     show this help message and exit
  --edge EDGE
  --depth DEPTH  depth map image (bright = near, as Depth Anything writes)
  --far-bright   the map is bright far (a Mist pass)
```

</details>

## comp

Value masses, focal peak, pull of border and corners, horizon, sharpness

<details><summary>Usage and options</summary>

```text
usage: aw.py comp [-h] [--edge EDGE] [--subject SUBJECT] [--text-band TEXT_BAND] [--out OUT] image

positional arguments:
  image

options:
  -h, --help            show this help message and exit
  --edge EDGE
  --subject SUBJECT     x,y,w,h fractions: the intended subject
  --text-band TEXT_BAND
                        x,y,w,h fractions where text will sit (repeatable): edge and contrast pull
  --out OUT             folder for masses3.png and masses4.png
```

</details>

## hatch

Stroke direction, block by block

<details><summary>Usage and options</summary>

```text
usage: aw.py hatch [-h] [--block BLOCK] [--max MAX] image

positional arguments:
  image

options:
  -h, --help     show this help message and exit
  --block BLOCK  block side in pixels for the structure tensor
  --max MAX      longest side measured; larger images are box-reduced
```

</details>

## palette

Dominant colours with their shares; --against compares them with a palette

<details><summary>Usage and options</summary>

```text
usage: aw.py palette [-h] [-k K] [--against AGAINST] [--lock] [--accents ACCENTS]
                     [--max-share MAX_SHARE]
                     image

positional arguments:
  image

options:
  -h, --help            show this help message and exit
  -k K
  --against AGAINST
  --lock                colour lock: grey structure, saturation only for focus and forces
  --accents ACCENTS     --lock: saturated hue families allowed
  --max-share MAX_SHARE
                        --lock: largest share of saturated pixels
```

</details>

## pixel

Pixel-art checks: colours, palette, scale, banding, doubled corners, tiling, frames

<details><summary>Usage and options</summary>

```text
usage: aw.py pixel [-h] [--budget BUDGET] [--palette PALETTE] [--scale SCALE] [--tol TOL] [--tile]
                   [--frames] [--preview PREVIEW] [--zoom ZOOM] [--bg BG]
                   images [images ...]

positional arguments:
  images

options:
  -h, --help         show this help message and exit
  --budget BUDGET
  --palette PALETTE
  --scale SCALE
  --tol TOL
  --tile
  --frames
  --preview PREVIEW
  --zoom ZOOM
  --bg BG            R,G,B of a game background (repeatable): silhouette share lost on it
```

</details>

## hash

Perceptual hashes (aHash, dHash) and SHA-256

<details><summary>Usage and options</summary>

```text
usage: aw.py hash [-h] images [images ...]

positional arguments:
  images

options:
  -h, --help  show this help message and exit
```

</details>

## dedupe

Group near-copies and name the file to keep in each group

<details><summary>Usage and options</summary>

```text
usage: aw.py dedupe [-h] [--threshold THRESHOLD] images [images ...]

positional arguments:
  images

options:
  -h, --help            show this help message and exit
  --threshold THRESHOLD
```

</details>

## diversity

How varied a batch of takes is: pairwise distance and near-identical pairs

<details><summary>Usage and options</summary>

```text
usage: aw.py diversity [-h] [--flag FLAG] [--samey SAMEY] [--json] images [images ...]

positional arguments:
  images

options:
  -h, --help     show this help message and exit
  --flag FLAG    pair distance below this is near-identical
  --samey SAMEY  batch mean distance below this reads samey
  --json         accepted for symmetry; output is always one JSON object
```

</details>

## yardstick

One number per look round: how far the renders are from their target pictures

<details><summary>Usage and options</summary>

```text
usage: aw.py yardstick [-h] [--grid GRID] [--against AGAINST] [--worse-all WORSE_ALL]
                       [--worse-view WORSE_VIEW] [--out OUT]
                       renders targets

positional arguments:
  renders               a render or a folder of them
  targets               a target still or a folder; paired with renders by file name

options:
  -h, --help            show this help message and exit
  --grid GRID
  --against AGAINST     the last round's --out JSON
  --worse-all WORSE_ALL
  --worse-view WORSE_VIEW
  --out OUT
```

</details>

## compare

Blind comparison of two images: prepare the pair in both orders, record the picks

<details><summary>Usage and options</summary>

```text
usage: aw.py compare [-h] [--work WORK] [--cell CELL] [--confidence {low,medium,high}]
                     [--criteria [CRITERIA ...]] [--judge JUDGE]
                     {prepare,record} [args ...]

positional arguments:
  {prepare,record}
  args

options:
  -h, --help            show this help message and exit
  --work WORK
  --cell CELL
  --confidence {low,medium,high}
  --criteria [CRITERIA ...]
  --judge JUDGE
```

</details>

## rank

Ranking from the recorded pairs (Bradley-Terry), with ties and loops named

<details><summary>Usage and options</summary>

```text
usage: aw.py rank [-h] [--work WORK] [--next NEXT] [--write]

options:
  -h, --help   show this help message and exit
  --work WORK
  --next NEXT
  --write
```

</details>

## cache

Stored verdicts by image and rubric, and how often judge and person agreed

<details><summary>Usage and options</summary>

```text
usage: aw.py cache [-h] [--vs VS] [--rubric RUBRIC] [--rubric-version RUBRIC_VERSION]
                   [--model MODEL] [--prompt-version PROMPT_VERSION] [--temperature TEMPERATURE]
                   [--seed SEED] [--shown-first {a,b}] [--verdict VERDICT] [--note NOTE]
                   [--work WORK]
                   {get,put,stats,label,agreement} [args ...]

positional arguments:
  {get,put,stats,label,agreement}
  args

options:
  -h, --help            show this help message and exit
  --vs VS               agreement: a second work folder judged by another model
  --rubric RUBRIC
  --rubric-version RUBRIC_VERSION
  --model MODEL
  --prompt-version PROMPT_VERSION
  --temperature TEMPERATURE
  --seed SEED
  --shown-first {a,b}
  --verdict VERDICT
  --note NOTE
  --work WORK
```

</details>

## verdict

Start or check a verdict.json

<details><summary>Usage and options</summary>

```text
usage: aw.py verdict [-h] [--kind {pairwise,brief-fit,critique,pixel}] [--brief BRIEF]
                     {init,validate} dir [images ...]

positional arguments:
  {init,validate}
  dir
  images

options:
  -h, --help            show this help message and exit
  --kind {pairwise,brief-fit,critique,pixel}
  --brief BRIEF
```

</details>

## degrade

A worse copy of an image by a known amount, to test a judge

<details><summary>Usage and options</summary>

```text
usage: aw.py degrade [-h] -o OUT
                     --kind {saturate,crush,crop,jpeg,orphans,mixels,blur,warm-shadows,glow-shadows,uniform-sat,midgrey,haze-off,hotspot,tangent,noise,band,alias,banding,pillow}
                     [--seed SEED] [--amount AMOUNT]
                     image

positional arguments:
  image

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --kind {saturate,crush,crop,jpeg,orphans,mixels,blur,warm-shadows,glow-shadows,uniform-sat,midgrey,haze-off,hotspot,tangent,noise,band,alias,banding,pillow}
  --seed SEED
  --amount AMOUNT       noise: SD (8); band: levels (16)
```

</details>

## geomgate

Does a painting made over a 3D render keep the model's shapes

<details><summary>Usage and options</summary>

```text
usage: aw.py geomgate [-h] [--part PART] [--spokes SPOKES] [--contact CONTACT] [--game-px GAME_PX]
                      [--no-edges] [--out OUT]
                      render_dir painted

positional arguments:
  render_dir
  painted

options:
  -h, --help         show this help message and exit
  --part PART        the ring in sprite.json to check (default: the only one)
  --spokes SPOKES    arm count when sprite.json gives none
  --contact CONTACT  A:B, two ID regions that must touch (repeatable)
  --game-px GAME_PX  long edge the sprite ships at (regions gate)
  --no-edges         skip the edge precision and recall information
  --out OUT          also write the report to this JSON file
```

</details>

## sprite

A painted game sprite's style against reference sprites, at native size

<details><summary>Usage and options</summary>

```text
usage: aw.py sprite [-h] --refs REFS [REFS ...] [--pad PAD] [--min-coverage MIN_COVERAGE]
                    [--out OUT]
                    candidates [candidates ...]

positional arguments:
  candidates

options:
  -h, --help            show this help message and exit
  --refs REFS [REFS ...]
  --pad PAD
  --min-coverage MIN_COVERAGE
                        fail a sprite whose opaque share is under this times the references'
                        median (0: off)
  --out OUT
```

</details>

## setfit

One illustration measured against the series it joins

<details><summary>Usage and options</summary>

```text
usage: aw.py setfit [-h] --refs REFS [REFS ...] [--treat TREAT] [--treated-out TREATED_OUT]
                    [--widen WIDEN] [--width WIDTH] [--out OUT]
                    candidates [candidates ...]

positional arguments:
  candidates

options:
  -h, --help            show this help message and exit
  --refs REFS [REFS ...]
                        the series: files or folders, comma-separated or spaced
  --treat TREAT         external command with {in} and {out}, e.g. 'python treat.py {in} {out}'
  --treated-out TREATED_OUT
                        folder for the candidates' treated images
  --widen WIDEN         widen the references' range by this share of it, each side
  --width WIDTH         width the texture measures read at
  --out OUT
```

</details>
