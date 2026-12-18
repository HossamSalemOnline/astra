# TasteSkill v2.6: better layouts, a copywriting skill and clean designs

- **Author:** Leon Lin ([@LexnLin](https://x.com/LexnLin)), creator of [Taste Skill](https://github.com/Leonxlnx/taste-skill) and [Cinetic](e01-cinetic-v3-motion-design-skill.md)
- **Posted:** Thu 17 Dec 2026, 22:29 UTC
- **Source:** https://x.com/LexnLin/status/2133691072274391499
- **Stats at capture (18 Dec 2026):** 145,245 views · 2,808 likes · 132 reposts · 8 quotes · 58 replies · 4,065 bookmarks
- **Captured via:** Apify (`xquik/x-tweet-scraper`). The Taste Skill repo was read directly from GitHub. All t.co links expanded.

## The launch film

<p align="center"><a href="https://raw.githack.com/HossamSalemOnline/astra/main/docs/media/e02-tasteskill-2-6.mp4"><img src="../docs/media/e02-tasteskill-2-6-poster.jpg" width="720" alt="TasteSkill v2.6 launch film"></a><br>
<sub>▶ 60 s, 16:9 · <a href="https://raw.githack.com/HossamSalemOnline/astra/main/docs/media/e02-tasteskill-2-6.mp4">MP4 (720p)</a> · music only, no voiceover (checked with a speech-to-text pass)</sub></p>

## Full post text (verbatim, links expanded)

Today I'm releasing TasteSkill v2.6

Way better layouts, a copywriting skill and clean designs.

https://github.com/Leonxlnx/taste-skill

## Replies

The reply scraper returned no results for this thread when it was captured on 18 Dec 2026 (58 replies are shown on X).

---

## What Taste Skill is

Source: [github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) · [tasteskill.dev](https://tasteskill.dev) · **MIT licence** · v2.6.0 (17 Dec 2026)

**Taste Skill 2.6 helps your coding agent design and build websites, portfolios and dashboards.** Give it a brief and your assets. It picks a layout, writes the copy and checks the result in a browser.

| | |
|---|---|
| **Two skills** | `design-taste-frontend` (design, build or critique sites, landing pages, portfolios and dashboards) and **new** `taste-copywriting` (web and interface copy in plain language; works on its own) |
| **Needs** | Node 22+ and Chrome, Edge or Chromium. No account, API key or global install. |
| **Works with** | Any stack: React, Vue, Svelte or plain HTML. It keeps your existing design system. |
| **Also from Leon** | [TasteCode](https://tastecode.dev): Taste Skill as a free, open-source desktop app with a design agent built in |

### Examples from the launch film

| Rimshot | Tracewell |
|:---:|:---:|
| <img src="../docs/media/e02-rimshot.webp" width="360"> | <img src="../docs/media/e02-tracewell.webp" width="360"> |
| **Late Rally** | **Haus August** |
| <img src="../docs/media/e02-late-rally.webp" width="360"> | <img src="../docs/media/e02-haus-august.webp" width="360"> |

The prompts behind them (verbatim):

| Project | Prompt |
|---|---|
| **Rimshot** | Build a drum machine I can play immediately. Let me change a beat while it loops and save my version as a WAV file. |
| **Tracewell** | Show a developer why a request took 1,200 ms. Let them shorten one step and see whether the response comes back sooner. |
| **Late Rally** | We run a Friday table tennis night in Manchester. Turn the event poster into a site that helps a first-time visitor plan the evening. |
| **Haus August** | *(written in German)* Design a website for our guesthouse in Bad Aussee. We have three rooms. Show the house first, then let guests find a room and the price for their stay. |

### Install (verbatim from the README)

**Any agent (via `npx skills`):**
```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```
For the copywriting skill alone, use `--skill taste-copywriting`.

**Claude Code plugin** (inside Claude Code):
```
/plugin marketplace add Leonxlnx/taste-skill
/plugin install taste-skill@taste-skill
```
On claude.ai: **Customize > Plugins > Manage marketplaces**, add `https://github.com/Leonxlnx/taste-skill`, then install taste-skill.

**Codex plugin:**
```bash
codex plugin marketplace add Leonxlnx/taste-skill
codex plugin add taste-skill@taste-skill
```

**Pi Agent:**
```bash
pi install git:github.com/Leonxlnx/taste-skill
```

**Downloads (v2.6.0):** [design skill + writing guide](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/design-taste-frontend-2.6.0.zip) · [writing only](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/taste-copywriting-2.6.0.zip) · [two interactive demos](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/taste-demos-2.6.0.zip) · [SHA-256 checksums](https://github.com/Leonxlnx/taste-skill/releases/download/v2.6.0/SHA256SUMS.txt)

### Example prompt (verbatim)

> Use Taste Skill to build a site for our Friday table tennis night in Manchester. Show first-timers when to come and what to bring. Make it easy to book from a phone. Use the poster I attached.

### How 2.6 works

1. **Give it the job and the material.** A studio booking dashboard and a site selling the same studio need different designs.
2. **Write the first sentence before the layout.** Keep the heading and its explanation together, prices with their terms, and controls with the result they change.
3. **Pick one direction.** The style selector samples up to twelve ideas from **56 site and 20 dashboard directions** and proposes about five.
4. **Check it in a real browser** at desktop and phone width, including enlarged fonts at 320 px.

### Built-in design tools (run from your project)

| Tool | What it does |
|---|---|
| `look.mjs` | Previews your images, fonts and video clips; tests crops so the subject stays in frame at five screen sizes |
| `layout.mjs` | Tries your title on a photo in eight placements |
| `style.mjs` | Picks a design direction from the brief and material; `--start` writes a starter opening, `--type` picks fonts |
| `sign.mjs` | Draws an original wordmark in four alphabets, with an offline editor |
| `cast.mjs` | Turns a short name into chrome, lacquer, glass or wool lettering |
| `button.mjs` | Designs the main button; its shape fits the label (a ticket stub bends, a file slides into a tray, a route opens a map) |
| `paint.mjs`, `gradient.mjs`, `ink.mjs` | Colour palettes, gradients and two-ink prints built from your own picture |
| `aperture.mjs` | Reveals a room through its windows as a scroll transition |
| `rates.mjs` | Compares counts and rates in a dashboard |

Example (verbatim):
```bash
node "<skill>/scripts/look.mjs" --assets images
node "<skill>/scripts/style.mjs" portfolio "Alpine photo essays for magazine editors" --media photo
node "<skill>/scripts/sign.mjs" "Haus August"
```

### What's new in 2.6 (from the changelog, condensed)

- **New Taste Copywriting skill**, also bundled into the design skill as its writing guide.
- **Better layouts:** contact sheets to compare openings (`style.mjs --sheet`), smarter line breaks, short phone navigation that folds crowded menus.
- **New tools:** `sign.mjs` wordmarks, `cast.mjs` material lettering, `ink.mjs` two-ink prints, `rates.mjs` dashboard comparisons.
- **Buttons that fit the action:** shaped treatments as plain CSS, plus `button.mjs` to preview one.
- **Typography:** `--type` chooses a heading font for the subject (Anybody, Bricolage Grotesque, Anton, Tenor Sans, Jost); serif only on request.
- **Stricter checks:** 320 px layouts with larger fonts, clipped labels and broken numbers flagged.

Upgrading from 2.5.1? The skill name stays `design-taste-frontend`; 2.5 kit projects need the full repository.

### Older skills moved

`high-end-visual-design`, `minimalist-ui`, `industrial-brutalist-ui`, `gpt-taste` and others now live in [taste-skill-classics](https://github.com/Leonxlnx/taste-skill-classics); image-generation skills in [imagegen-skills](https://github.com/Leonxlnx/imagegen-skills).

## Links

| | |
|---|---|
| Repo | https://github.com/Leonxlnx/taste-skill |
| v2.6.0 release | https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0 |
| Website | https://tasteskill.dev |
| TasteCode desktop app | https://tastecode.dev |
| Changelog | https://github.com/Leonxlnx/taste-skill/blob/main/CHANGELOG.md |
| Copywriting skill | https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-copywriting/SKILL.md |
