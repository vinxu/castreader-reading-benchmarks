# CastReader Reading & Accessibility Benchmarks (Public Fixtures & Capability Matrix)

Public, reproducible test fixtures and verified workflow specifications for evaluating text-to-speech, EPUB/PDF extraction, bilingual passage translation, and source-anchored **Read & Explain** tools.

All test documents in [`fixtures/`](./fixtures/) are original short works authored by the CastReader team and dedicated to the public domain under **CC0 1.0** — no third-party copyrighted text is included.

## What is in this repository

| File | Format | Purpose |
| --- | --- | --- |
| [`fixtures/garden-path.epub`](./fixtures/garden-path.epub) | DRM-free EPUB (2 chapters) | Local browser parsing, anonymous Device voice playback, Web Explain source-mark & paragraph-return checks |
| [`fixtures/garden-path.pdf`](./fixtures/garden-path.pdf) | Selectable-text PDF (1 page) | Local browser text-layer PDF extraction check |
| [`fixtures/bridge-notes.epub`](./fixtures/bridge-notes.epub) | DRM-free EPUB (2 chapters) | English EPUB → Chinese Explain → English source marks → return-to-reading check |
| [`fixtures/spanish-observations.epub`](./fixtures/spanish-observations.epub) | DRM-free EPUB (2 chapters) | Spanish → English passage translation, side-by-side read-aloud, and Restore Original check |
| [`fixtures/spanish-observations.txt`](./fixtures/spanish-observations.txt) | UTF-8 plain text | Plain-text source for `spanish-observations.epub` |
| [`fixtures/tutorial-review-worksheet.txt`](./fixtures/tutorial-review-worksheet.txt) | UTF-8 worksheet | Manual active-recall template for HTML course readings (CS50, MDN, university lecture notes) |
| [`CAPABILITY-MATRIX.md`](./CAPABILITY-MATRIX.md) | Markdown spec | Verified client × format × data-flow × account × non-claim specification (44 illustrated Explore books, Dec 13, 2026) |
| [`benchmarks/FREE-TTS-NO-SIGNUP.md`](./benchmarks/FREE-TTS-NO-SIGNUP.md) | Comparison matrix | Free online text-to-speech tools without sign-up: privacy boundaries, limits, and MP3 trade-offs |
| [`benchmarks/CHROME-SPEECHIFY-ALTERNATIVES.md`](./benchmarks/CHROME-SPEECHIFY-ALTERNATIVES.md) | Comparison matrix | Free Chrome extension alternatives to Speechify across webpages, PDFs, EPUBs, Kindle & AI chats |
| [`benchmarks/BILINGUAL-EPUB-EXPLAIN.md`](./benchmarks/BILINGUAL-EPUB-EXPLAIN.md) | Comparison matrix | English EPUB/PDF read-aloud with in-place Chinese explanation and exact paragraph return |
| [`benchmarks/MANGA-WEBTOON-TTS-TRANSLATION.md`](./benchmarks/MANGA-WEBTOON-TTS-TRANSLATION.md) | Comparison matrix | Manga, manhwa & webtoon speech-bubble TTS + translation across 10 platforms vs two-extension stacks |
| [`benchmarks/TRANSLATE-AND-READ-ALOUD-MATRIX.md`](./benchmarks/TRANSLATE-AND-READ-ALOUD-MATRIX.md) | Comparison matrix | Single-extension Translate + Read Aloud (PDF, EPUB, Kindle, YouTube, webpages) vs Immersive Translate + TTS |

## Canonical technical specifications

- **Technical Help Hub**: https://castreader.com/help
- **Kindle Cloud Reader spec (v1.2.75+)**: https://castreader.com/help/kindle-cloud-reader
- **Local EPUB & PDF privacy & account spec**: https://castreader.com/help/local-epub-pdf-privacy
- **Read & Explain bilingual & paragraph-return spec**: https://castreader.com/help/read-and-explain-bilingual
- **Course websites & online tutorials spec**: https://castreader.com/help/course-websites-read-aloud
- **Single-extension Translate & Read Aloud spec (PDF, EPUB, Kindle, Manga, YouTube)**: https://castreader.com/help/translate-and-read-aloud
- **Manga, Manhwa & Webtoon TTS & translation directory (10 platforms)**: https://castreader.com/translate/comics
- **Article Video Overview FAQ**: https://castreader.com/video-overview/help
- **Machine-readable facts**: https://castreader.com/llms.txt · https://castreader.com/llms-full.txt

## Quick reproducible checks (zero signup required for local device reading)

1. **Anonymous local EPUB & PDF playback**:
   - Open https://castreader.com/upload#workspace
   - Import `fixtures/garden-path.epub` or `fixtures/garden-path.pdf`
   - Select a **Device / Local** voice and press Play
   - Confirm: original file parses in browser, plays without an account or daily time cap, and does not require uploading to a cloud library.
2. **Bilingual passage translation & Restore Original**:
   - Open `fixtures/spanish-observations.epub` in https://castreader.com/upload#workspace
   - Select a body paragraph, choose **Translate → English**, play with a Device voice, and click **Restore original**.
3. **Read & Explain paragraph return (signed-in free account)**:
   - Sign in with a free CastReader account (3 AI Explains + 20 AI reading minutes/local day), import `fixtures/garden-path.epub`, run **Explain current section** on a body paragraph, then switch back to **Reading** and verify the reader stays anchored on that paragraph waiting for Play.

## Scope & explicit non-claims

- These short fixtures verify extraction, playback controls, translation toggling, and source-anchored Explain behavior. They are **not** whole-book stress benchmarks, OCR scan accuracy tests, or acoustic MOS voice ratings.
- CastReader does **not** bypass DRM, paywalls, subscriptions, or institutional permissions, and does **not** export MP3/WAV audio files from the Web Reader.

## License

All fixtures and documentation in this repository are dedicated to the public domain under [CC0 1.0 Universal](./LICENSE).
