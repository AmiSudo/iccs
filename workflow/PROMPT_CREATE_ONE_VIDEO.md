# Prompt — Create One Islamic Short (v3)

Copy this into the agent after the ICCS pack is in the project:

---

Read `AGENTS.md`, `rules/ISLAMIC_CONTENT_RULES.md`, `workflow/SETUP_AND_WORKFLOW.md`, `channel-style.json` and every skill in `skills/`. Follow them strictly. Inspect the tools and skills you really have first.

Research one interesting and useful Islamic topic, then create a beautiful, cinematic, professional 45–60 second Arabic (MSA) vertical video about it.

Steps:
1. `research.md`: 10–20 candidate topics ranked, with the pick and why.
2. `sources.json` and `source-report.md`: verify every religious claim from reliable sources before scripting. Quran text copied exactly with surah and ayah. Hadith wording, collection, number, grading and grader traced. The quote is checked three times. No source, no claim. Stop and ask if anything is uncertain or disputed.
3. `script.md`: 4 honest hook options with the lever named, then one 45–60 second MSA script written with full diacritics (تشكيل كامل). «اللَّه» always has shadda and fatha. Follow the 5 story beats: an everyday moment, a weight, a good word or deed, the change in the other person, and a soft echo. Check Arabic spelling and diacritics in three passes.
4. Voiceover: use the approved voice id and the ElevenLabs connector. The alignment text must equal the vocalised script text. Any word heard wrong is a hard stop: regenerate before rendering. Save `timing.json` (real character timestamps) and `timing-segments.json` (segment start, end, text and gap).
5. `storyboard.md` and `asset-manifest.json`: plan a character sheet of ordinary modern anonymous people, 5+ depth layers per scene, lighting, a named camera move per shot, and motion every 2 seconds. Never depict prophets, messengers or companions. Never show Allah or the unseen as literal scenes. No AI Quran calligraphy. No music by default.
6. Render from code: build the word glow from a token map of real voice timings (never from line percentage), add the source chip on every ayah and hadith for the whole quote plus 2 s, add a plain English subtitle line under every Arabic caption with no glow, and check the glow on every caption word.
7. `captions.srt` (Arabic and English), `video-final.mp4`, `qa-report.md`, `approval-log.md`. Run the final QA on the rendered video, fix every failed check and render again. If the tools here cannot render video or voice, do not fake any file. Save every part you can and list exactly what is missing.
8. Do not publish anything. Do not prepare any upload without asking first.

At the end report: topic, files created, verification status of each claim, what was truly rendered and checked, blockers, and what needs Amin's approval.
