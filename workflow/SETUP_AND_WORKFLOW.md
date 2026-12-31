# Project Setup, Readiness and Production Workflow (v3)

## 1. Fixed defaults
- Content: careful Islamic education, no personal fatwas.
- Language: Modern Standard Arabic (الفصحى), with a plain English subtitle under every Arabic caption.
- Video: 45–60 seconds, vertical 9:16, 1080×1920, 30 fps, MP4 (H.264 + AAC).
- Style: cinematic 2D story animation with a consistent art direction.
- Narration: an approved Arabic MSA voice (for example ElevenLabs), only with an authorised key or connector and after a sample is approved.
- Platforms: YouTube Shorts, Instagram Reels, TikTok.
- Publishing: manual, with explicit approval per video and per platform.

## 2. Readiness check (do this before the first video, and again when tools change)
Inspect what really exists in the workspace: file tools, web access, code execution, installed programs (ffmpeg, python, node, chromium), image generation, text to speech, connected apps and skills. Then write `readiness-report.md`: tools available and tested, tools missing, whether an MP4 can be rendered here and with what pipeline, whether Arabic voiceover can be generated, whether Arabic shaping and fonts can render, what credentials the owner must add (names only, never values), and what the agent will do for each step with what exists.

Do not assume any tool, package or integration. If rendering is impossible, say so in one clear line and still produce the research, sources, script, storyboard and captions.

## 3. What the channel owner prepares
- **Channel identity**: channel name, description, logo, palette, Arabic fonts with proper RTL shaping (candidates: Tajawal, Noto Kufi Arabic, Cairo, IBM Plex Sans Arabic; Amiri Quran for Quran text), caption style, cover style, 2–3 reference videos for style only, preferred and avoided words. Record it in `channel-style.json`.
- **Religious review**: name a qualified reviewer who checks Quran wording and references, hadith wording, source and grading, tafsir and history, and whether the script overstates a source. Write the editorial scope in one paragraph. Pause for any uncertain or disputed point.
- **Accounts and integrations**: web/search for research, verified Quran text access, hadith reference access, a voice service, a video renderer the workspace can run (Chromium + FFmpeg with HTML/CSS/JS scenes, or a Python + FFmpeg pipeline), licensed fonts (OFL such as Tajawal, Inter, Amiri are safe), optional official platform APIs.

Store keys in the platform secrets or connected-app settings. Never write keys into prompts, Markdown, code, commits, screenshots or logs. Never commit a real `.env` file.

## 4. Setup order
1. Read `AGENTS.md`, `rules/ISLAMIC_CONTENT_RULES.md`, this file and every skill.
2. Write the readiness report.
3. Fill `channel-style.json` with the owner (temporary safe defaults until approved).
4. Choose a first topic with simple verification, no disputed rulings and no sensitive history.
5. Run the full workflow with human gates.

## 5. Per-video workflow with gates
| Step | Skill | Output | Gate |
|---|---|---|---|
| 1 Discover | viral-research | research.md with ranked topics | owner picks topic |
| 2 Verify | islamic-source-verification | sources.json, source-report.md, 3 checks per quote | reviewer and owner approve sources |
| 3 Write | islamic-scriptwriter | script.md (4 hooks, 5 beats, full tashkeel, English draft) | reviewer and owner approve script |
| 4 Review | retention-optimizer | hook and pacing notes | no religious meaning changed |
| 5 Voice | arabic-spelling-pronunciation + elevenlabs-voiceover | sample then final audio, timing.json, timing-segments.json, QA | owner approves; pronunciation hard-stop |
| 6 Storyboard | cinematic-storytelling + video-animation + channel-style-guide | storyboard.md with 5 beats, character sheet, 5+ layer scenes, asset-manifest.json | every scene passes visual rules and is not flat |
| 7 Edit | shorts-editor + english-subtitles | captions.srt (Arabic + English), video-final.mp4, qa-report.md | technical QA passes; glow all-words check 100 percent |
| 8 Islamic QA | final-islamic-qa | qa-report.md updated | reviewer signs off |
| 9 Metadata | social-publisher | metadata per platform | owner approves each post |

## 6. After the video
- Ask for the owner's review of the rendered video and tell them what needs a human ear or a printed mushaf.
- Record what failed and what was fixed in `qa-report.md`.
- Never publish before the final approval.
