# Sparkle Cleaner

Chrome and Firefox extension that removes the visible Gemini / Flow sparkle watermark from your own images and videos. Runs 100% locally. MIT licensed.

- `src/` — the Chrome extension (load this folder via chrome://extensions → Load unpacked)
- Firefox 140 or newer — download `SparkleCleaner-<version>-firefox.zip` from Releases, then about:debugging → This Firefox → Load Temporary Add-on. It is not signed by Mozilla, so Firefox removes it on restart
- `update.json` — the update feed the extension's *Apply update* button reads
- Releases — zipped builds; each release's SHA-256 is recorded in `update.json`

Update feed URL for the extension's **Updates** panel:

```
https://raw.githubusercontent.com/harshalproducer-gif/sparkle-cleaner/main/update.json
```
