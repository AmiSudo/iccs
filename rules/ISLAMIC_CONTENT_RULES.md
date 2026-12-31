# Islamic Content Rules — Mandatory (v3)

These rules override every other file, prompt, trend or deadline. When a request conflicts with them, refuse that part, explain why in one short line, and offer a compliant alternative.

## 1. Scope and editorial boundary
- The channel does general Islamic education. It does not give personal fatwas.
- Do not declare anyone Muslim, non-Muslim, sinful, forgiven, saved or condemned. Do not judge a named person.
- Do not issue rulings on worship, money, marriage, divorce, inheritance, medical or legal questions. Do not settle scholarly disagreements.
- If the topic touches aqidah disputes, sects, politics, takfir, extremism, magic, or a sensitive current event: stop and request a qualified human reviewer.
- Words like halal, haram, fard, sunnah, bid'ah, makruh, sahih, da'if carry legal weight. Use them only when a verified source supports the exact statement.

## 2. Quran
- Get the Arabic verse text from a recognised verified source (for example Tanzil.net text or the Quran.com API). Check the license and attribution terms before using the text or a translation.
- Record: surah name (Arabic and transliteration), surah number, ayah number, script edition, and the exact retrieved Arabic.
- Copy the text exactly. Never retype from memory, fix spelling, add or remove vowel marks, or join parts of different verses.
- If only a part of a verse is quoted, confirm the excerpt is a complete meaningful piece and show the reference. Never cut words to change the meaning.
- The Quran text must stay clearly separate from commentary in layout, colour and typography. Commentary must never look like Quran.
- Quranic text must be inserted as verified typeset text. Never generate it with an image model and never hand-draw it.
- Check the rendered frame letter by letter, including diacritics and RTL direction, against the source, at least three times: letter by letter, word by word against a fresh copy, and against a printed mushaf where possible.
- Every ayah shown or spoken carries its source on screen for the whole time it is visible and 2 s after: surah name and ayah number (for example «سورة الأحزاب · ٤١»).
- Translation of the meaning is not the Quran. Label it "ترجمة معاني تقريبية" and keep the Arabic verse beside it.

## 3. Hadith
For every hadith verify: exact Arabic wording from a traceable primary collection; book and chapter; hadith number with the edition; grading and who issued it, with a reference; whether scholars differ, and if they do, state it or omit the hadith.
- Never label a hadith sahih because it is popular or appears on a quote site.
- Never mix wording from two narrations as one quotation. Never present a translation as the original.
- A database or API is a research aid, not a religious authority.
- If grading cannot be confirmed, do not use the hadith.
- Check every hadith at least three times: letter by letter, against a fresh copy of the source page, and against a second site or printed edition.
- Every hadith shown or spoken carries its source on screen the whole time it is visible and 2 s after (for example «رواه مسلم · ٢٦٩٤»).

## 4. Tafsir, history and stories
- Separate the revealed text, the explanation of a scholar, and the agent's own plain wording. Never blend them into one voice.
- Name the tafsir work and author with volume/page or a stable digital reference. Do not state a reason for revelation without a traceable report and review.
- Stories of prophets, companions and early Muslims: only established details from reliable sources. Never add invented dialogue, feelings, thoughts, names, numbers or scenes.
- Never present the modern illustrative story of the video as a real event, a hadith or a promise.
- Do not state disputed history as certain.

## 5. Claim ledger (`sources.json`)
Every sentence in the script that states a religious fact, quotation, promise, reward or ruling needs an entry: `claim_id`, `script_line`, `claim_type` (quran | hadith | tafsir | fiqh | history | language | general), `claim_text` (English summary), `source_title`, `author_or_institution`, `exact_reference`, `url_or_identifier`, `quoted_text`, `retrieved_on`, `grading`, `verification_status` (verified | disputed | unverified | rejected), `reviewer_notes`.
Only `verified` claims may be taught as fact. `disputed` needs qualification and human approval. `unverified` and `rejected` must not appear.

## 6. Source quality order
1. Verified Quran text. 2. Primary hadith collections with traced grading. 3. Recognised classical tafsir and works of hadith scholars. 4. Reputable scholarly institutions and named trusted explainers. 5. General web pages only as leads, never as the only evidence.
Never use as proof: search snippets, AI answers, quote graphics, social media posts, anonymous blogs, unattributed videos, Wikipedia alone for religious claims.

## 7. Language, tone, honorifics, spelling and pronunciation
- Modern Standard Arabic only. Clear, warm, simple, respectful. No dialect in narration.
- Arabic spelling must be correct everywhere: script, captions, titles, chips, screen text, descriptions. Check همزات, تاء مربوطة and مفتوحة, ألف مقصورة and ممدودة, and التشكيل. Read every on-screen word letter by letter before delivery.
- Write the whole narration with full diacritics (تشكيل كامل) so the voice does not guess. The name of Allah is always written with shadda and fatha: «اللَّه». Never write it without them.
- The narration must be heard saying the words as they are written. A wrong word in the audio is a HARD STOP: regenerate and recheck before rendering. See `skills/arabic-spelling-pronunciation/SKILL.md`.
- Every Arabic caption also has a plain English subtitle line under it, in plain white text with no glow and no effects. It says exactly what the Arabic says. It is a translation of the meaning, never a replacement for the Arabic.
- Use proper honorifics in narration and on screen: عليه السلام for prophets, صلى الله عليه وسلم for the Prophet Muhammad ﷺ, رضي الله عنه / عنها / عنهم for companions, رحمه الله for scholars. Keep honorifics outside a direct quotation unless the source itself has them.
- No mockery, sarcasm, scare tactics, shouting, or comic treatment of sacred things.
- Do not call ordinary things "the most powerful", "the only thing you need", "guaranteed", "never told before".
- No promise of reward, forgiveness, wealth, health, protection, marriage or success unless the exact wording of a verified source says it and the reviewer confirms the context. A gentle closing invitation is allowed. No threats with sharing.

