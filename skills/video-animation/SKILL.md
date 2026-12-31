---
name: video-animation
description: Turn an approved script into safe, polished cinematic 2D animation with code-driven rendering, a synced word-by-word glow and plain English subtitles. Never shows prophets, messengers, companions, Allah or the unseen.
---

# 2D Video Animation (v3)

## Preconditions
Read `skills/cinematic-storytelling/SKILL.md` and `skills/english-subtitles/SKILL.md` first. Approved script and sources. Approved script and sources. Channel style (or safe defaults). Inspect real tools first: image generation? code rendering (Python, Node, browser, FFmpeg)? fonts with Arabic shaping? If none can render, still produce the storyboard, prompts and asset list, and say the render is blocked.

## Hard visual rules (check every scene and asset)
- No prophet or messenger in any form: face, body, silhouette, shadow, back, hand, glowing figure, robe, staff, sandals, camel with an implied rider, avatar, actor stand-in, first-person view meant to be them, or a symbol conventionally understood as them.
- No identifiable companion. No invented words, thoughts, feelings or actions for them. Anonymous generic figures are allowed only as clearly modern people in an illustrative story, never tied to a sacred person.
- Never depict Allah. Never literal angels, jinn, shaytan, Paradise, Hell, the grave, the Throne, the Day of Judgement, the soul.
- No AI-generated Quranic calligraphy. Quran and hadith are typeset separately from verified text.
- No invented historical costumes, buildings or props shown as factual.
- If a frame could be mistaken for a forbidden depiction, reject it and replace it with a neutral object, place or abstract symbol.

## Visual language (v3)
- Cinematic story scenes, never flat slides: at least 5 depth layers (sky/light, far background, middle ground, subject layer, foreground frame, light/grain overlay), a warm key light with soft shadows and a rim light, moving parts in every 2 seconds, and one named camera move per shot with easing. Draw a character sheet in code and reuse it. See `skills/cinematic-storytelling/SKILL.md`.
- 2D flat-layered "paper" look: clear shapes, 3–6 layers of depth, soft gradients, gentle grain.
- One idea per shot. One focal point. Room to breathe. New visual state every 3–6 seconds so the picture always moves with the meaning.
- Camera moves: slow push in, gentle pan, soft zoom out, tilt up to sky, parallax between layers. No fast spins, no shake, no glitch.
- Motion explains: a line draws a path, a light grows, an object moves from one state to another, a word lifts a weight, a scale tips.
- Palette from `channel-style.json`. Keep contrast strong enough for captions.
- Reuse motifs across episodes for identity: same arch shape, same star pattern, same corner ornament, same paper grain.

## Better drawings (quality bar)
- Draw clean vector shapes and curved paths, not rough boxes and circles. Give each scene one crafted centerpiece (an arch with light, a scale with two pans, a lantern, a page with a pen, a path to the horizon).
- Use soft light and shadow: a warm light source, gentle long shadows, soft glow behind the focal object.
- Add depth with parallax: background moves slow, midground moves medium, foreground ornament moves fastest.
- Add life with small eased motion: floating dust in light, swaying palm leaves, water glints, drifting clouds, sparkle on a star pattern. Slow and calm.
- Use easing curves (ease-in-out, cubic, spring for small pops) on every movement. Nothing starts or stops hard.
- Use a light paper texture and soft vignette on top so frames do not look flat or digital-plastic.
- Never clutter: one focal idea per scene, text has its own quiet space.

