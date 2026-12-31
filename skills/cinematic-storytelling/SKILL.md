---
name: cinematic-storytelling
description: Use when planning storyboard scenes and drawing art for an Islamic short video. Gives every video a small human story told with cinematic multi-layer scenes, real characters and movement, instead of flat static slides, while keeping every visual rule.
---

# Cinematic Storytelling (v3)

Flat slides and clip-art do not hold a viewer. Each video tells one small human story with the same weight as the teaching, and every scene is a drawn, lit, moving shot.

## 1. Story first, verse at the centre
A 45 to 60 second video has 5 beats. Keep the revealed text as the top authority; the story is an illustration of its meaning, never a new religious claim.
- **Beat 1, the everyday moment (0 to 5 s):** a normal life moment the viewer knows, with the honest hook line.
- **Beat 2, the weight (5 to 15 s):** a problem or a low feeling. Show it on faces, posture and light.
- **Beat 3, the act (15 to 30 s):** the good word or deed happens. This is where the verse or hadith appears, with its source chip.
- **Beat 4, the change (30 to 45 s):** the other person's day lifts. The turn or re-hook lands here.
- **Beat 5, the echo (45 to 60 s):** a soft close that ties the story back to the teaching and invites the viewer to act today.

## 2. Characters
- Use **generic, modern, anonymous people** (for example a young man, a tired neighbour, a shop worker, a mother, a child) drawn in your own simple style. They are illustrative, not real people.
- Never show a prophet or messenger (peace be upon him). Never draw an old man in a robe and sandals as a "companion". Never make a character read as a specific religious figure.
- Keep clothing modest and simple. No faces copied from photos or real people. Vary skin tone, hair, beard, head shape, clothing colour.
- Unknown characters of the story of the verse are allowed (a man, a worker, a neighbour). No named historical person.
- No angels, jinn, shaytan, or literal Paradise or Hell. A change of heart is shown with light, posture, a smile, colour and a blooming plant, not with a glowing soul or a supernatural being.
- Make a character sheet in code before animating: 3/4 and front view, 4 expressions (neutral, low, warm smile, joyful), 3 arm poses (rest, offer, accept), 2 walk keys. Reuse it in every scene for an own look.

## 3. Make the picture deep, never flat
Every scene has at least 5 layers, each moving at its own speed:
1. sky and light (gradient, sun rays, clouds, time-of-day)
2. far background (skyline, dunes, trees, horizon)
3. middle ground (buildings, shop awning, street, room furniture)
4. subject layer (characters and their props)
5. foreground frame (leaves, window edge, blurred pillar, bokeh) moving fastest
6. overlay (soft light leak, paper grain, vignette)

Lighting recipe for every scene:
- one warm key light with a known direction
- cool shadow tone, soft long shadows
- rim light on the character's shoulder or head to separate them from the background
- a light shift at Beat 4: cool low tone in Beat 2, warm bright tone after the act, like a day that got better.
- dust motes in light beams, a small sway on cloth or leaves, a gentle blink, breathing scale of 1 to 1.02.

## 4. Cinematic camera
Pick one camera move per shot and write it in the storyboard with seconds and easing:
- slow push in toward the face at the emotional beat
- gentle pan across the street or room
- tilt up to sky for the verse reveal
- pull back to show the two people together at Beat 4
- rack focus: foreground sharp then blur to background character (use blur filter, not a cut)
- parallax: far layer moves 0.2x, mid 0.5x, foreground 1.3x of camera move
- match cut on a gesture or a colour for transitions, soft push-fade for the rest
No fast spins, no shake, no zoom punch, no memes.

## 5. Acting with simple shapes
- Feelings show in the face and the body: downcast eyes, dropped shoulders, slow slump for low. Raised brows, open eyes, lifted chest, a small bounce, one hand to the heart for joy.
- Use the 12 animation principles, simplified:
  - anticipation: one or two frames of opposite move before an action
  - squash and stretch: small scale on a bounce or a landing
  - follow through: hair, scarf, sleeve, hand and shadow lag a few frames behind
  - arcs: hands and heads move on curves, never straight lines
  - easing: slow in, slow out on every key
  - exaggeration: make the smile warm and clear even on a small phone
- One main action per shot. Secondary action in the background keeps every frame alive.
- Draw in code (SVG or canvas) so lines stay crisp: rounded paths, consistent 4 to 6 px stroke, a limited palette with 2 tones per object (base + shade). Add a subtle texture so it does not look like clip-art.

## 6. Worked example: «الكلمة الطيبة صدقة» (Kalimah Tayyibah)
- Beat 1: a tired young man opens his shop at dawn, grey light, slow push in, hook line: a single word that takes one second.
- Beat 2: an older worker passes with heavy shoulders, eyes down. Cool palette, slow pan following the worker. The young man notices, brow softens.
- Beat 3: the young man says a kind word with a warm smile and an open hand. Cut to the hadith card «وَالْكَلِمَةُ الطَّيِّبَةُ صَدَقَةٌ», source chip, the two figures small and warm below the card.
- Beat 4: the worker stops, lifts his head, the corner of his mouth rises. The light warms, the sky opens wider, pull back to show both smiling. A small plant by the door lifts its leaves in the light.
- Beat 5: the verse card «سورة إبراهيم · ٢٤» over the bright street, both men laughing and walking on, gentle fade to the closing line.
- Every frame passes the visual rules: both characters are clearly ordinary modern people. No sacred person appears.

## 7. Scene checklist before animation
- [ ] Does this shot read in one second on a small phone?
- [ ] Are there at least 5 depth layers?
- [ ] Is there a light source, a shadow and a rim light?
- [ ] Is something moving in every 2 seconds?
- [ ] Is the camera move named with seconds and easing?
- [ ] Is the shot free of prophets, companions, Allah, the unseen and sacred imagery?
- [ ] Is there room for the Arabic caption, the English subtitle and the source chip, and do they stay clear of faces?
