Every error `aw.py` prints, the inputs that behave unexpectedly, and the known issues on `main` at `997f5b9`.

## Error messages

A failure `aw.py` catches prints `{"ok": false, "error": "..."}` and exits 1. Each of these was run:

| Command | `error` |
|---|---|
| `fit missing.png -o x.png` | `no such file: missing.png` |
| `fit dusk.png -o x.png --crop 2100,0,100,100` | `crop box is outside the image` |
| `fit dusk.png -o x.png --cell 3:4` | `--cell is RxC:i, e.g. 2x3:4 (row-major, from 0)` |
| `sheet empty -o x.png` (a folder with no images) | `no images` |
| `palette dusk.png --against Not_A_Palette` | `unknown palette Not_A_Palette` |
| `palette dusk.png --against 12345,abcdef` | `not a hex colour: 12345` |
| `compare prepare dusk.png dusk.png` | `the two files are identical` |
| `compare record 000000000000 1 1` | `unknown pair 000000000000 (run compare prepare first)` |
| `compare record 7313d500b577 3 1` | `ORDER is 1 or 2, PICK is 1, 2 or tie` |
| `rank --work nothing-here` | `no pairs in nothing-here (run compare prepare)` |
| `verdict validate renders` (no verdict there) | `no renders/artwright/verdict.json` |
| `cache label A B 1` | `cache label A B a\|b\|tie  (the human's pick)` |
| `hash renders/render_01.png missing.png` | `no such file: missing.png` |
| `info photo.jpg` with no Pillow and no ffmpeg | `cannot decode .jpg: install Pillow (pip install pillow) or ffmpeg` (inside the item) |

One of them in full:

```sh
python aw.py compare prepare dusk.png dusk.png --work err
```

prints:

```text
{
 "ok": false,
 "error": "the two files are identical"
}
```

`compare prepare` compares content, not names: two copies of one file under different names are refused too.

From the source, not run: `fetch failed: <url> (<reason>)` when a Lospec palette cannot be fetched, and `Lospec
palette <slug> has no colours`. Also `the image is fully transparent` from `palette`, `too many images for one 2000 px
sheet; split the batch` from `sheet`, `ffmpeg could not read <file>` and `ffmpeg decode failed: ...` on the ffmpeg
route, and `verdict.json is not JSON: ...`. Any other operating-system or value error comes back as
`"<ErrorType>: <message>"`.

## One bad file in a list

`info` and `pixel` measure each file on its own: a file that fails gets `"ok": false` and an `error` in its item,
the rest are measured, and the command's `ok` is `false` with exit 1.

```sh
python aw.py pixel sprite.png missing.png --budget 16
```

The failed item in what it prints, after the full result for `sprite.png`:

```text
   "file": "missing.png",
   "ok": false,
   "error": "no such file: missing.png"
```

`sheet` gives the failed file an `error` in its `map` entry and leaves its cell empty. `hash`, `dedupe` and
`compare` stop at the first file they cannot read, with no per-file results.

## Usage errors: exit 2 and no JSON

Mistakes in the command line itself (a required option missing, a value outside a fixed list, a number that is not
a number) are caught by Python's argument parser. It prints the usage to stderr, prints nothing on stdout, and
exits 2. A caller that parses stdout as JSON must check the exit code first.

```sh
python aw.py fit dusk.png
```

prints, on stderr:

```text
usage: aw.py fit [-h] -o OUT [--long LONG] [--tokens TOKENS] [--crop CROP]
                 [--cell CELL] [--pixel]
                 image
aw.py fit: error: the following arguments are required: -o/--out
```

```sh
python aw.py degrade dusk.png -o x.png --kind sharpen
```

gives, on stderr:

```text
usage: aw.py degrade [-h] -o OUT
                     --kind {saturate,crush,crop,jpeg,orphans,mixels,blur}
                     [--seed SEED]
                     image
aw.py degrade: error: argument --kind: invalid choice: 'sharpen' (choose from saturate, crush, crop, jpeg, orphans, mixels, blur)
```

The wording of these lines comes from Python: on Python 3.9 the choices are quoted (`'saturate', 'crush', ...`)
and the usage wraps differently.

## A tie in both orders counts as a win

A known issue on `main` at `997f5b9`. When both orders are recorded as `tie`, the pair resolves as `decided` with
`winner: null`, not as a tie, and `rank` then counts it as a win for the second file given to `compare prepare`.

```sh
python aw.py compare record 7313d500b577 1 tie --work evens
python aw.py compare record 7313d500b577 2 tie --work evens
```

The second record prints:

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

```sh
python aw.py rank --work evens
```

prints:

```text
{
 "ranking": [
  {
   "rank": 1,
   "file": "noon.png",
   "sha256": "1139a0a24d75eabd11ce68c29b4c1c62c69782d5046fd09d1f2d4028088a3834",
   "strength": 2.13,
   "wins": 1,
   "losses": 0,
   "ties": 0,
   "close_to_next": false
  },
  {
   "rank": 2,
   "file": "dusk.png",
   "sha256": "01069b7b7057f04bb65c47b1bd01c995bcae247570c53c24e6b7dde6053350c0",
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

`noon.png` (the second file) gets a win, and `abstained` is empty. Until this is fixed, treat `"status": "decided"`
with `"winner": null` as a tie, and do not record `tie` for both orders of a pair you will rank: record the picks,
or leave the pair out.

## The grid is the largest block that fits

`pixel` reports the largest block size (up to 64) that the colour changes line up with, not the size the artist
drew at. A checkerboard of 4 x 4 squares drawn at 4x is reported as scale 16 with a native size of 4 x 4, because
every 16 x 16 block is one colour. Give the scale when you know it:

```sh
python aw.py pixel grass.png --scale 4
```

The `grid` and `native_size` part of what it prints:

```text
   "grid": {
    "scale": 4,
    "offset": [
     0,
     0
    ],
    "lattice_alignment": 100.0
   },
   "native_size": [
    16,
    16
   ],
   "uniform_blocks": 100.0,
