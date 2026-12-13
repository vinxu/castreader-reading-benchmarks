# Free Online Text-to-Speech Without Sign-Up: Verified Capability & Privacy Matrix

Last checked: **2026-12-13**  
License: CC0 1.0 Public Domain  
Canonical reference: https://castreader.com/free-text-to-speech · https://castreader.com/help/local-epub-pdf-privacy · https://castreader.com/blog/best-free-text-to-speech-tools-2026

> **Scope & methodology:** This matrix compares publicly documented free-tier boundaries and data-handling models for common browser text-to-speech workflows. It is not a subjective voice-quality leaderboard. CastReader authored this repository; third-party tool limits reflect public vendor pages checked November–December 2026 and should be re-verified on each vendor's site before production use.

## 1. No-Sign-Up Capability Matrix

| Tool / Workflow | Account Required for Free Listening? | Processing / Privacy Boundary | Formats Supported Without Sign-Up | Free Allowance Boundary | MP3 / WAV Export? |
| --- | --- | --- | --- | --- | --- |
| **CastReader Web (`/free-text-to-speech` & `/upload`)** | **No** (for Device / Local voices) | **Local in-browser parsing** for pasted text, DRM-free EPUB, text PDF, DOCX, TXT, MD, HTML; local OS/browser speech keeps text on-device | Pasted text (up to 3,000 chars on `/free-text-to-speech`); full DRM-free EPUB/PDF/DOCX/TXT/MD/HTML on `/upload` | **Unlimited listening time** on local Device voices (no login); optional sign-in adds 20 min/day Cloud AI voices & 3 Explains/day | No (listening tool only) |
| **Microsoft Edge Built-In Read Aloud** | No | Built into Edge; online Neural voices send page text to Microsoft cloud, local OS voices stay local | Open webpages, browser-opened text PDFs | Unlimited inside Edge desktop/mobile | No |
| **Chrome Built-In Reading Mode** | No | Built into Chrome side panel; strips page layout | Supported web articles, browser-opened text PDFs | Unlimited inside Chrome | No |
| **TTSReader** | No (basic browser voices) | Uses browser speech synthesis for basic voices; premium AI voices require login | Pasted text, PDFs, classic texts | Unlimited basic voices; premium voices gated | Limited / separate plan |
| **NaturalReader Web** | Optional for basic demo; account for higher tiers | Cloud synthesis for Plus/AI voices | Pasted text, PDFs, documents | Unlimited basic voices; daily cap on premium AI voices | Paid tiers |
| **Unlimited TTS** | No | Local in-browser AI model download after initial model fetch | Pasted text & document imports | Unlimited local generation after model load | Yes (MP3/WAV) |

## 2. Reproducible Verification Protocol (Using Included CC0 Fixtures)

Anyone can verify CastReader's zero-account local boundary in 60 seconds:

1. Open `https://castreader.com/free-text-to-speech#read-this-tool` in a private/incognito browser window (signed out).
2. Paste `../fixtures/spanish-observations.txt` (or any English passage under 3,000 characters), leave a **Device / Local** voice selected, and open browser DevTools → Network tab.
3. Click **Play**: verify audio plays with zero sign-up prompt and no document upload to CastReader TTS endpoints.
4. For longer files, open `https://castreader.com/upload#workspace` (or `https://castreader.com/epub-to-audio-reader#workspace`) signed out, drop `../fixtures/garden-path.epub` or `../fixtures/garden-path.pdf`, and verify local parsing + Device voice playback with no file upload.

## 3. Explicit Non-Claims

- CastReader Web Reader does **not** export MP3 or WAV audio files.
- CastReader Web Reader does **not** persist an account-free synced cloud library across browser reloads or devices.
- Scanned image-only PDFs require OCR before speech extraction.
- CastReader Cloud AI voices (20 free min/local day) and Read & Explain (3 free Explains/local day) require signing in and transmit only the requested passage to online services.
