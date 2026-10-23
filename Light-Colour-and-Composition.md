Five `aw.py` commands, added in 0.2.0, that describe how an image handles light, colour and composition: `light`,
`gamut`, `accents`, `depth` and `comp`. The ideas come from James Gurney (*Color and Light*), Marcos Mateu-Mestre
(*Framed Ink*) and Tony Roberts (*Mastering Composition*); the repository's
[cli.md](https://github.com/m4bwav/artwright/blob/main/skills/artwright/references/cli.md) is the reference list.
The code lives in `aw_measure.py`, beside `aw.py`, and runs through it: `python aw.py light IMG`.

Every example below ran on `dusk.png` or `noon.png`, the 2000 x 1200 snowy landscapes described on [Home](Home):
a sky gradient, a sun disc on the left, two mountain bands, snow, and a small orange fox at about (0.62, 0.78). Like
`stats`, each command measures a copy shrunk to a 256 px long edge (`--edge N` changes that).

## What a flag is

Each command returns numbers, `readings` (the numbers in words) and `flags`. A flag says where to look. It is never
a grade and never a reason on its own: the skill opens the region, confirms it on the image, and then writes the
finding with the region named. Every output carries the same reminder in its `note`.

The thresholds were set on 2026-10-22 from how often each flag fired on 7 museum works and 48 AI stills: a flag that
fires on most images says nothing. No owner labels were used, so the repository calls them uncalibrated. The share
of the AI stills each flag fired on is in brackets.

| Flag | Fires when | Means |
|---|---|---|
| `warm_shadows` (light) | lights' b* above 5 and shadows within 1 of them (6%) | no cool fill from the sky; right under artificial or alien light |
| `glowing_shadows` (light) | shadow chroma over 1.15 times the lights' (13%) | the glowing-shadow look |
| `low_value_gap` (light) | light and shadow medians under 2 steps apart (21%) | overcast or over-filled; wrong only when the brief says sun |
| `fruit_salad` (gamut) | seven or more hue sectors and median chroma over 30 (0%) | no colour family leads |
| `competing_accent` (accents) | an accent of 0.2% or more, 0.35 from the focal cell, accents under 5% in all (4%) | an off-hue spot pulls the eye off the subject |
| `no_recession` (depth) | far band's contrast and chroma both at least 95% of the middle band's (15%) | the distance does not recede (the band proxy is weak) |
| `warm_distance` (depth) | far band's b* 3 above the middle's (4%) | right only toward a low sun |
| `mid_dominant` (comp) | the middle of three value masses covers over 60% (0%) | middle-value mumbling |
| `fragmented` (comp) | over 12 masses above 1%, or the largest three under half the area (13%) | a busy design with no big shapes |
| `competing_focal` (comp) | the focal peak beats the strongest cell outside its neighbours by under 3% (23%) | two places claim the eye |
| `focal_off_subject` (comp) | the peak falls outside `--subject` | the eye lands off the subject |
| `edge_pull` (comp) | edges or chroma in a 5% border band or 12% corner over twice the image mean (6%) | the border pulls the eye out |
| `frame_tangent` (comp) | a contour runs parallel to a side, within 2% of it, for over 20% of its length (13%) | a contour kisses the frame |
| `horizon_split` (comp) | a horizontal edge crossing 60% of the width sits between 45% and 55% of the height (6%) | the frame is cut in half |
| `horizon_through_head` (comp) | that line crosses the top quarter of `--subject` | the horizon runs through the head |
| `blocked_entrance` (comp) | one horizontal edge crosses over 85% of the width in the bottom 12% (4%) | a bar across the way in |
| `uniform_sharpness` (comp) | the sharpest cell's Laplacian variance under 3 times the median cell's (6%) | everything equally in focus |
| `hot_spot_near_border` (comp) | a region of 0.05% to 1%, at least 12 L* and 2.5 local SD above its surroundings, within 10% of a border and outside `--subject` (17%) | a bright spot at the edge pulls the eye out |
| `weak_figure_ground` (comp) | under 10 L* between `--subject` and a ring around it | the subject does not separate |

Boxes (`light --box`, `comp --subject`) are `x,y,w,h` as fractions of the width and height, from the top left.

## light

Splits the pixels into a light family and a shadow family (Otsu's threshold on CIE L*, after dropping the darkest
and lightest 1%) and compares them.

```sh
python aw.py light dusk.png
```

prints:

```text
{
 "file": "dusk.png",
 "proxy": "global (one surface with --box is more trustworthy)",
 "threshold_L": 63.0,
 "lights": {
  "share": 0.377,
  "L_median": 91.8,
  "a_mean": -0.32,
  "b_mean": -3.69,
  "C_median": 4.61,
  "hue": "azure"
 },
 "shadows": {
  "share": 0.616,
  "L_median": 33.7,
  "a_mean": 19.05,
  "b_mean": 5.22,
  "C_median": 23.58,
  "hue": "pink"
 },
 "value_gap": 58.1,
 "value_gap_steps": 5.8,
 "temp_shift_b": -8.91,
 "tint_shift_a": -19.37,
 "chroma_ratio": 5.11,
 "flags": [
  "glowing_shadows"
 ],
 "readings": [
  "lights cooler than shadows by 8.9 b*",
  "value gap 5.8 steps of ten",
  "shadows more saturated than lights: the glowing-shadow look"
 ],
 "note": "flags are uncalibrated heuristics (references/cli.md): confirm each by looking before writing it down",
 "ok": true
}
```

| Field | Meaning |
|---|---|
| `threshold_L` | the L* that splits lights from shadows |
| `lights`, `shadows` | each family's share of pixels, median L*, mean a* and b*, median chroma, and hue name (`neutral` when its mean colour is within 3 of grey) |
| `value_gap`, `value_gap_steps` | the difference of the two median L* values, and the same in steps of ten |
| `temp_shift_b` | lights' b* minus shadows' b*: negative when the lights are cooler (bluer) than the shadows |
| `tint_shift_a` | the same on a* (green to magenta) |
| `chroma_ratio` | shadows' median chroma over the lights'; `null` when the lights are nearly grey |

Here the whole frame mixes the snow with the sky and mountains, so the result says more about the picture's
parts than about one lit surface; the `proxy` line says so. `--box` measures one surface, here the snow (the
bottom 38%):

```sh
python aw.py light dusk.png --box 0,0.62,1,0.38
```

prints:

```text
{
 "file": "dusk.png",
 "proxy": "box",
 "threshold_L": 70.1,
 "lights": {
  "share": 0.965,
  "L_median": 91.8,
  "a_mean": -0.51,
  "b_mean": -4.57,
  "C_median": 4.61,
  "hue": "azure"
 },
 "shadows": {
  "share": 0.035,
  "L_median": 57.0,
  "a_mean": 20.77,
  "b_mean": 19.66,
  "C_median": 25.7,
  "hue": "red"
 },
 "value_gap": 34.8,
 "value_gap_steps": 3.5,
 "temp_shift_b": -24.23,
 "tint_shift_a": -21.28,
 "chroma_ratio": 5.57,
 "flags": [
  "glowing_shadows"
 ],
 "readings": [
  "lights cooler than shadows by 24.2 b*",
  "value gap 3.5 steps of ten",
  "shadows more saturated than lights: the glowing-shadow look"
 ],
 "note": "flags are uncalibrated heuristics (references/cli.md): confirm each by looking before writing it down",
 "ok": true
}
```

The shadow family in the box (3.5% of it) is mostly the fox, with the foot of the mountains along the box's top
edge, so `glowing_shadows` here points at the fox's orange against white snow, not at a shadow. That is the kind of check a flag asks for before it becomes a finding.

## gamut

Where the image's colour sits on the CIELAB a*b* plane.

```sh
python aw.py gamut dusk.png --overlay gamut.png
```

prints:

```text
{
 "file": "dusk.png",
 "cast": {
  "a": 11.71,
  "b": 1.65,
  "C": 11.83,
  "hue": "pink"
 },
 "chromatic_share": 0.63,
 "shape": "analogous",
 "hue_sectors": 5,
 "sectors": [
  0.11,
  0.55,
  0.015,
  0.0,
  0.0,
  0.0,
  0.0,
  0.0,
  0.0,
  0.143,
  0.133,
  0.05
 ],
 "area_fraction": 0.057,
 "chroma_median": 23.7,
 "families": [
  {
   "mass": 0.985,
   "hue": "pink"
  }
 ],
 "flags": [],
 "readings": [
  "everything sits in a pink cast"
 ],
 "note": "flags are uncalibrated heuristics (references/cli.md): confirm each by looking before writing it down; sectors are 30-degree CIELAB hue bins from 0 (a* axis)",
 "overlay": "gamut.png",
 "ok": true
}
```

| Field | Meaning |
|---|---|
| `cast` | the mean a* and b* of every pixel, its chroma `C` and hue name; a `C` over 10 adds the reading "everything sits in a ... cast" |
| `chromatic_share` | share of pixels with chroma over 8 |
| `sectors` | the chroma mass of the chromatic pixels in twelve 30-degree hue sectors, starting at the +a* axis |
| `hue_sectors` | how many sectors hold at least 2% of that mass |
| `shape` | `mono`, `analogous`, `complementary`, `triad`, `mood+accent`, `multi`, `full`, or `neutral` when almost nothing is chromatic |
| `area_fraction` | the hull of the chromatic pixels as a share of sRGB's footprint on the a*b* plane |
| `chroma_median` | median chroma of the chromatic pixels |
| `families` | the colour families found, with their mass and hue |
| `overlay` | with `--overlay OUT`: a PNG of the a*b* plane with the hull drawn |

## accents

High-chroma regions whose hue is more than 90 degrees from the dominant one: the spots of a contrasting colour.
`dusk.png` has none, and prints `"readings": ["no accent: the image is one colour family"]`. On `noon.png` the
orange fox stands against a blue scene:

```sh
python aw.py accents noon.png
```

prints:

```text
{
 "file": "noon.png",
 "focal_cell": [
  0.188,
  0.562
 ],
 "accents": [
  {
   "share": 0.0063,
   "hue": "orange",
   "centre": [
    0.619,
    0.777
   ],
   "focal_distance": 0.482
  }
 ],
 "note": "flags are uncalibrated heuristics (references/cli.md): confirm each by looking before writing it down",
 "dominant_hue": "azure",
 "dominance": 0.926,
 "accent_share": 0.0063,
 "flags": [
  "competing_accent"
 ],
 "readings": [
  "orange accent at (0.62, 0.78), away from the focal cell: it may pull the eye off the subject"
 ],
 "ok": true
}
```

`focal_cell` is the same cell `stats` reports (the highest local contrast on an 8 x 8 grid), and `focal_distance`
is how far the accent's centre is from it, in fractions of the frame. Here the accent is the fox itself, the
subject. The flag fires because the focal cell sits on the left, where the sun meets the ridge. Looking settles
it: the fox is meant to be seen. What is left to check is whether the eye goes to the sun first, which `comp`
answers below.

## depth

Compares contrast, the darkest darks, chroma and b* in near, middle and far bands. In atmospheric perspective,
contrast and chroma fade and the darks lighten with distance; `depth` checks whether they do.

```sh
python aw.py depth dusk.png
```

prints:

```text
{
 "file": "dusk.png",
 "proxy": "bands (weak: assumes distance rises up the frame, as in a landscape; pass --depth)",
 "near": {
  "contrast": 5.66,
  "dark_p5": 91.8,
  "C_median": 4.61,
  "b_mean": -3.51
 },
 "middle": {
  "contrast": 20.65,
  "dark_p5": 17.3,
  "C_median": 32.45,
  "b_mean": 14.32
 },
 "far": {
  "contrast": 8.07,
  "dark_p5": 14.5,
  "C_median": 20.36,
  "b_mean": -5.76
 },
 "flags": [],
 "readings": [
  "contrast near 5.7, middle 20.6, far 8.1",
  "chroma near 4.6, middle 32.5, far 20.4",
  "darks get darker into the distance"
 ],
 "note": "flags are uncalibrated heuristics (references/cli.md): confirm each by looking before writing it down",
 "ok": true
}
```

Without a depth map the bands are the bottom, middle and top thirds of the frame, which assumes distance rises up
the picture, as in a landscape; the `proxy` line calls that weak. `--depth MAP` takes a depth image in the Depth
Anything convention (bright is near); `--far-bright` reads a map where bright is far, such as Blender's Mist pass.
With a vertical gradient drawn as the map for `dusk.png`, the `proxy` became `"depth map (bright = near)"` and the
numbers moved slightly (middle contrast 21.12 instead of 20.65).

The near band here is snow, so its contrast is low; the far band (sky) has less contrast and chroma than the middle
band (mountains and sunset), so `no_recession` stays quiet.

## comp

Composition: value masses, the focal peak, the pull of the frame's edges and corners, contours that touch the
frame, the horizon, a bar across the bottom, where the sharpest detail is, small bright spots, and how the subject
separates from its surroundings. `--subject` gives the intended subject, here the fox; `--out DIR` writes
`masses3.png` and `masses4.png`, the value-mass maps.

```sh
python aw.py comp dusk.png --subject 0.56,0.745,0.12,0.07 --out masses
```

prints:

```text
{
 "file": "dusk.png",
 "measured_at": [
  256,
  154
 ],
 "margin_trimmed": null,
 "masses": {
  "3": {
   "centres_L": [
    24.6,
    48.1,
    91.6
   ],
   "shares": [
    0.35,
    0.283,
    0.366
   ],
   "masses_over_1pct": 4,
   "largest3_share": 0.927,
   "map": "masses/masses3.png"
  },
  "4": {
   "centres_L": [
    21.6,
    38.0,
    52.3,
    91.6
   ],
   "shares": [
    0.265,
    0.195,
    0.174,
    0.366
   ],
   "masses_over_1pct": 5,
   "largest3_share": 0.756,
   "map": "masses/masses4.png"
  }
 },
 "focal": {
  "peak": [
   0.281,
   0.531
  ],
  "runner_up": [
   0.15625,
   0.59375
  ],
  "margin": 0.054
 },
 "border_pull": {
  "zones": {
   "top": [
    0.48,
    1.44
   ],
   "bottom": [
    0.0,
    0.24
   ],
   "left": [
    0.56,
    1.12
   ],
   "right": [
    0.89,
    1.05
   ],
   "top_left": [
    0.49,
    1.26
   ],
   "top_right": [
    0.49,
    1.26
   ],
   "bottom_left": [
    0.0,
    0.24
   ],
   "bottom_right": [
    0.0,
    0.24
   ]
  },
  "columns": [
   "edges",
   "chroma"
  ],
  "note": "1.0 is the image's mean"
 },
 "frame_tangents": {},
 "horizon": {
  "found": true,
  "coverage": 0.992,
  "y": 0.636,
  "band": "between"
 },
 "bottom_barrier": 0.0,
 "sharpness": {
  "sharpest_cell": [
   0.1875,
   0.5625
  ],
  "ratio_to_median": 999,
  "focal_distance": 0.099
 },
 "hot_spots": {
  "count": 0,
  "items": []
 },
 "figure_ground": {
  "delta_L": -30.5,
  "delta_E": 34.6,
  "background_brighter": true
 },
 "flags": [
  "focal_off_subject"
 ],
 "note": "flags are uncalibrated heuristics (references/cli.md): confirm each by looking before writing it down; not measured here: armature lines, intervals, interior tangents (ask a vision model)",
 "ok": true
}
```

| Field | Meaning |
|---|---|
| `margin_trimmed` | when a light mat or backdrop round a photographed work was trimmed before measuring, the trimmed box; otherwise `null` |
| `masses` | k-means on L* at 64 px, with three and four groups: each group's centre L*, its share, the number of connected masses over 1% of the area, and the share of the largest three |
| `focal` | the cell that most draws the eye (`peak`), the strongest cell outside its neighbours (`runner_up`), and the peak's `margin` over it |
| `border_pull` | for each border band and corner, its edge density and its chroma against the image's mean (1.0 is the mean) |
| `frame_tangents` | each side where a contour runs along the frame for over 20% of its length, with that length |
| `horizon` | the strongest horizontal edge: `found` when it crosses 60% of the width, its height `y` and the `band` it falls in (`upper third`, `middle`, `lower third` or `between`) |
| `bottom_barrier` | the widest horizontal edge in the bottom 12%, as a share of the width |
| `sharpness` | the cell with the most fine detail (variance of the Laplacian), its ratio to the median cell (capped at 999), and its distance from the focal peak |
| `hot_spots` | small bright regions and whether each is near a border |
| `figure_ground` | with `--subject`: the L* and colour difference (delta E 2000) between the subject and a ring round it, and whether the background is brighter |

Read against the picture: the focal peak (0.281, 0.531) is where the sun disc meets the ridge on the left, not the
fox, so `focal_off_subject` fires, and the rubric makes the judge answer it: either the sun is meant to lead, or the
image loses for it. `ratio_to_median` hits its cap because the median cell, flat sky or snow, has almost no fine
detail.

## Testing the flags with degrade

`aw.py degrade` has seven kinds, added with the measures, that damage an image in a known way so a flag can be
checked against a known answer ([Commands](Commands#degrade) lists them). On a real image each is built to trip its
measure. On the drawn `dusk.png` some did and some did not:

| Kind | Measured with | Result on `dusk.png` |
|---|---|---|
| `glow-shadows` | `light` | `glowing_shadows`, shadow chroma 69.87 against 23.58 before, `chroma_ratio` 15.16 |
| `tangent` | `comp` | `frame_tangent` (`"bottom": 0.5`) and `edge_pull` (bottom band edges 4.9 times the mean) |
| `hotspot --seed 2` | `comp --subject ...` | `hot_spot_near_border`, one spot of 0.09% at (0.178, 0.055) |
| `hotspot --seed 1`, `3` or `4` | `comp` | no hot spot found: the patch landed where it did not stand out |
| `warm-shadows` | `light` | shadows took the lights' colour (`temp_shift_b` -0.08, was -8.91), but no flag: `warm_shadows` needs warm lights, and the snow is cool |
| `haze-off` | `depth` | far contrast 10.49 (was 8.07) and chroma 26.32 (was 20.36), still under the middle band, so no `no_recession` |
| `midgrey` | `comp` | the three mass centres moved to L* 41.0, 49.1 and 64.5 (were 24.6, 48.1 and 91.6), but the middle mass covers 28%, under the 60% for `mid_dominant` |
| `uniform-sat` | `gamut` | median chroma 17.9 (was 23.7), no flag; nothing in `gamut` flags flat saturation |

The glowing-shadow case in full:

```sh
python aw.py degrade dusk.png -o dusk_glow.png --kind glow-shadows
python aw.py light dusk_glow.png
```

The second command prints:

```text
{
 "file": "dusk_glow.png",
 "proxy": "global (one surface with --box is more trustworthy)",
 "threshold_L": 60.7,
 "lights": {
  "share": 0.377,
  "L_median": 91.8,
  "a_mean": -0.23,
  "b_mean": -3.68,
  "C_median": 4.61,
  "hue": "azure"
 },
 "shadows": {
  "share": 0.616,
  "L_median": 33.2,
  "a_mean": 54.52,
  "b_mean": 7.73,
  "C_median": 69.87,
  "hue": "pink"
 },
 "value_gap": 58.6,
 "value_gap_steps": 5.9,
 "temp_shift_b": -11.41,
 "tint_shift_a": -54.75,
 "chroma_ratio": 15.16,
 "flags": [
  "glowing_shadows"
 ],
 "readings": [
  "lights cooler than shadows by 11.4 b*",
  "value gap 5.9 steps of ten",
  "shadows more saturated than lights: the glowing-shadow look"
 ],
 "note": "flags are uncalibrated heuristics (references/cli.md): confirm each by looking before writing it down",
 "ok": true
}
```

A flag that stays quiet on a test image is not broken: the thresholds were set on real paintings and AI stills,
and a drawing of flat colour bands sits outside that range. Test a measure on images like the ones it will judge.

## Blind spots

From cli.md. A photographed sheet with a wide paper margin keeps it, because the trim needs every side's band under
an eighth of the side; its edges then read as tangents. Designs built on lines to the edge (Mondrian) flag
`edge_pull` and `frame_tangent` by intent. The `depth` band proxy assumes distance rises up the frame. Not
measured: armature lines, intervals, interior tangents; the skill asks a vision model and checks its answer against
`comp`.
