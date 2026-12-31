---
name: english-subtitles
description: Use on every video that has Arabic captions. Adds one plain English line under every Arabic subtitle so non-Arabic viewers understand the exact words spoken.
---

# English Subtitles Under Arabic Captions (v3)

Amin's rule: under the Arabic subtitle, show plain English text with no glow and no effects. The English says exactly what the Arabic says.

## Placement and look
- Order in the lower caption block, top to bottom:
  1. Arabic caption line (with the word glow and the letter-by-letter glow rule as usual).
  2. English line directly under it, 24 to 36 px below the Arabic baseline.
- English style: plain white or warm off-white (#F6F0E4) at 92 percent opacity, regular weight of the body font (or a clean Latin sans such as Inter), about 70 to 80 percent of the Arabic caption size, centred, line height 1.25, soft dark shadow only so it reads over light art. **No glow, no highlight, no colour change, no scale, no bounce, no word-by-word effect.**
- Never use the Quran font, never put Arabic diacritics or Quran brackets around English, never put the English line above the Arabic line.
- Do not label it "Translation" on screen. It is a plain subtitle line.

## Wording
- Translate the Arabic caption of that moment, word to word close to the meaning, not free marketing copy.
- Keep it short: one line of up to 36 characters, two lines only when needed, never cut a sentence in half across two captions in a way that confuses.
- Quran and hadith: translate the meaning of the exact shown excerpt, and in `captions.srt` and the description put "Translation of the meaning" beside it. On screen the plain line is enough, under the verse card.
- No additions, no promises, no words the Arabic does not say. If the Arabic uses an honorific (صلى الله عليه وسلم), put it in English as "peace be upon him" once on first mention and use "the Prophet" after.
- Names of surahs and collections in English: "Surah Ibrahim", "Sahih al-Bukhari". Keep the same form everywhere.
- English spelling and punctuation: check with a spell check. No em dashes. End a full sentence with a period only when the Arabic sentence ends there.

## Sync and glow boundaries
- The English line is tied to the same caption cue as the Arabic: it appears with the Arabic and disappears with it. No fade-in animation beyond 0.2 s soft fade with the caption.
- The English line never glows, moves or scales at any time.
- The English line is part of the SRT as a second line under the Arabic line.

## QA (in `qa-report.md`)
- [ ] Every caption cue has an English line that matches the Arabic of that cue.
- [ ] The English is plain: no glow frame, no highlight, no colour change. Check 6 frames across the video.
- [ ] It fits inside the safe area above the bottom 320 px, is not covered by platform buttons, and does not cover a face.
- [ ] Spelling and punctuation checked; no em dashes; no extra claims.
- [ ] SRT contains both languages for every cue.
