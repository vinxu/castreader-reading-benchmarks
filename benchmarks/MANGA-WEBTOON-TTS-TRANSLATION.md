# Manga, Manhwa & Webtoon Text-to-Speech & Speech-Bubble Translation Matrix (2026)

Last verified: **2026-12-13** · License: **CC0 1.0 Public Domain**  
Canonical technical references:
- https://castreader.com/translate/comics
- https://castreader.com/blog/manhwa-and-webtoon-text-to-speech-guide
- https://castreader.com/blog/best-manga-readers-with-tts-2026
- https://castreader.com/help/translate-and-read-aloud

## Why ordinary TTS extensions fail on manga, manhwa, and webtoons

On vertical-scroll manhwa and manga viewers (WEBTOON, NAVER WEBTOON, Tappytoon, Lezhin, Toomics, Tapas Comics, MANGA Plus, VIZ Shonen Jump, Twi4), character dialogue is drawn inside image files rather than HTML text nodes. Standard read-aloud extensions skip the artwork completely and narrate navigation menus or user comments.

## 1. Workflow Comparison (Reading & Translating Comics Aloud)

| Approach | Reads Speech Bubbles Inside Images? | Translates Raw JP/KR/EN Bubbles? | Synchronized Audio Without Double-Reading? | Handles Strip / Page Boundaries? | Key Boundaries |
| --- | --- | --- | --- | --- | --- |
| **Generic TTS extension** (Read Aloud / browser SpeechSynthesis) | No (reads HTML menus/comments only) | No | N/A | No | Works only on selectable text web novels / light novels, not comic artwork |
| **OCR overlay translator + separate TTS extension** (e.g., KomaRead / Scan Translator + screen reader) | Yes (via overlay) | Yes | Fragile — TTS frequently loses bubble order or stalls between strip slices | Manual per-image restart common | Two extensions compete over DOM overlays |
| **Mokuro (offline `.mokuro` HTML overlay)** | Yes (Japanese study workflow) | Separate dictionary/translator needed | Not a built-in continuous TTS player | Local folder images | Best for offline Japanese dictionary study, not one-click streaming narration |
| **CastReader Desktop Extension (Chrome / Edge / Firefox)** | **Yes** (`Read image with CastReader`) | **Yes** (`Translate image` across 29 target languages) | **Yes** — native **Read translation** switch + bubble highlight + **Restore original image** | Verified next-image continuation on documented MANGA Plus, WEBTOON, Tapas, Toomics & Twi4 examples | Small furigana, handwritten SFX, and busy-background lettering can be missed; never bypasses paid coins/logins |
| **Dual-track: Web Novel / EPUB edition** (CastReader `/upload` or web-novel routes) | Selectable text (no OCR needed) | Yes (29 targets in `/upload`) | **Yes** (smoothest hands-free binge playback) | Continuous chapter playback | Requires an official novel or DRM-free EPUB edition |

## 2. Documented Platform Guides (10 Comic & Manhwa Viewers)

| Platform | Reading Format | Source Language Notes | Guide URL |
| --- | --- | --- | --- |
| **WEBTOON** | Vertical scroll strips | English lettering; check strip boundary between image slices | https://castreader.com/translate/guides/webtoon-translation |
| **NAVER WEBTOON** | Vertical Korean strips | Hangul lettering inside art; verify tight punctuation against original | https://castreader.com/translate/guides/naver-webtoon-translation |
| **Tappytoon** | Vertical manhwa strips | Tall episode slices; check official novel edition for eyes-closed binges | https://castreader.com/translate/guides/tappytoon-manhwa-translation |
| **Lezhin Comics** | Vertical manhwa strips | Clean white speech balloons read reliably; verify SFX with Restore original | https://castreader.com/translate/guides/lezhin-manhwa-translation |
| **Toomics** | Vertical Korean / EN strips | Stay inside unlocked episode viewer; covers/price tags sit outside dialogue | https://castreader.com/translate/guides/toomics-translation |
| **Tapas Comics** | Vertical scroll comics | Comic edition uses image translation; Tapas novel pages use webpage translation | https://castreader.com/translate/guides/tapas-comic-translation |
| **MANGA Plus** | Horizontal pages & vertical scroll | Pick printed bubble language (EN or JP), not series country of origin | https://castreader.com/translate/guides/manga-plus-translation |
| **VIZ Shonen Jump** | Horizontal spreads | Switch to single-page mode to prevent cross-gutter bubble jumps | https://castreader.com/translate/guides/shonen-jump-viz-translation |
| **Twi4 (ツイ４)** | Vertical 4-koma Japanese | Right-to-left column order; verify furigana and small margin bubbles | https://castreader.com/translate/guides/twi4-manga-translation |
| **xkcd** | Single comic + hover joke | Image translation reads panel text; paste hover text into `/translate/text` | https://castreader.com/translate/guides/xkcd-translation |

## 3. Separate Allowances & Explicit Non-Claims

- **Translation characters** (3,000 source chars/UTC day signed out; 30,000/day signed-in Free; 3,000,000/month Pro) are counted separately from **listening minutes** (free unlimited web device voices; 20 AI listening min/local day signed-in Free).
- CastReader never unlocks coin-gated episodes, bypasses logins/DRM, or exports comic artwork or MP3 audio files.