## Code-to-video (preferred way to render)
When a renderer exists in the workspace, build the video from code so shapes, Arabic text and timing are exact:
- **Option A, HTML/CSS/JS scenes**: build one HTML page per scene (or a timeline) with SVG/CSS shapes and animations, fonts embedded, record frames with a headless browser (Playwright/Chromium screenshots or a frame by frame seek), then encode with FFmpeg. A browser renders Arabic shaping, diacritics and RTL correctly with the chosen fonts.
- **Option B, Python frames**: draw frames with Pillow/Skia/cairo or SVG rendered with rsvg/resvg, with HarfBuzz or Pango for Arabic shaping, and pipe frames to FFmpeg. Use this when no browser exists.
- Either way: render at 1080×1920, 30 fps, deterministic timing from the audio timings, then encode H.264 + AAC with FFmpeg. Keep the scene code and a `render.sh` in the output folder so the video can be rebuilt.
- Test Arabic shaping with a real rendered frame before building all scenes. Never trust a text file alone.
- Save rendered scene frame checks (PNG at key times) in `qa/` for the QA report.

## Narration-synced text glow (required in every video)
The viewer must see what the teller is saying:
1. Captions show the spoken words in sync with the voice, taken from the approved script, typed from it (not speech recognition).
2. The word being spoken **glows** in the accent colour while it is spoken, then stays bright when finished; upcoming words stay dim. This is a word-by-word glow.
3. For short words (1–1.5 s or less of speech), reveal and glow **letter by letter** inside the word if real character timings exist. For longer words, glow the whole word, and add a soft sweep across the letters as it is spoken.
4. Use the **real timings** from the voiceover (`timing.json` with character or word times). Never estimate word times by word length when real timestamps exist. If the voice service gave only segment times, run a local alignment step (for example forced alignment) or glow whole segments and say so in QA; do not fake word sync.
   - Build a **token map** in code: one entry per caption word, `{text, start, end}`, produced by walking the alignment characters of the segment in order, attaching every diacritic and mark to its base letter, ignoring tatweel and spaces, and joining to the word in the caption text. Add the segment start offset. A token shares a boundary at a space or at a time gap. No word may get a window from a neighbouring word.
   - The renderer reads the token map only. It never computes a glow position from percentage of line length. The active token is the one with `start <= t < end`.
   - QA is strict: for **every** caption word, sample the frame at the word midpoint and at start+10 percent, and compare the glowing token to the audio token. Any mismatch is a failed video. See `skills/final-islamic-qa/SKILL.md` section E.
5. The glow is gentle and readable: soft outer glow, small brightness rise, slight scale (1.0 → 1.03), no flashing, no bouncing, no neon. One glowing word at a time.
6. Quran and hadith overlays follow the same rule: the verified text is shown complete and never changed, with the word being recited glowing softly. The glow must not add, remove or move any letter or diacritic.
7. **English subtitle** under each Arabic caption: plain white text, smaller, no glow, no effects, saying what the Arabic says. It shares the cue timing with the Arabic caption. See `skills/english-subtitles/SKILL.md`.
8. The glow is never on the English line, on the source chip, on scene titles or on background art.

## Storyboard format (`storyboard.md`)
One block per scene:
- scene number and time range (seconds);
- narration line (exact from the approved script);
- claim id if the scene shows a verse or hadith;
- story beat (1 to 5) and what the character feels and does;
- what is on screen (described clearly, no forbidden content);
- layers: sky/light, far, midground, subject, foreground, overlay;
- camera move and animation, with easing and timing;
- transition out;
- on-screen text (Arabic, exact, short) and the source chip if a quote;
- glow cue: caption placement and which words glow;
- English subtitle for the cue;
- sound effect (optional, approved);
- asset file names, or the scene code file.

Include a column "visual rule check" with PASS for each scene, and note any scene changed because of the rules.

## Asset rules
- Generate or draw assets from the storyboard only.
- Log every asset in `asset-manifest.json`: file, type, source (created in-house / generated / licensed), tool used, license, date.
- No stock footage of people that could be mistaken for religious figures. No unlicensed fonts, images, sounds.
- Generated images are illustrations, not evidence. Never caption a generated image as a real place or event.
- Check every generated image for forbidden content, strange hands, distorted Arabic, or accidental religious symbols before use.

## Output
`storyboard.md`, `asset-manifest.json`, `assets/` folder, scene code plus render script, `qa/` frame samples, and a rendered animatic or draft if a renderer exists. Obtain approval before the final render.
