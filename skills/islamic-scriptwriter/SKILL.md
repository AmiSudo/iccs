---
name: islamic-scriptwriter
description: Write an accurate, warm, engaging 45–60 second Arabic MSA script from an approved and verified source pack, with full diacritics and a 5 beat story.
---

# Islamic Scriptwriter (v3)

## Preconditions
`rules/ISLAMIC_CONTENT_RULES.md` read. `sources.json` exists and every claim you will use is `verified` (or an approved `disputed` claim with agreed careful wording). If the sources are weak, stop and go back to verification.

## Length
45–60 seconds. In clear MSA narration, about 95–135 words, fewer if the speech is slow and calm. Never rush the voice to fit more.

## Story structure (5 beats, 55–60 s)
| Time | Beat | Job |
|---|---|---|
| 0–5 s | 1 Everyday moment | Hook in the first second: a real daily scene, a question, a quiet surprise or a clear benefit from the source. No greeting first |
| 5–15 s | 2 The weight | Show the problem or low feeling in everyday life. Give the open question the video answers |
| 15–30 s | 3 The act | The good word or deed happens, and the verified verse or hadith appears, marked and sourced on screen |
| 30–45 s | 4 The change | The turn or re-hook: what changes in the other person, and the short explanation of the meaning |
| 45–60 s | 5 The echo | One practical step to act on today, and a gentle close |

The story is an illustration. It never adds a claim, a reward, a ruling or a detail the source does not state. One video carries one central message.

## Strong hooks (honest only)
Write 4 hook options with different levers (see `skills/retention-optimizer/SKILL.md`), pick one, and say why it is honest and why it stops the scroll.
- **Direct question** the viewer has asked or felt.
- **Quiet surprise from the source**: an exact reward, number or comparison that is really in the verified text. Never inflate it.
- **Contrast**: «كثير من الناس... لكن...» only when the contrast is exact in the source.
- **Small promise with a full payoff**.
- **Second-person daily moment**: a real scene (a neighbour, a shop, a queue, a message) that the content answers.

Forbidden hooks: «لن تصدق», «السر الذي يخفيه الشيوخ», «شاهد قبل الحذف», threats, guilt, fear bait, promises of wealth, health, marriage or forgiveness that the source does not state, or any hook the video does not fulfil. Never start with «السلام عليكم» or the channel name.

## Arabic style and spelling rules (hard rules)
Read `skills/arabic-spelling-pronunciation/SKILL.md` and apply every rule.
- Modern Standard Arabic, clear and simple. No dialect. Short sentences (8–14 words).
- **Write the whole narration with full diacritics (تشكيل كامل)**, so the voice does not guess case endings.
- **«اللَّه» always with shadda and fatha.** Never bare «الله».
- Spelling check every word: همزة القطع والوصل, التاء المربوطة والمفتوحة, الألف المقصورة والممدودة, single spaces only, Arabic punctuation « ، ؛ ؟ ! » and no Latin commas inside Arabic.
- Common fixes: «إن شاء الله» not «إنشاء الله»; «بإذن الله» not «بأذن الله»; «صَلِّ» not «صلي».
- **Quran text**: copy from `sources.json` letter for letter with every mark, put it between ﴿...﴾, and name the surah and ayah in the narration and on screen. Never change a mark; if in doubt, stop. One fixed edition for the whole video.
- **Hadith text**: copy from `sources.json` letter for letter, in quotation marks, with the narrator and number on screen, for example «رواه البخاري (٦٤٠٥)». Never mix your explanation into the hadith sentence.
- If a digital source has a spelling difference between two editions, do not fix it yourself: flag it for the reviewer.
- Say «قال الله تعالى» and «قال النبي صلى الله عليه وسلم» before a verified text only. Keep honorifics outside quotations.
- Mark your explanation clearly: «ومعنى الآية أن...», «في هذا الحديث...».
- No heavy speeches, no repetition for effect, no exaggeration, no «لن تصدق» style.
- No promises outside the source. No «أقوى دعاء» without evidence. No fear or guilt.
- No generic «اشترك وشارك» ending. A sincere reflection is better.
- Write sentences caption-ready: short lines that fit one or two caption rows.

## Final spelling pass (do this last, out loud)
1. Read the script word by word and check every haraka.
2. Read it again slowly, letter by letter: همزات, تاء مربوطة, ألف مقصورة, تنوين, شدة on «اللَّه».
3. Read from the last line to the first; this catches errors that context hides.
4. Compare every ayah and hadith with `sources.json` letter for letter, including shadda, fatha and sukun.
5. Record the three passes in `script.md` under «مراجعة الإملاء».

## Titles
Give 3 working Arabic titles (one calm, one question-based, one benefit-based). Honest, under 60 characters where possible, no bait. Titles take the same spelling and diacritics rules.

## Deliverable `script.md`
Use `templates/script-template.md`:
- working title, audience, word count, estimated seconds, chosen voice pace;
- 4 hook options with the chosen one and why;
- full script with time markers, story beat numbers, scene numbers, and each sentence tagged with its claim id (C1, C2...);
- quotations listed separately with exact Arabic, diacritics and reference;
- on-screen text suggestions with exact spelling and the source chip for each quote;
- **English subtitle draft** for every caption line, plain and exact;
- pronunciation notes for difficult words;
- the spelling review result;
- optional gentle closing line.

## Final self-check (pass all)
- Every factual sentence maps to a verified claim id.
- Quran and hadith text match the ledger exactly, character for character, including diacritics.
- The whole narration is vocalised and «اللَّه» has shadda and fatha.
- No sentence adds a detail the source does not contain.
- Readaloud time is between 45 and 60 seconds at a calm pace.
- Nothing gives a fatwa or judges a person.
- The hook is true, stops the scroll, and is fulfilled by the content.
