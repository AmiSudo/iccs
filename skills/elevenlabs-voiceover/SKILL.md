---
name: elevenlabs-voiceover
description: Make clear Arabic MSA narration from an approved script with pronunciation checks and honest QA.
---

# Arabic Voiceover (v3)

## Preconditions
- Read and apply `skills/arabic-spelling-pronunciation/SKILL.md` first. The script must be fully vocalised before any audio is made.
- Written script approved by owner and reviewer.
- A real voice tool exists in this workspace and a key is configured by the owner. Inspect first. If no voice tool or key exists, say so in one line and do not fake audio.
- The voice is authorised for this use. Never clone or imitate a real reciter or a person without written permission.

## Voice choice (Arabic MSA)
- A clear, calm, warm MSA voice. Not theatrical, not shouting, not sleepy.
- Preview 2–3 voices with one neutral sentence first.
- Avoid voices with a strong dialect accent for MSA narration.
- Quran verses: the safest option is a verified recitation audio for the exact verse from a permitted source. Never let a synthetic voice read a Quran verse unless a qualified reviewer approves the pronunciation and the owner accepts it. A common safe approach is voice narration around the verse, with the verse shown as text or played as a real recitation.

## Process
1. Split the approved script into short segments (one sentence or one breath). Keep wording identical. Keep Quran and hadith quotations as separate segments for special review.
2. Generate a 10–15 second sample with the chosen voice and settings. Ask the owner and reviewer to check voice, pronunciation, pace and tone. Check every diacritic and case ending (التشكيل) on every word, the name «اللَّه» (shadda and fatha, no hard hamza), and every quoted word. If a word is heard wrong, first confirm the text carries the correct full diacritics, then adjust voice settings (model, stability, style, speaker boost) or split at a permitted pause and regenerate that segment. Never edit a Quran or hadith word to please the voice.
   - Written checks the agent must record: (a) the alignment text returned by the service equals the vocalised script text for the segment, (b) word durations are plausible (a name or a verse ending that is far too short is suspect), (c) a short list of the hardest words marked "needs human ear check".
   - Any word heard wrong is a HARD STOP. Regenerate, rebuild and recheck before rendering.
3. After approval, generate all segments. Request **character-level timestamps** from ElevenLabs for every segment (the timestamped text-to-speech response: audio plus alignment with characters, their start and end times). Save them into `timing.json`. These real timings drive the word-by-word glow in the video. If a segment comes back without timestamps, request it again or run the timestamped call for that segment.
   - Also save `timing-segments.json`: for every segment, its start and end time on the master timeline, the exact segment text, and the gap added after it. The glow builder must use the segment text and offsets, not a re-guessed split of the captions. Keep gaps (silence) out of word windows.
4. Save each file with a numbered name and timestamps. Check the audio is real spoken Arabic of the right length.
5. Listen to the whole audio. Check: skipped words, repeated words, wrong case endings, wrong التشكيل pronunciation, mispronounced names, wrong pause, clipped start or end, noise. Regenerate only the faulty segments, reassemble, and listen again end to end.
6. Measure duration. If the narration is under 45 s or over 60 s, fix the script (with approval) or the pace. Do not speed up playback to hide it.

## Pronunciation notes
Before generation, write a short list of tricky words with a simple Arabic phonetic guide (for example الضحى, القدر, الإخلاص, الاستقامة, أُولئك). Keep the guide out of the video.

## Audio settings
Use only settings the service actually offers. Typical: a stable multilingual v2-style model, higher stability for clear narration, low style exaggeration, speaker boost off unless needed. Never invent parameter names. Keep music off.

## QA file `voiceover-QA.md`
- voice id and model used, date;
- total duration and per-segment durations;
- whether real character timestamps were saved to `timing.json` for every segment (yes/no per segment);
- checks run and their result (pass/fail with note), including a spelling and pronunciation check of quoted words and the name «اللَّه»;
- every remaining issue;
- confirmation that listeners heard no missing or extra words.

## Output
`voiceover/` with segment files, full master (WAV or best quality), delivery MP3, `timing.json`, `timing-segments.json`, `voiceover-QA.md`.
