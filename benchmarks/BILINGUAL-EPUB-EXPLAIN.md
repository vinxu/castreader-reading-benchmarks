# Bilingual Read-Aloud & In-Place Chinese Explanation for English EPUB / PDF (2026)

Last checked: **2026-12-13**  
License: CC0 1.0 Public Domain  
Canonical reference: https://castreader.com/help/read-and-explain-bilingual · https://castreader.com/read-and-explain · https://castreader.com/help/local-epub-pdf-privacy

> **Problem statement:** English learners and cross-language researchers reading dense English EPUBs or PDFs want to (1) listen aloud to the original English text, (2) get an immediate Chinese explanation of a difficult paragraph while keeping the original English visible, and (3) resume listening at the exact same paragraph without losing their reading position.

## 1. Client & Tool Comparison Matrix

| Tool / Client | EPUB & PDF Read-Aloud | Instant Chinese Explanation of Selected English Paragraph | Keeps Original English Visible + Exact Paragraph Return? | Account / API Key Requirement | Key Verified Boundaries |
| --- | --- | --- | --- | --- | --- |
| **CastReader Chrome Extension (`v1.2.73+`)** | Yes (`Read a file` local DRM-free EPUB/PDF & supported webpages) | **Yes** (`Settings → Explain in → 中文`) | **Yes** (source-marked explanation card; resumes reading position) | Free CastReader account (3 AI Explains/day + 20 AI voice min/day; no BYO API key needed) | Only requested passage sent to online AI service; original file never uploaded |
| **CastReader Mac Native App** | Yes (local DRM-free EPUB & text PDF) | **Yes** (verified in local test build `1.2.52(100)`, Dec 1, 2026) | **Yes** (verified English EPUB → Chinese Explain → source marks → explicit Play resume at exact prior sentence) | CastReader account | `1.2.52(100)` verified on local test build, distinct from public App Store re-verification |
| **CastReader Web Reader (`/upload`)** | Yes (local browser parsing; free Device voices need no account) | Document-language Web Explain (no separate output-language selector on Web yet); separate Passage Translation supports 29 target languages including Chinese | **Yes** (independent paragraph checkpoint fix live Dec 1, 2026; restores exact paragraph and waits for explicit Play) | Local voices: no login; Explain: signed-in (3/day Free); Translation: 3,000 chars/day signed-out, 30,000/day Free | Web Explain does not yet expose an output-language picker; use Chrome Extension or Mac app for native English → Chinese Explain |
| **Koodo Reader** | Yes (desktop/web/mobile) | Yes via Ask AI / AI Translation | Inline/sidebar panel; requires user-supplied LLM API key | Local-first; BYO OpenAI/DeepSeek/Gemini API key for AI Explain | Long TTS sessions rely on system/plugin voices |
| **Readest** | Yes (desktop/web/mobile; Edge TTS & local voices) | Inline bilingual translation (DeepL / custom AI) | Yes (parallel bilingual display) | Local-first; external translation/AI config for deeper explanations | Primarily translation-focused unless paired with custom AI prompts |
| **Readwise Reader** | Yes (cloud TTS) | Yes via Ghostreader AI | Yes (sidebar/inline) | Paid subscription required | Cloud-hosted library (uploads document to Readwise cloud) |

## 2. Reproducible 4-Step Verification Protocol

Test the exact paragraph-return workflow using our CC0 English fixture `../fixtures/bridge-notes.epub` (also hosted at `/samples/reader-check/bridge-notes.epub` on `castreader.com/help`):

1. Open `bridge-notes.epub` in **CastReader Chrome Extension (`Read a file`, `Settings → Explain in → 中文`)** or **CastReader Web Reader (`/upload`)**.
2. Start playback and advance to **Paragraph 5**.
3. Trigger **Explain** on Paragraph 5 (verify source sentence marks remain linked to the original English wording).
4. Close the Explain card and press **Play**: verify playback resumes from the Paragraph 5 checkpoint rather than jumping back to Paragraph 1.
