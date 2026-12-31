<p align="center">
  <img src="assets/banner.svg" alt="ICCS — Islamic Content Creation Skills" width="100%">
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-3.0-E8B86D?style=for-the-badge&labelColor=10302D">
  <img alt="skills" src="https://img.shields.io/badge/skills-13-2F6F6A?style=for-the-badge&labelColor=10302D">
  <img alt="language" src="https://img.shields.io/badge/Arabic%20%2B%20English-bilingual-E8B86D?style=for-the-badge&labelColor=10302D">
  <img alt="license" src="https://img.shields.io/badge/license-MIT-F6F0E4?style=for-the-badge&labelColor=10302D">
</p>

<p align="center"><b>Skills for agents that make truthful, beautiful Islamic short videos.</b><br>
Correct Arabic. Verified sources. Cinematic story scenes. Synced word glow. Plain English subtitles.</p>

---

## What is ICCS?

ICCS (Islamic Content Creation Skills) is a pack of agent skills for making **45 to 60 second vertical Islamic educational videos** in Modern Standard Arabic, from research to final render.

It is built for AI agents (Claude Code, Codex, Freebuff, and any agent that reads `SKILL.md` files). Every step has a skill, a rule and a gate. When accuracy and views fight, **accuracy wins**.

<table>
<tr>
<td width="50%" valign="top">

### It is strict where it matters
- Quran and hadith copied from verified sources only
- Three checks for every quote
- Full diacritics on the whole narration
- «اللَّه» always with shadda and fatha
- Source on screen the whole quote plus 2 s
- No prophet, companion, Allah or unseen ever drawn
- Human approval before any publishing

</td>
<td width="50%" valign="top">

### It is beautiful where it counts
- One small human story in every video
- Cinematic scenes with 5+ depth layers
- Light, shadow, rim light and camera moves
- Word glow on the exact spoken word, from real timings
- Plain English subtitle under every Arabic caption
- Strong honest hook in the first 2 seconds
- Code-to-video rendering you can rebuild

</td>
</tr>
</table>

<p align="center">
  <img src="assets/pipeline.svg" alt="ICCS pipeline: discover, verify, script, voice, storyboard, render, QA, approve" width="100%">
</p>

---

## The skills

| # | Skill | What it does |
|---|---|---|
| 1 | [`viral-research`](skills/viral-research/SKILL.md) | Finds a useful, verifiable topic that fits the editorial rules |
| 2 | [`islamic-source-verification`](skills/islamic-source-verification/SKILL.md) | Checks Quran, hadith, grading and references, and builds the claim ledger |
| 3 | [`islamic-scriptwriter`](skills/islamic-scriptwriter/SKILL.md) | Writes the Arabic script with hooks, citations and timing |
| 4 | [`cinematic-storytelling`](skills/cinematic-storytelling/SKILL.md) | Plans the 5 story beats, character sheet, layered scenes and camera moves |
| 5 | [`retention-optimizer`](skills/retention-optimizer/SKILL.md) | Sharpens the honest hook, pacing, turn and transitions |
| 6 | [`channel-style-guide`](skills/channel-style-guide/SKILL.md) | Keeps one look, palette, font and motion style across episodes |
| 7 | [`arabic-spelling-pronunciation`](skills/arabic-spelling-pronunciation/SKILL.md) | Full tashkeel, spelling traps, and the voice pronunciation hard stop |
| 8 | [`elevenlabs-voiceover`](skills/elevenlabs-voiceover/SKILL.md) | Makes the narration with real character timings and honest QA |
| 9 | [`video-animation`](skills/video-animation/SKILL.md) | Draws with code, builds the glow token map and renders scenes |
| 10 | [`english-subtitles`](skills/english-subtitles/SKILL.md) | Adds the plain English line under every Arabic caption |
| 11 | [`shorts-editor`](skills/shorts-editor/SKILL.md) | Assembles the MP4, captions, timings and technical checks |
| 12 | [`final-islamic-qa`](skills/final-islamic-qa/SKILL.md) | Frame-by-frame check of text, glow, audio, visuals and retention |
| 13 | [`social-publisher`](skills/social-publisher/SKILL.md) | Writes honest titles, descriptions and posts per platform |

---

## Caption anatomy

<p align="center">
  <img src="assets/caption.svg" alt="Caption anatomy: glowing Arabic word and plain English subtitle" width="88%">
</p>

