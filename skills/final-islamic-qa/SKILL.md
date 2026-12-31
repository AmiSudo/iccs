---
name: final-islamic-qa
description: Final frame-by-frame religious, textual, spelling, pronunciation, glow, subtitle, timing and ethical check of a rendered video before it goes to a human reviewer.
---

# Final Islamic QA (v3)

Run this on the rendered video, not on the draft. Attach results to `qa-report.md`. A qualified human still gives the final sign-off. Do not pass a check by memory: look at the frames and the audio.

## A. Text accuracy (check in the frames, not the files)
For each verse or hadith shown or spoken:
- [ ] Arabic in the video matches `sources.json` character for character, including every diacritic.
- [ ] Reference on screen is right and present for the whole quote and at least 2 s after: surah name and ayah («سورة الأحزاب · ٤١»), or collection and number («رواه مسلم · ٢٦٩٤»).
- [ ] The verse is not cut in a way that changes its meaning.
- [ ] Translation or explanation, if any, is labelled and is not inside the Quran text styling.
- [ ] Honorifics are written correctly and placed outside quotations.
- [ ] Captions match the voiceover word for word. No missing words, no extra words.
- [ ] Every caption cue has a plain English subtitle that says exactly what the Arabic says. No glow on it, no highlight, inside the safe area.

## B. Arabic spelling, diacritics and pronunciation (every word on screen and in the audio)
Read every Arabic word on screen — captions, titles, chips, labels, closing line — once at normal speed and once letter by letter:
- [ ] No spelling mistakes: همزات, تاء مربوطة/مفتوحة, ألف مقصورة/ممدودة, missing or extra letters.
- [ ] Every word of the narration is vocalised; quoted text keeps its full source diacritics.
- [ ] No Latin punctuation inside Arabic, no split Arabic word across lines, no broken shaping or reversed letters.
- [ ] The narration audio pronounces the words the same way the text is written (case endings, التشكيل). Note any word heard wrong for regeneration.
- [ ] The name «اللَّه» has shadda and fatha everywhere it is written. No bare «الله» in narration, captions, chips or titles.
- [ ] Every alignment segment text equals the vocalised script text. Any word heard wrong is a HARD STOP: regenerate before rendering.

## C. Meaning accuracy
- [ ] Every claim spoken maps to a `verified` claim.
- [ ] Explanation does not add to the source.
- [ ] No ruling (fatwa) is given, no person judged, no sect attacked.
- [ ] No promise of reward, forgiveness, wealth or protection beyond the source.
- [ ] Hook is honest and is fully paid off in the video.
- [ ] Disputed points, if any, are worded as disagreement and approved.

## D. Visual rule check (view each scene)
- [ ] No prophet or messenger in any form.
- [ ] No identifiable companion and no invented actions for them.
- [ ] No depiction of Allah, angels, jinn, Paradise, Hell, the grave or the unseen as literal scenes.
- [ ] No AI-generated Quranic calligraphy or distorted Arabic in any image.
- [ ] No invented historical costumes or buildings presented as factual.
- [ ] Nothing comic, scary or disrespectful about sacred topics.
- [ ] Any symbolic metaphor is clearly symbolic and not claimed as reality.
- [ ] Characters are clearly ordinary modern anonymous people.

## E. Glow and sync (v3, strict)
- [ ] For **every** caption word on screen: read the time at its midpoint from the token map, then look at the rendered frame near that time. The glowing word must be that word. Run this for every word pooled from at least 4 cues (one plain cue, one ayah, one hadith, one closing). Any mismatch is a fail.
- [ ] Also view 18 or more frames across the video and confirm the glow sits on the spoken word, including the space between two words (no word glows in a gap).
- [ ] Finished words stay bright, upcoming words stay dim; one glow at a time. The glow is never on a neighbour word, never between two words.
- [ ] Short words glow letter by letter where character timings exist; nothing flashes.
- [ ] The English subtitle never glows or moves.
- [ ] If any timing was estimated, it is written in the report as estimated, not real.

## F. Audio
- [ ] Voice is clear Arabic MSA, no dialect.
- [ ] Quran verse pronunciation reviewed by a qualified person (or a real recitation is used).
- [ ] No music unless approved and licensed; no imitation of a real person's voice.
- [ ] No clipping, noise, cut words or awkward silence.

## G. Presentation and retention
- [ ] Duration 45.00–60.00 s, 1080×1920, 30 fps.
- [ ] Scenes are cinematic and not flat: at least 5 depth layers, light and shadow, a named camera move, and motion in every 2 seconds. A static slide look is a fail. View all scenes and write one line per scene on what moves.
- [ ] First 2 seconds show the hook, with a real character moment and motion. No slow greeting, no bare text card.
- [ ] A turn or re-hook near the middle; no still frame longer than 5–6 s.
- [ ] Arabic text readable on a small phone, inside safe areas, not covered by platform buttons.
- [ ] English subtitle readable and plain, inside safe areas, not covering a face.
- [ ] Sources appear in the description; on-screen references legible for the whole quote plus 2 s.
- [ ] Title and cover are honest and not clickbait.

## Verdict
Write one of:
- **READY FOR HUMAN REVIEW** with the list of checks passed.
- **NEEDS FIX** with each failed item, the scene/time and the exact change needed.

Never mark a failed check as passed. Never sign off with "probably fine". If you could not view a scene or hear a part, write "not checked" and why.
