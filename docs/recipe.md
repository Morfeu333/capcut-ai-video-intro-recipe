# Recipe: "Documentary AI Portrait" Intro — 0:00 → 0:10.83

Extracted with `capcut-cli` from a real CapCut draft (`draft_content.json`). All timestamps are absolute timeline position, in `seconds.milliseconds`. Layer order below is top → bottom (topmost renders in front).

## Project settings

| Setting | Value |
|---|---|
| Canvas | 1080 × 1920 (vertical, "original" ratio) |
| Frame rate | 30 fps |
| CapCut version used | 9.0.0-beta6 (macOS) |

## Layer 1 — Word-highlighted captions

CapCut subtitle template: **word-by-word highlight with a glow** (internally named "逐词高亮-发光黄" / "word-highlight glow-yellow", `text_template_subtitle`, effect id `7543209786226134289`). Find the closest match under CapCut's **Legendas → Modelos de texto (Text templates)** panel, search "highlight" or "word".

- Vertical position: `transform.y ≈ -0.23` (slightly below vertical center — leaves room for a title card above)
- One text segment per short phrase, cut on natural speech pauses:

| Start | End | Phrase (example from source video) |
|---|---|---|
| 0:00.00 | 0:02.53 | "o teorema mais famoso da matemática" |
| 0:02.57 | 0:04.90 | "leva o nome de um homem que talvez nunca" |
| 0:05.23 | 0:06.43 | "o tenha provado" |
| 0:06.43 | 0:09.50 | "e cujo culto tenha feito de tudo pra esconder" |
| 0:09.77 | 0:10.73 | "1 único número" |

**To reproduce**: run your voiceover through auto-captions (or `capcut caption` if using whisper locally), then manually split into short phrase-length chunks (2–4 words to ~3 seconds each) and apply the word-highlight template to each chunk. Splitting on breath pauses in the VO keeps the highlight sync tight.

## Layer 2 — Title card

- Text: a short punchy headline/question (all caps worked well, e.g. "TEOREMA DE PITAGORAS?")
- Duration: ~5 seconds, held over the opening still image
- Font: **Bebas Neue**, bold
- Fill: solid white
- Shadow: black, angle -45°, distance ≈ 5px (relative), alpha ≈ 0.33, diffuse ≈ 0.05 — a soft drop shadow for legibility over busy backgrounds
- Clip transform: scale ≈ 1.19×, vertical position ≈ centered (y ≈ -0.03)

## Layer 3 — Global filters (applied on top of everything below, not baked into a single clip)

Add these from CapCut's **Filtros (Filters)** panel as a full-width filter track above your footage:

| Filter | In → Out | Intensity |
|---|---|---|
| **Filme retrô** (Retro Film) | 0:00 → 0:10.73 | ~48% |
| **Bokeh** | 0:00 → 0:06.40 | ~28% |

Stacking a subtle retro grain/fade under a bokeh softness gives the footage a warm, slightly hazy "period documentary" feel without looking like a heavy Instagram filter.

## Layer 4 — Opening still image

- A single supporting image (AI-generated portrait, illustration, or archival-style photo), square or near-square source
- Duration: matches the title card, ~5 seconds
- Position: pushed toward the top of frame (y ≈ -0.51), leaving room for captions/title below
- No animation — a static beat to let the title card read clearly before motion starts

## Layer 5 — Main footage (nested/compound clip)

This is a **compound clip** (CapCut: select clips → right-click → "Novo clipe composto" / "New compound clip") built from 4 cuts of the same source video, so the color grade + mask travel with the whole compound as one unit:

**Cut A** (first ~4.9s on the timeline)
- Animated zoom-in with a slight upward pan, via 3 keyframes across the cut:
  - Start: scale 1.00×
  - Mid: scale 1.10×
  - End: scale 1.25×, position shifting from y ≈ 0.31 → y ≈ 0.10
- Color: a warm LUT/color-adjustment effect + a custom reddish HSL tint (`#FFE64444`-style hue push)
- **Mask**: a mirror-type mask covering roughly the lower half of the frame (≈50% width × 69% height, centered a bit below middle) — creates a reflected/duplicated look in the bottom portion of the shot. In CapCut: **Ajuste → Máscara → Espelho (Mirror)**, resize to cover the lower half, feather 0.

**Cut B** (~1.2s) — straight cut, no keyframes, no mask — a breather beat between the animated hero shot and the next line.

**Cut C** (~0.3s) — very short cutaway/reaction cut.

**Cut D** (~4.9s, closing this segment) — same warm color grade as Cut A (no mask, no zoom keyframes) — returns to the "graded" look established in Cut A so the sequence feels visually continuous even without the animation.

**To reproduce with different footage**: pick your strongest establishing shot for Cut A (this is where the zoom+mask draws the eye), then 2 short cutaways (B, C) as connective tissue, then return to a longer graded shot (D) once the VO moves to the next beat.

## Layer 6 — Audio bed

| Track | Source | In → Out | Notes |
|---|---|---|---|
| A | Background music / bed track | 0:00 → 0:02.23 | |
| B | same bed track | 0:02.23 → 0:10.83 | continuation of A |
| C | Vocal-removed duplicate of the bed track | 0:00 → 0:06.67 | **muted** — kept in the timeline as a silent placeholder/reference, not audible |
| D | same bed track | 0:04.90 → 0:05.47 (≈0.57s) | short extra stinger |
| E | Original camera audio (sync reference) | 0:06.07 → 0:06.40 (≈0.33s) | tiny blip, likely a sync marker from the raw take |
| F | **Whoosh SFX** | 0:06.30 → 0:08.10 (≈1.8s) | transition sound bridging Cut A/B into the next beat |

**To reproduce**: layer your music/ambient bed as A+B, run a vocal-remover pass on it and keep a muted copy in the timeline for reference (or delete it — it's not required), add a whoosh from CapCut's built-in SFX library timed to your first hard cut (~30–40% into this opening segment), and keep a sliver of your raw camera audio for sync/realism.

## Summary build order

1. Set canvas to 1080×1920 @ 30fps.
2. Cut your main footage into 4 pieces (Cut A–D above) and group them into a compound clip.
3. On Cut A: add 3 scale/position keyframes for the zoom+pan, apply a warm LUT + reddish HSL tint, add a mirror mask over the lower half.
4. Apply Cut D the same LUT/tint (no mask, no keyframes).
5. Add the **Filme retrô** and **Bokeh** filters as global filter-track layers over the whole segment (different out-points, per the table above).
6. Add the opening still image, pinned toward the top of frame, for ~5s.
7. Add the title card (Bebas Neue bold white + soft drop shadow) over the same ~5s.
8. Add word-highlight captions, chunked by breath pause, synced to your VO.
9. Build the audio bed: music (2 segments) + muted vocal-removed duplicate + short sync blip from camera audio + whoosh SFX at the first hard cut.

## Extraction commands used

```bash
capcut info    "<draft path>"
capcut tracks  "<draft path>" -H
capcut segments "<draft path>" -H
capcut segment "<draft path>" <SEGMENT_ID>
capcut texts   "<draft path>" -H
```

See the main [README](../README.md) for install instructions.