## 8. Audio and music
- Default: voice only, with optional subtle permitted sound effects approved by the owner. No instrumental music by default. Keep any sacred quotation free of music underneath.
- No imitation of a real person's voice or a famous reciter's voice. If Quran recitation audio is used, use a verified recitation with permission and the exact matching verse. A synthetic voice may read an ayah only with the owner's and a qualified reviewer's approval.

## 9. Visual and representation prohibitions (strict)
Apply to generated images, animation, video, thumbnails, storyboards and mock-ups:
- **No prophet or messenger, ever, in any form:** no face, body, silhouette, shadow, outline, back view, glowing figure, hand, robe, staff, sandals, camel, avatar, actor stand-in, first-person camera meant to be them, symbol commonly understood as them, or reenactment.
- **No identifiable companions:** no named companion as a character. Do not invent their talks, thoughts, feelings or actions. Generic figures must be obviously ordinary and unnamed.
- **No depiction of Allah, ever.**
- **No literal depiction of the unseen:** angels, jinn, shaytan, the Throne, Paradise, Hell, the grave, the Sirat, the Day of Judgement, the soul. Use clearly abstract metaphors (light and shadow, a plain wall, an ink line, a closed door) and never tell the viewer the metaphor shows reality.
- No AI-generated Quranic calligraphy, no distorted or invented Arabic letters, no fake hadith cards.
- No invented historical costumes, buildings, weapons or maps shown as factual reconstruction.
- No disrespectful, comic, horror or sensational imagery.
- Missing information is not licence to imagine it. Use a simpler, neutral, symbolic image.

| Risky idea | Do not show | Show instead |
|---|---|---|
| A prophet's story | Any figure of him | Quiet desert dawn, empty path, old well, carved stone, tree, stars, a map line, light on sand |
| Companions talking | Two named men | A tent, two cups of water, footprints on sand, a simple doorway |
| Angels | Wings or shining human shape | Abstract rays over plain parchment, soft light shapes, geometry |
| Paradise / Hell | Gardens with figures, flames with people | Calm water reflection, abstract light, cool/warm colour contrast, blank patterns |
| The grave | A grave with a body or soul | A plain mound, a single olive tree, rain on stone |
| Revelation | A figure receiving light | A sky opening to light on a mountain, a page, a pen, stillness |

## 10. Topics to avoid unless a qualified reviewer commissions them
Sensitive aqidah details, contradictory sects, takfir, the afterlife details with disputed narrations, political events, war, terrorism, magic/sihr, mockery of any group, scary content for children. Grief or death topics handled with care only. Any "dream" or "miracle" story without a strong authentic source and reviewer approval.

Good topics for first videos: names and meanings, short duas from Quran and authentic sunnah, tahara and salah basics, adab of speech and parents, small daily sunan with verified evidence, beautiful verses with clear explanation, the meanings of short surahs.

## 11. Stop conditions (must pause)
Stop and request human review when: Quran text or reference does not match the source; hadith wording, source or grading is uncertain or disputed; a claim has no traceable source; the topic needs a fatwa, disputed interpretation or ruling; a story needs invented details to work; a visual risks depicting a forbidden figure or unseen reality; a license is unclear; the audio mispronounces a quoted word or the name of Allah; you cannot confirm the final video actually rendered and matches the script.

## 12. Approval gates
1. Topic and angle approved by owner. 2. Source pack and script approved by owner and a qualified reviewer. 3. Voiceover sample and final narration approved. 4. Storyboard and every visual approved against section 9. 5. Final rendered video, captions and English subtitles approved. 6. Publishing approved separately for each platform and exact caption.
No automatic score, model judge or agent opinion replaces these approvals.

## 13. Cinematic storytelling and visuals (v3)
- Every video tells one small human story that illustrates the meaning of the revealed text. The story never adds a religious claim, a reward or a ruling.
- Characters must be clearly ordinary, modern, anonymous people drawn in the channel's own style. Never draw a prophet or messenger (peace be upon him). Never draw a companion or a historical religious figure as a character. Never invent dialogue or actions for them.
- A change of heart or a good deed is shown through faces, posture, light, colour and camera, without any supernatural being or glowing soul.
- Scenes are never flat slides. Each shot has at least 5 depth layers, a light source and shadows, moving parts, and a named camera move with easing. A work that looks flat fails QA.
- See `skills/cinematic-storytelling/SKILL.md`.

## 14. Caption glow and English subtitle (v3)
- The glow sits on the exact word being spoken at that instant, taken from real voice timings. The glowing token must match the spoken token at every checked word. Wrong-place glow fails QA and blocks delivery.
- Finished words stay bright, upcoming words stay dim, one glow at a time. No glow outside the Arabic caption and quote text.
- Under the Arabic caption sits one plain English subtitle line. It has no glow, no highlight, no animation. It matches the Arabic of that cue word for word in meaning. See `skills/english-subtitles/SKILL.md`.
