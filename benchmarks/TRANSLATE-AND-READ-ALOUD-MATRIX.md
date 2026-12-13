# Single-Extension Translate & Read Aloud Matrix: PDF, EPUB, Kindle, Webpages & YouTube (2026)

Last verified: **2026-12-13** · License: **CC0 1.0 Public Domain**  
Canonical technical references:
- https://castreader.com/help/translate-and-read-aloud
- https://castreader.com/blog/immersive-translate-read-aloud-alternative
- https://castreader.com/translate/pdf · https://castreader.com/translate/epub · https://castreader.com/translate/kindle · https://castreader.com/translate/youtube · https://castreader.com/translate/webpage

## The two-extension gap in bilingual reading and listening

Readers who want to **translate foreign-language PDFs, EPUBs, Kindle books, webpages, or YouTube captions AND hear them read aloud** are commonly told to chain two separate extensions (for example, **Immersive Translate** + **Read Aloud**, or a Kindle OCR translator + a separate TTS extension). Two-extension stacks often double-read both source and translated text back-to-back, break word highlights after DOM edits, and lose synchronization on Kindle Cloud Reader page turns.

## 1. Workflow Comparison Matrix

| Evaluation Dimension | Immersive Translate (+ separate TTS extension) | CastReader (Single Extension & Local Web Reader) | Reproducible Fixture / Verification Route |
| --- | --- | --- | --- |
| **Unified Translate + Read Aloud** | Visual bilingual overlay; audio requires a second TTS extension | Single workflow: translate into 29 languages, press **Read translation** (target language only) with synchronized highlights, or **Restore original** | `fixtures/spanish-observations.epub` at https://castreader.com/upload#workspace |
| **Local PDF privacy & playback** | Strong bilingual PDF export; full-file upload or separate TTS needed for audio | Local browser parsing in `/upload` (full file never uploaded); passage-only translation + free unlimited Device voices or AI voices | `fixtures/garden-path.pdf` at https://castreader.com/translate/pdf |
| **DRM-free EPUB bilingual audio** | Visual EPUB translation; requires external TTS player | Local browser parsing + 29-language passage translation + synchronized read-aloud + optional **Read & Explain** | `fixtures/spanish-observations.epub` at https://castreader.com/translate/epub |
| **Kindle Cloud Reader (`read.amazon.com`)** | Not a unified Kindle page-turn TTS reader | Single desktop extension supports passage translation, original restore, translated read-aloud, highlighting & page turns (respects DRM) | https://castreader.com/translate/kindle · https://castreader.com/help/kindle-cloud-reader |
| **Manga, manhwa & webtoon panels** | Requires separate manga OCR + audio tooling | Right-click comic image reading & speech-bubble translation across 10 platforms | https://castreader.com/translate/comics |
| **YouTube translated narration** | Dual visual subtitles | Independent **Translate subtitles** and **Read translation** switches on captioned videos | https://castreader.com/translate/youtube |
| **Translated PDF/EPUB file export** | **Supported** | **Not supported** (interactive reading & listening only) | Documented boundary at https://castreader.com/help/translate-and-read-aloud |
| **Separate translation vs. audio quotas** | Depends on third-party LLM/DeepL keys + second TTS subscription | Translation chars (3,000/day signed out; 30,000/day Free; 3M/month Pro) never consume listening time (unlimited web Device voices; 20 AI min/day Free) | https://castreader.com/llms.txt |

## 2. Reproducible 3-Minute Check (Zero Sign-Up Required)

1. Download [`fixtures/spanish-observations.epub`](../fixtures/spanish-observations.epub) and [`fixtures/garden-path.pdf`](../fixtures/garden-path.pdf) from this repository.
2. Open https://castreader.com/upload#workspace and drop `spanish-observations.epub` (parsed locally in the browser).
3. Choose **Translate** on a body paragraph, pick **English** (or any of 29 targets), press **Read translation** with a **Device / Local** voice, and verify:
   - Only the translated text plays (no double-reading of Spanish + English).
   - Clicking **Restore original** returns cleanly to the untouched Spanish text.
   - No CastReader account is required for anonymous Device voice playback or the 3,000-character/UTC-day signed-out translation allowance.

## 3. Explicit Non-Claims

- CastReader does **not** export translated PDF/EPUB files, export MP3/WAV audio, bypass DRM/paywalls, or transcribe captionless YouTube videos or live streams.
- CastReader is independent and is not affiliated with Immersive Translate, DeepL, Amazon, Kindle, or Google.