- The **spoken Arabic word glows** softly while it is spoken. Finished words stay bright, upcoming words stay dim.
- Word windows come from **real character timestamps** of the voice. The glow is never placed by guessed positions.
- **Short words** glow letter by letter when real letter timings exist.
- Under the Arabic sits one **plain English subtitle**: no glow, no highlight, no animation. It says exactly what the Arabic says.
- The **source chip** stays full while the quote is visible and 2 seconds after.

---

## How a video is made

```mermaid
flowchart LR
    A[Discover topic] --> B[Verify sources<br/>3 checks per quote]
    B --> C[Write script<br/>5 beats + 4 hooks]
    C --> D[Voice<br/>full tashkeel, ear check]
    D --> E[Storyboard<br/>cinematic scenes]
    E --> F[Render<br/>code-to-video]
    F --> G[Final QA<br/>every word checked]
    G --> H{Human approval}
    H -->|pass| I[Publish, manual]
    H -->|fail| C
```

<table>
<tr>
<td width="33%" valign="top">

### Story beats
1. **Everyday moment**: a life moment the viewer knows
2. **The weight**: a problem or a low feeling
3. **The act**: the good word or deed, and the verse appears
4. **The change**: the other person's day lifts
5. **The echo**: a soft close and a call to act today

</td>
<td width="34%" valign="top">

### Hard stops
- A verse or hadith word is wrong or mispronounced
- «اللَّه» written without shadda and fatha
- Narration text has unvocalised words
- A claim has no traceable source
- Glow sits on the wrong word
- Any forbidden visual appears
- A video is claimed without a real render

</td>
<td width="33%" valign="top">

### Every delivery has
- `sources.json` with the claim ledger
- `script.md` with full tashkeel
- `timing.json` and `timing-segments.json`
- `storyboard.md` with beat and layer notes
- scene code and a rebuild script
- `captions.srt` with Arabic and English
- `video-final.mp4` and `qa-report.md`

</td>
</tr>
</table>

---

## Repository layout

```text
iccs/
├── AGENTS.md                 global instructions for the agent
├── channel-style.json        palette, fonts, glow, subtitle and story style
├── rules/
│   └── ISLAMIC_CONTENT_RULES.md   the top authority, v3
├── skills/
│   ├── arabic-spelling-pronunciation/SKILL.md
│   ├── cinematic-storytelling/SKILL.md
│   ├── english-subtitles/SKILL.md
│   └── ... 10 more skills
├── templates/
│   ├── script-template.md
│   ├── storyboard-template.md
│   ├── sources-template.json
│   └── publishing-template.md
├── workflow/
│   ├── SETUP_AND_WORKFLOW.md
│   └── PROMPT_CREATE_ONE_VIDEO.md
└── assets/
    ├── banner.svg
    ├── pipeline.svg
    └── caption.svg
```

---

## How to use it

**As project files (chat agents):** add this repo to the project, then send a prompt like the one in [`workflow/PROMPT_CREATE_ONE_VIDEO.md`](workflow/PROMPT_CREATE_ONE_VIDEO.md).

**As agent skills (code agents):** put the `iccs` folder in your agent skills directory, or copy `skills/*` there. Each skill has a `name` and a `description` in its frontmatter.

**Before your first video:** read [`workflow/SETUP_AND_WORKFLOW.md`](workflow/SETUP_AND_WORKFLOW.md), fill in `channel-style.json`, and name a qualified human reviewer.

> AI output is never a religious authority. A qualified human approves the sources, the script and the final video. Nothing is published without the owner's yes.

---

## What is new in v3

- **Pronunciation hard stop**: full diacritics on the whole narration, «اللَّه» rules, common traps list, and a rule that a mispronounced word must be regenerated before rendering.
- **Cinematic storytelling**: 5 story beats, generic modern characters, 5+ depth layers, lighting and camera moves. Flat slides now fail QA.
- **Glow fix**: a token map built from real character timestamps, with QA on every caption word instead of 5 samples.
- **English subtitles**: one plain English line under every Arabic caption, no glow, matching the Arabic meaning.
- **Better hooks**: the four retention gates and six levers, adapted for honest Islamic content.

---

## Credits

ICCS is original work. It learned from these open skills (see [CREDITS.md](CREDITS.md)): `storytelling-hooks`, `short-video-scripter`, `video-motion-graphics`, `hyperframes/motion-graphics`, `svg-character-animation`, `social-content`, `content-creation`.

## License

MIT. See [LICENSE](LICENSE).
