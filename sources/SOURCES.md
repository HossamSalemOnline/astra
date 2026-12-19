# Sources and capture log

## e01 · Leon Lin, Cinetic v3 (captured 18 Dec 2026)
| Source | Method |
|---|---|
| [Launch post](https://x.com/LexnLin/status/2133244776971698626) | Apify `xquik/x-tweet-scraper` |
| Replies | Apify `apidojo/tweet-scraper` (conversation and search modes) returned no results at capture time |
| Video (60 s, 720p MP4 + poster) | Downloaded by GitHub Actions from X |
| Launch GIF, Jump example stills | From the creator's repo, downloaded by GitHub Actions |
| [Captions](cinetic-v3-launch.en.vtt) and [credits](cinetic-v3-launch.credits.md) | Copied from the creator's `media` branch |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) README, CHANGELOG, plugin.json, SKILL.md files, docs | git clone, read 18 Dec 2026 |

## Rights
All quoted material belongs to its authors. This hub summarises and links.

## e02 · Leon Lin, TasteSkill v2.6 (captured 18 Dec 2026)
| Source | Method |
|---|---|
| [Launch post](https://x.com/LexnLin/status/2133691072274391499) | Apify `xquik/x-tweet-scraper` |
| Replies | Apify `apidojo/tweet-scraper` returned no results at capture time |
| Video (60 s, 720p MP4 + poster) | Downloaded by GitHub Actions; speech-to-text pass (`tidytools/audio-transcriber`) found no speech |
| Four example screenshots | From the creator's repo (`examples/v2.6/launch`), downloaded by GitHub Actions |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) README, CHANGELOG, SKILL.md files, examples | git clone, read 18 Dec 2026 |

## e03 · Elessar, 20 repos for an anime studio with GPT-6.3 Astra (captured 19 Dec 2026)
| Source | Method |
|---|---|
| [Post](https://x.com/elessarxi/status/2133847046826168372) | Apify `kaitoeasyapi/twitter-x-data-tweet-scraper-pay-per-result-cheapest` (`xquik/x-tweet-scraper` stalled: "Xquik is busy") |
| Replies (5 of 9) | Same actor, search `conversation_id:2133847046826168372`. `apidojo/tweet-scraper` returned no results |
| [Quoted post by @0xg4tsby](https://x.com/0xg4tsby/status/2131856636486504915) | Included in the post capture |
| [X Article: "How to Use GPT-6.3 Astra Without Burning Your Tokens"](https://x.com/i/article/2131826432527708160) | Apify `xquik/x-article-scraper` (markdown + contents blocks), printed in full |
| 10 embedded posts in the article (OpenAI, Matt Shumer, Voxyz, Claire Vo, Jason Liu ×2, Dominik Kundel ×2, Sharif Shameem, sound4movement) | Apify `kaitoeasyapi/…` by tweet ID |
| Media: post video (1080×1350) + poster, article cover, 6 article figures, 5 embedded-post videos (≤1400 px wide variant, to stay under GitHub's 100 MB file limit) + posters | Downloaded by GitHub Actions from X (19 files, listed in `media-manifest.json`) |

Not captured: 4 of the 9 replies (not returned by any scraper), and the two X Articles linked from embedded posts by @dkundel and @sound4movement (links kept).
