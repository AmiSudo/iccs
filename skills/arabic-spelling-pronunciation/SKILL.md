---
name: arabic-spelling-pronunciation
description: Use before generating any Arabic voiceover and before rendering any Arabic text. Makes sure every word is written with correct spelling and full diacritics, and that the voice says every word the right way, especially Allah and Quran verses.
---

# Arabic Spelling and Pronunciation (v3, hard rules)

One wrong vowel mark in a verse or in the name of Allah is a failed video. This skill runs before voiceover and again at final QA. Skill values come from `rules/ISLAMIC_CONTENT_RULES.md`.

## 1. Write the narration fully vocalised
- Write **every word** of the narration script with full diacritics (تشكيل كامل): fatha, damma, kasra, sukūn, shadda, tanwin. Do this for the whole script, not only for the ayah and hadith.
- A text-to-speech voice reads what is written. Unvocalised Arabic lets the voice guess. Guessing is how «الله» and the ayah endings come out wrong.
- Keep the script, the voiceover text, the captions and the on-screen text identical. Fix the word one time in one place, then copy it everywhere from that place.

## 2. Names of Allah and the name «الله»
- The name of Allah is written with shadda and fatha on the lam: «اللَّه». With a case ending it is «اللَّهُ», «اللَّهَ», «اللَّهِ».
- Never write «الله», «اللة», «اللاه» or «ألله». Never drop the shadda.
- In «لفظ الجلالة» after a kasra, the hamzat wasl is not pronounced, so the text must carry the right harakat so the voice does not say a hard hamza. Check the voice sample by ear or from the alignment text.
- «اللَّهُمَّ» has shadda on the lam, fatha on the ha, shadda on the mim.
- Do not write «إن شاء الله» in narration unless the script needs it, and when you do, write it fully: «إِنْ شَاءَ اللَّهُ».

## 3. Quran and hadith
- Copy the verse with its own diacritics exactly as the source gives it. Never add, remove, move or "simplify" a mark.
- Before voiceover, compare the vocalised text against the source three times: letter by letter, against a fresh copy, and against a printed mushaf where possible.
- If the voice reads a verse wrong, stop. Regenerate with the same exact source text and adjust only model settings (model, stability, style, speaker boost) or split the verse into shorter segments at a waqf (a place where pausing is allowed). Never edit the revealed text to please the voice.
- The safest recitation of a verse is real recitation audio. A synthetic voice may read an ayah only with the owner's and a qualified reviewer's approval.
- Record every check in `sources.json` under `checks_run` with date and result.

## 4. Common traps list (check every script for these)
Read the vocalised script and check each line against this list:
- همزة القطع والوصل: «إِنَّ»، «أَنَّ»، «الَّذِي»، «الَّتِي»، «اِسْم»، «الْقُرْآن»، «الْآخِرَة».
- التاء: «رَحْمَة», «نِعْمَة», «الصَّلَاة» written with ة, «ذَهَبَتْ» with ت, «كَلِمَةٌ طَيِّبَةٌ صَدَقَةٌ».
- الألف: «عَلَى», «إِلَى», «هَذَا» with ا, «الْهُدَى» with ى.
- الشدة: «إِنَّ», «رَبُّ», «اللَّه», «مُحَمَّد», «الصَّبْر», «الْحَقّ»; doubled letters also need shadda.
- التنوين: «كَلِمَةٌ», «خَيْرًا», «شَيْءٍ» with the right case.
- الضمائر: «لَهُ», «بِهِ», «فِيهِ», «عَلَيْهِ» with kasra; «الضَّالِّينَ» has shadda and a long vowel; «الرَّحْمَنِ» has shadda.
- الألف الممدودة والمقصورة: «دُنْيَا», «مُوسَى», «عِيسَى», «إِبْرَاهِيم».
- Never write ﷺ, ﷻ or other compact ligatures in the narration text; write «صَلَّى اللَّهُ عَلَيْهِ وَسَلَّمَ» in full (and keep it outside quotations).
- Numbers and foreign words: write them in Arabic letters with vowels («ثَلَاثُ مُنْتَجَات»).

## 5. Voice pronunciation check
- Generate a short sample first: the hook line and one full ayah or hadith. Use the same voice and settings as the final.
- The agent cannot hear. So the agent must do these written checks and record them:
  1. Confirm the alignment text returned by the voice service is character-for-character the vocalised script text. Any change means regenerate.
  2. List the expected pronunciation of the 5 hardest words in simple phonetic Arabic and mark them as "needs human ear check".
  3. Compare word durations. A word that comes back far shorter or longer than its letters suggest (for example «اللَّه» coming back as one short syllable, or a verse ending cut) is a likely mispronunciation. Regenerate that segment before rendering.
- Ask the owner or reviewer to listen for: the name Allah, the ayah, the hadith, the honorifics, the case endings of the last word in each line.
- Hearing any word wrong is a HARD STOP. Regenerate, re-render, and repeat the checks.

## 6. Hard-stop list
- An ayah, hadith or the name Allah is written without its shadda or correct harakat.
- The voice audio does not say a quoted word the way the source text is written.
- The alignment text differs from the script.
- A word is spelled wrong on screen.
