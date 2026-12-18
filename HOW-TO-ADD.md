# How a new link becomes an entry

Send Claude the link and say "add this to Astra". This file records the steps so the result is always the same.

1. **Capture.** X posts: Apify (`xquik/x-tweet-scraper`; replies via `apidojo/tweet-scraper`). YouTube: `johnvc/YoutubeTranscripts`. Sites and repos: normal fetch or clone, Apify if blocked. Follow every linked repo, doc and embedded post.
2. **Write the entry** as `content/eNN-short-title.md`: verbatim post, transcript if the video speaks, what the linked tool is, install commands copied exactly, links.
3. **Register it** in `sources/entries.json` and its media in `sources/media-manifest.json`.
4. **Log the sources** in `sources/SOURCES.md`.
5. **Push.** The workflow downloads the media into `docs/media/` and rebuilds the README and the website.