```

With `--scale`, `grid` holds no `alignment_x` or `alignment_y`.

Smooth gradients go the other way: when neighbouring pixels differ by less than `--tol` (24, summed over the
channels), no change is seen at all. A 16 x 16 gradient drawn at 4x, whose steps are 12 and 10 apart, is read as
one 64 px block:

```sh
python aw.py pixel gradient.png
```

The `grid` and `native_size` part of what it prints:

```text
   "grid": {
    "scale": 64,
    "offset": [
     0,
     0
    ],
    "lattice_alignment": 100.0,
    "alignment_x": 100.0,
    "alignment_y": 100.0
   },
   "native_size": [
    1,
    1
   ],
   "uniform_blocks": 0.0,
```

## Seam checks on patterned tiles

`seam_suspected` compares the difference across a wrap edge with the mean difference between side-by-side pixels
inside the tile. A pattern whose squares end exactly at the tile's edge has a colour change at the wrap, as it
should, but most neighbours inside are equal, so the check fires on a tile that repeats perfectly:

```sh
python aw.py pixel grass.png --tile --scale 4
```

The `tile` part of what it prints:

```text
   "tile": {
    "inner_mean": 18.0,
    "wrap_left_right": 90.0,
    "wrap_top_bottom": 90.0,
    "seam_suspected": true
```

A real seam, speckled grass whose brown path stops at the right edge, is flagged the same way:

```sh
python aw.py pixel seam.png --tile --scale 4
```

```text
   "tile": {
    "inner_mean": 22.4,
    "wrap_left_right": 136.8,
    "wrap_top_bottom": 16.9,
    "seam_suspected": true
```

So `seam_suspected` means "look at the 3 x 3 preview", which is what the pixel skill does, not "this tile is
broken".

## Palette lists a colour twice

`palette` splits the pixels into `-k` boxes by median cut, each split at the box's middle pixel. When many pixels
share one colour, the split can fall inside that run, and the colour comes back as two entries with separate
shares. It shows most with few colours and a large `-k`. The test sprite has four colours, asked for the default
eight:

```sh
python aw.py palette sprite.png --against pico-8
```

prints:

```text
{
 "file": "sprite.png",
 "colours": [
  {
   "hex": "#d27d2c",
   "share": 0.25,
   "nearest": "#ffa300",
   "delta_e": 13.85
  },
  {
   "hex": "#140c1c",
   "share": 0.25,
   "nearest": "#000000",
   "delta_e": 10.43
  },
  {
   "hex": "#96562f",
   "share": 0.125,
   "nearest": "#ab5236",
   "delta_e": 7.02
  },
  {
   "hex": "#140c1c",
   "share": 0.125,
   "nearest": "#000000",
   "delta_e": 10.43
  },
  {
   "hex": "#64392a",
   "share": 0.125,
   "nearest": "#5f574f",
   "delta_e": 16.12
  },
  {
   "hex": "#854c30",
   "share": 0.062,
   "nearest": "#ab5236",
   "delta_e": 8.82
  },
  {
   "hex": "#854c30",
   "share": 0.031,
   "nearest": "#ab5236",
   "delta_e": 8.82
  },
  {
   "hex": "#a4856b",
   "share": 0.031,
   "nearest": "#ab5236",
   "delta_e": 18.85
  }
 ],
 "against": {
  "palette": "pico-8",
  "size": 16,
  "weighted_delta_e": 11.68,
  "note": "delta-E 2000; under 2 is hard to see, over 10 is a different colour"
 },
 "ok": true
}
```

`#140c1c` and `#854c30` each appear twice. Add the shares of equal `hex` values, or ask for `-k` no larger than the
colour count (`info` gives `unique_colours`, which counts transparent pixels as a colour).

## Paths and platforms

- On Windows, files found by listing a folder print with backslashes (`"renders\\render_01.png"` in the JSON),
  and so do output paths built by `aw.py` (`"batch\\artwright\\verdict.json"`, `"notan\\grey.png"`). Inside
  `verdict.json`, paths are always forward slashes.
- The PNG files `aw.py` writes are compressed by the zlib that Python was built with, so the same drawing can have
  different bytes, SHA-256 and pair ids on two machines. In the Windows run, `dusk.png` was 16318 bytes; on Linux
  it was 16342.
- Decoders differ. The test JPEG had 6381 unique colours through Pillow 13.0.0 and 6566 through ffmpeg on Windows.
  PNG decoding gave the same numbers with and without Pillow.
- Without Pillow and ffmpeg only PNG is read; every other format fails per file with the message above.

## Things that are not errors

- `verdict validate` says `valid: true` for a `draft`; check `status` yourself.
- `rank` with pairs prepared but none judged ranks every image at strength 1, all `close_to_next`.
- `rank --next` stops early when every remaining pair has met, and each image appears in at most one suggested
  pair.
- `compare record` accepts any number of re-queries; only the first record per order, and then the first
  re-query that is not a tie, count toward the result.
- `verdict init` on an existing file never changes its `kind`.
- `fit` without `--pixel` never enlarges an image.
- `doctor` reports `home_exists: false` until something is written there (`cache put`, `cache label`, a fetched
  palette).
