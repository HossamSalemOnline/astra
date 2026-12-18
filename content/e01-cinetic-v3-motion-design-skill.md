# Cinetic v3: a motion design skill for Codex and Claude Code

- **Author:** Leon Lin ([@LexnLin](https://x.com/LexnLin)), creator of [Cinetic](https://github.com/Leonxlnx/cinetic)
- **Posted:** Wed 16 Dec 2026, 16:56 UTC
- **Source:** https://x.com/LexnLin/status/2133244776971698626
- **Stats at capture (18 Dec 2026):** 606,012 views · 6,206 likes · 269 reposts · 80 quotes · 136 replies · 8,579 bookmarks
- **Captured via:** Apify (`xquik/x-tweet-scraper`). The launch film's captions, credits and the Cinetic repo were read directly from GitHub. The t.co link expands to the video itself.

## The launch film

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/astra/main/docs/media/e01-cinetic-v3-launch.mp4"><img src="../docs/media/e01-cinetic-v3-launch.gif" width="720" alt="Cinetic v3 launch film: a wall of moving pictures folds into the Cinetic mark"></a><br>
<sub>▶ 60 s, 16:9, with narration and music · <a href="https://raw.githack.com/HossamSalemOnline/astra/main/docs/media/e01-cinetic-v3-launch.mp4">MP4 (720p)</a> · <a href="https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4">original 1080p60 (94 MB, creator's repo)</a> · <a href="../sources/cinetic-v3-launch.en.vtt">captions</a> · <a href="../sources/cinetic-v3-launch.credits.md">credits</a></sub></p>

The whole film was made with Cinetic Studio from prompts.

## Full post text (verbatim)

Meet Cinetic v3, a motion design skill for Codex and Claude Code.

## Full film transcript (from the official captions)

| Time | Narration and sound |
|---|---|
| 00:00 | *[Click. A ball bounces over a funk beat.]* |
| 00:03 | Every film you see here started with a prompt. |
| 00:06 | Meet Cinetic v3, the motion design skill for coding agents. |
| 00:10 | Just say, "Make the word jump." "And when it lands, add a splash of color." |
| 00:15 | Whether you're launching a new product, demonstrating a feature like text wrapping, or sharing a quick update, Cinetic can turn a few lines of text into a finished film. |
| 00:27 | For an explainer, try this. Why don't we see an eclipse every month? |
| 00:31 | Cinetic writes the script, animates the tilt of the Moon's orbit, and times each cut to the music. |
| 00:38 | Listen. *[Ice cracks. A burner roars.] [Neon buzzes. Water splashes.]* |
| 00:44 | You get the source code, too. One word changes the ink. |
| 00:47 | Use the Cinetic plugin in Codex or Claude Code. |
| 00:50 | **It works best with Astra 6.3, Opus 5.5, or Fable 5.2.** |
| 00:57 | *[Three notes ring out.]* |

> **Why it's in this hub:** the creator names **Astra 6.3** first among the models Cinetic works best with, alongside Opus 5.5 and Fable 5.2. The credits note that the model list reflects his preferences.

## Replies

The reply scraper returned no results for this thread when it was captured on 18 Dec 2026 (136 replies are shown on X). They can be added on the next capture.

---

## What Cinetic v3 is

Source: [github.com/Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · **MIT licence** · v3.0.0 (16 Dec 2026)

A motion design skill for coding agents. Give your agent a brief for a launch, a feature demo, a product update or an explainer. **Cinetic Studio** helps it write the script, animate the artwork, cut to music and check the export. **You get the film and the code to change it.**

| | |
|---|---|
| **Two skills** | `cinetic-studio` (v3, new films, works with any renderer) and `cinetic` (the Cinetic 2 Remotion kit, for existing projects) |
| **Default output** | 1920×1080 at 60 fps, with music and sound design |
| **Default lengths** | 16–22 s for one feature, 20–28 s for an update, 22–32 s for a launch, 25–38 s for a visual explainer |
| **Needs** | Python 3.10+ and FFmpeg (libx264, ffprobe) for the local tools |
| **Best models** | Astra 6.3, Opus 5.5, Fable 5.2 (per the launch film) |

### Install (verbatim from the README)

Pick **one** method.

**Standalone skill:**
```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```
Or copy [`skills/cinetic-studio`](https://github.com/Leonxlnx/cinetic/tree/main/skills/cinetic-studio) into your agent's skills folder. The [v3 release](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0) has the same folder as a ZIP and a `.skill` file.

**Claude Code plugin** (run one at a time inside Claude Code):
```text
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

**Codex CLI plugin:**
```sh
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

**Local rendering tools** (in the film project's Python environment):
```sh
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```

### Example briefs (verbatim)

> Use $cinetic-studio to make a 20-second feature film for our translator. Show how the same invitation changes when you write to a friend instead of a new client. Deliver the movie with music, sound effects, credits and editable source.

> Use $cinetic-studio to explain why we don't see a solar eclipse every month. Show me what the Moon's shadow does. Make the answer clear without sound.

> Use $cinetic-studio to make a launch film for our page editor. Use the river in our brochure to show how the new text wrap works.

Studio can start with no reference. If you have one, tell the agent which moment to study; it compares timing and movement in local files while building original artwork.

### The "one word changes the ink" edit (00:46)

In the [Jump example](https://github.com/Leonxlnx/cinetic/tree/main/examples/jump), change `ink = "Cobalt"` to `ink = "Coral"`, render one frame to check the palette, then watch the word jump and scatter ink across the page.

| Cobalt | Coral | Lagoon |
|:---:|:---:|:---:|
| <img src="../docs/media/e01-jump-cobalt.webp" width="240"> | <img src="../docs/media/e01-jump-coral.webp" width="240"> | <img src="../docs/media/e01-jump-lagoon.webp" width="240"> |

Also in the repo: the [launch edit map](https://github.com/Leonxlnx/cinetic/tree/main/examples/launch) (rehearse the copy, step through a handoff, hear where the drawing hits the paper) and a [four-second loop](https://github.com/Leonxlnx/cinetic/tree/main/examples/loop).

### Inside v3

| Creative decision | What Studio gives the agent |
|---|---|
| What should move first? | Launch direction and a timed script rehearsal |
| What stays in place through a cut? | Lettering and motion with measured baselines, outlines and spacing |
| How can one shot become another? | **Eight compositing effects:** resolution cut, advancing matte, open a seam, moving bands, ink transfer, focus, passing images, light on contact |
| Which score works with the picture? | A local listening room to match levels, switch tracks and check effects alone |
| Where does the edit slow down? | Pace review (`tempo.py`), side-by-side playback and export checks |

**Preview the effects** from a checkout (writes to `out/`):
```sh
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```

### How Studio directs a film (from `SKILL.md`)

- **Open the effects toolbox before storyboarding.** Start in action: the first two seconds need a visible change specific to the subject.
- **Pick the treatment by brief:** launch or ad, update or feature, visual article, walkthrough, fictional product, storyboard review, or edit review. Each has its own guide.
- **Earn the running time.** Cut from the content and the music; never stretch a demo or speed up a finished film.
- **No reference?** Sketch three very different first two seconds (open on the outcome, an interrupted action, or an input detail that becomes the whole frame) and pick the most specific one.
- **One visual rule,** developed in different ways, with at least one memorable motion either side of the midpoint.
- **Score before locking picture.** Audition several licensed tracks, compare the best two at matched loudness, then recut around the winning phrase.
- **Master for web** near −15 to −14 LUFS and below −1 dBTP; leave a clean 1–1.5 s still ending.
- **Review from the exported file,** muted at phone width first, then with sound.

### Version history in brief

- **v2.0.0 (29 Nov 2026):** a rework built on "direction, not effects": a Remotion kit, a library of 192 motion pieces in nine categories, and `frames.mjs` checks that fail a film with too many still frames.
- **v3.0.0 (16 Dec 2026):** one portable Studio folder that works with any renderer, eight compositing tools, type in motion, sound and picture together, and export review.

### Licence and credits

Code is MIT. The film uses CC-licensed music (Grumplefunk, *All Out*) and recordings, NASA and USGS imagery, and a narration made locally with Kokoro-82M stock voices. The full credits are saved in [`sources/cinetic-v3-launch.credits.md`](../sources/cinetic-v3-launch.credits.md). Images, recordings, fonts and product marks keep their own terms.

## Links

| | |
|---|---|
| Repo | https://github.com/Leonxlnx/cinetic |
| v3 release | https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0 |
| Studio skill | https://github.com/Leonxlnx/cinetic/blob/main/skills/cinetic-studio/SKILL.md |
| Field guide | https://github.com/Leonxlnx/cinetic/blob/main/docs/studio.md |
| Changelog | https://github.com/Leonxlnx/cinetic/blob/main/CHANGELOG.md |
| Creator on X | https://x.com/LexnLin |
