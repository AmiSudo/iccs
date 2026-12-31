---
name: shorts-editor
description: Assemble the approved audio, visuals and Arabic captions into a clean 45–60 second vertical MP4 and run technical QA.
---

# Shorts Editor (v3)

## Inputs
Approved script, approved voiceover, approved storyboard and assets, channel style, fonts with licenses.

## Edit rules
1. Build a 45.00–60.00 s timeline at 1080×1920, 30 fps. Keep narration at a natural pace.
2. Sync every scene to the meaning of the words being said.
3. Captions come from the approved script, typed from it, not from auto speech recognition. Break into 3–6 word lines, 1–2 lines per screen, timed from the real audio timestamps in `timing.json`. Add the word-by-word glow: the spoken word glows while spoken, letters glow for short words when character timings exist. Never guess word times by length when real timestamps exist, and say so in QA if any time is estimated.
4. Check Arabic captions: RTL order, connected letters, correct spelling and diacritics, no split words, no Latin commas inside Arabic. Read every on-screen word letter by letter against `script.md`.
4b. Under the Arabic caption, draw the plain English subtitle line (no glow, no effects, plain white, smaller). Same cue timing as the Arabic line. Say exactly what the Arabic says. See `skills/english-subtitles/SKILL.md`.
4c. Build the glow token map from `timing.json` and `timing-segments.json` (see `skills/video-animation/SKILL.md`). Never compute glow from line percentage. Before the final render, run the glow self-check: for every word, at its midpoint the active token in code equals that word. It must pass 100 percent.
5. Keep all text inside the safe area: at least 180 px from the top and 320 px from the bottom in a 1080×1920 frame (so the platform buttons do not cover it).
6. Verse and hadith overlay: exact verified text, clear source chip (surah and ayah, or collection and number) visible the whole time and at least 2 s after, calm entrance, enough time to read (at least 3 seconds for a full verse), word glow following the narration without moving any letter.
7. No music unless the owner approved a specific licensed track. Subtle approved sound effects only.
8. Transitions: the approved style only. No flashy packs.
9. Export: MP4, H.264 high profile, yuv420p, AAC 192 kbps stereo 48 kHz, 30 fps, faststart. No watermark other than the owner's own logo.
10. Keep the project file or the render script so the video can be rebuilt.

## Render honesty
- Run the render. Check the exit code and the output file.
- Measure the result with a tool (duration, resolution, fps, audio stream). Paste the numbers in the QA report.
- If the render fails or no renderer exists, report it. Never create an empty or placeholder MP4.

## Technical QA (`qa-report.md`)
- File path, size, duration, resolution, fps, video and audio codecs. PASS/FAIL each.
- Watch or sample-check the whole video: first 3 seconds, every scene change, every text overlay, last 3 seconds.
- Check: black frames, frozen frames, glitches, wrong scene order, missing audio, clipping, off-sync captions, cut-off text, spelling errors, broken Arabic letters.
- Captions match the voice word for word, and the glow is on the word being spoken. Check 5 sample frames plus the all-words code self-check report.
- Source chips present and right for every quote.
- Hook lands in the first 2 seconds; no still frame longer than 5–6 seconds.
- Quran and hadith overlays match `sources.json` letter for letter.
- No forbidden visual in any frame.
- Phone check: view at small size; is the text readable, is anything covered by UI areas?

## Output
`video-final.mp4`, `captions.srt`, render script or project, `qa-report.md`, and updated `approval-log.md` with "awaiting final approval".
