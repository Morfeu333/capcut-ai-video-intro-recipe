# CapCut AI Video Intro Recipe

A step-by-step, reproducible recipe for building a "documentary-style AI portrait" video intro in CapCut — word-highlight captions, a bold title card, a retro/bokeh color grade, an animated zoom+pan with a mirror mask, and a layered audio bed with a whoosh transition.

This repo documents the **exact configuration** (timings, filters, keyframes, templates) extracted from a real CapCut project draft using [`capcut-cli`](https://github.com/renezander030/capcut-cli), so any AI agent (Claude, GPT, etc.) or human editor can rebuild the same look in a fresh CapCut project — with different source footage.

## Why this exists

CapCut projects are just local JSON (`draft_content.json`). [`capcut-cli`](https://github.com/renezander030/capcut-cli) reads/writes that JSON directly — no MCP server, no plugin — which makes it possible to:

1. **Inspect** an existing timeline and extract every effect, filter, keyframe and text style as structured data.
2. **Hand that spec to an LLM agent** as a build recipe.
3. **Reproduce** the same visual recipe in a new project, programmatically or by hand.

This repo is the output of step 1 + 2 for one specific intro style. Use [`docs/recipe.md`](docs/recipe.md) as the reference spec.

## The recipe at a glance

For the first ~11 seconds of the video:

- **Canvas**: 1080×1920 (vertical), 30fps
- **Word-by-word highlighted captions**, synced to the voiceover, using CapCut's "word highlight / glow" subtitle template
- **Bold title card** (Bebas Neue, white, drop shadow) held for ~5s over a static image
- **Two stacked global filters**: a retro film look (~48% intensity) + a bokeh look (~28% intensity)
- **A nested/compound clip** of the main footage with:
  - Animated zoom (1.0× → 1.25×) with a vertical pan, via 3 keyframes
  - A color LUT + custom reddish HSL tint
  - A **mirror-style mask** covering the lower half of the frame for a reflection/duplication effect
- **Layered audio**: a music/voice bed, a muted vocal-removed duplicate, a short sync blip from the original camera audio, and a **whoosh SFX** at the first cut

Full breakdown with exact timestamps, keyframe values, effect IDs and mask geometry: **[docs/recipe.md](docs/recipe.md)**.

## How to reproduce it

### 1. Install capcut-cli

```bash
npm install -g capcut-cli
capcut doctor   # verifies Node, ffmpeg/ffprobe, whisper, and finds your CapCut draft folder
```

Repo: **https://github.com/renezander030/capcut-cli**

### 2. Build the intro manually in CapCut

Follow [`docs/recipe.md`](docs/recipe.md) top to bottom — it's ordered as a layer stack (top → bottom) with exact in/out points, so you can recreate each element with your own footage.

### 3. (Optional) Inspect your own project the same way

If you want to extract a recipe from one of *your* CapCut timelines the same way this one was extracted:

```bash
capcut info "<path to your CapCut draft folder>"        # overview: tracks, segment counts, duration
capcut tracks "<draft path>" -H                          # per-track summary
capcut segments "<draft path>" -H                        # every segment with in/out points
capcut segment "<draft path>" <SEGMENT_ID>                # full JSON for one segment (transforms, keyframes, masks, filters)
capcut texts "<draft path>" -H                            # every caption/text with its timing
```

On macOS, CapCut drafts live under:
```
~/Movies/CapCut/User Data/Projects/com.lveditor.draft/<project name>/
```

See `capcut doctor` output for the exact path on your machine, and the [capcut-cli command reference](https://github.com/renezander030/capcut-cli/blob/master/docs/command-reference.md) for every available command.

## Credits

- Recipe extraction tool: [renezander030/capcut-cli](https://github.com/renezander030/capcut-cli) (MIT)
- CapCut / JianYing are trademarks of ByteDance Ltd. This project is unofficial and not affiliated with or endorsed by ByteDance.

## License

MIT — see [LICENSE](LICENSE). The recipe documented here is a description of editing technique (timings, effect names, parameters); it does not include or redistribute any copyrighted media.
