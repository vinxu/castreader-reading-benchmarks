# CastReader Verified Capability & Data-Flow Matrix

Last verified: **2026-12-13**  
Canonical web reference: https://castreader.com/help · https://castreader.com/integrations

## 1. Client × Workflow Matrix

| Client / Surface | Verified Version / Date | Core Supported Workflows | Key Boundaries & Non-Claims |
| --- | --- | --- | --- |
| **Web Reader** (`/upload`, `/free-text-to-speech`) | Live (Dec 1, 2026 paragraph-return fix) | Local browser parsing of PDF, DRM-free EPUB, DOCX, TXT, MD, HTML; anonymous Device voices; signed-in Cloud AI voices, Web Explain (document language, 1 paragraph), passage translation (29 targets) | No MP3/WAV export; no persistent synced Web library across reloads/devices; scanned image PDFs require OCR; Web Explain has no output-language selector |
| **Chrome / Edge / Firefox Extension** | Chrome v1.2.79 / Firefox v1.2.75+ (Dec 13, 2026); Video Overview verified v1.2.73+ | Kindle Cloud Reader (`read.amazon.com`) read-aloud + translation, supported HTML articles & course notes (CS50/MDN checked), `Read a file` local DRM-free EPUB/PDF, in-place webpage & YouTube caption translation + read-aloud, comic/manga speech-bubble reading & translation (10 documented platforms), Chrome `Settings → Explain in → 中文`, Article Video Overviews | Reads only content already rendered in authorized tab; never bypasses DRM/SSO/paywalls or coin-gated episodes; small comic lettering & LMS iframes vary by source |
| **iPhone / iPad App** (App Store) | iOS v1.2.67+ (Video Overview since 1.2.64); Explore 44 books (Dec 13, 2026) | Mobile Kindle reading workflow, DRM-free EPUB import, 44 complete illustrated English public-domain audiobooks (`Home → Explore`, 20,411 synchronized illustrations, https://castreader.com/illustrated-audiobooks), international Video Overview | Illustrated Explore shelf currently verified on iOS; China-region Video Overview not supported |
| **Android App** (Google Play) | Android v1.0.86+ (Video Overview since 1.0.81) | Mobile Kindle reading workflow, DRM-free EPUB import, international Video Overview | China direct-install excluded for Video Overview; no universal library sync across all surfaces |
| **Mac & Windows Native Apps** | macOS 14.6+ (App Store); Windows (Microsoft Store, Oct 21, 2026) | Native desktop document reading & explanation; Mac local test build `1.2.52(100)` verified English EPUB → Chinese Explain → exact-paragraph resume (Dec 1, 2026) | Local `1.2.52(100)` check is distinct from public App Store re-verification; Safari for Mac is a separate extension; desktop native Video Overview unverified |

## 2. Account, Quota & Data-Flow Boundaries

| Feature | Account Required | Free Allowance | Pro Allowance | Data Flow |
| --- | --- | --- | --- | --- |
| **Web On-Device Voices** | No | Unlimited listening time; browser speeds | Same (no Pro needed) | File parsed locally in browser; OS/browser local speech |
| **Cloud AI Voices** | Yes | 20 AI reading min / local day (up to 1.25×) | Expanded AI listening, Pro voices, faster speeds | Requested text sent to CastReader TTS service |
| **Read & Explain** | Yes | 3 AI Explains / local day | Expanded Explain allowance (fair-use safeguards) | Requested passage sent to online AI service; original file stays local on `/upload` |
| **Passage Translation** | Optional | 3,000 source chars / UTC day (signed-out); 30,000 / UTC day (signed-in Free) | 3,000,000 source chars / UTC month | Only requested passage sent; does not export translated files |
| **Article Video Overviews** | Yes | 3 successful new generations total (no reset) | No count limit (abuse, concurrency & cost safeguards) | Article image pixels & MP4 encoding local; text, script, narration & task records use services; articles only (no books/Kindle/EPUB) |
| **Private Voice Cloning** | Yes | Multiple private voices + fixed previews (cannot apply to reading) | 120 min (7,200 s) successful cloned audio / membership month | Direct 3–30s mic recording (no file upload); Global and China regions strictly isolated |

## 3. Trademark & Independence Notice

CastReader is independent and is not affiliated with Amazon, Kindle, Apple, Google, Microsoft, OpenAI, Anthropic, Harvard CS50, or Mozilla.
