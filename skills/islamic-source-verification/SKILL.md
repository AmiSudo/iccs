---
name: islamic-source-verification
description: Hard gate. Verify every Quran verse, hadith, tafsir and historical claim with exact references, repeated checks, and a screen-ready source line before it can enter a script or video.
---

# Islamic Source Verification (v3)

Read `rules/ISLAMIC_CONTENT_RULES.md` first. This is a gate, not a friendly check. Nothing goes into a script before it passes.

## Step 1. Extract claims
List every sentence of the proposed topic and draft that states something religious, quotes a text, gives a reward or ruling, or tells a story detail. Give each an id C1, C2, ... Classify: quran, hadith, tafsir, fiqh, history, language, general.

## Step 2. Quran (check every ayah at least three times)
1. Find the verse in a recognised source. Safe options: Quran.com (and its API), Tanzil.net text, or a trusted mushaf. Check the terms of use. Pick ONE edition (for example Uthmani from Quran.com) and use it for every ayah in the video and in captions, screen text and voiceover script.
2. Copy the Arabic exactly as the source shows it, with every haraka, shadda, sukun, madd sign, small alef, hamza and pause mark.
3. Record: surah name Arabic + transliteration, surah number, ayah range, script edition, exact Arabic text, URL or identifier, retrieval date.
4. **Check 1: letter by letter** against the source page (haraka by haraka, not just the consonants).
5. **Check 2: word by word against a second copy** of the same verse fetched fresh from the source, not from your notes.
6. **Check 3: a printed mushaf** (Madinah mushaf if possible). If you cannot open a printed mushaf in this workspace, write in the report: "needs a printed mushaf check" and list each ayah. Never say the printed check was done if it was not.
7. If the script quotes a part of a verse, confirm the cut is complete in meaning. Never assemble two pieces into one quote.
8. If the Arabic differs between two digital sources (for example small mark differences), record both, keep the chosen edition, and flag it for the reviewer. Do not edit the text yourself.
9. Write the **screen source line** in `sources.json`: what appears on screen while the ayah is shown, for example «سورة الأحزاب · الآية ٤١». It goes under the ayah text in a quiet chip for the whole time the ayah is visible and at least 2 seconds after.
10. Write the **spoken source line** for the narration: for example «قال الله تعالى في سورة الأحزاب».

## Step 3. Hadith (check every hadith at least three times)
1. Find the wording in a traceable collection. Useful references: Sunnah.com (numbering and translation), the collection's own printed editions, Shamela, and recognised grading works.
2. Record: collection, book and chapter, hadith number with the edition or site numbering, exact Arabic with full diacritics, grading, grader, grading reference, URL, retrieval date.
3. Check the grading source itself. Grading claims like "sahih" must come from a named scholar or institution, not from a quote site.
4. **Check 1: letter by letter** against the source, **Check 2: fresh copy from the source page**, **Check 3: compare with a second site or a printed edition**. Record each check and its result.
5. If scholars differ, record the difference. Do not pick the convenient one.
6. If the narration is not found in a primary collection, do not use it. Note "not found" honestly.
7. Do not merge two narrations into one quotation.
8. Write the **screen source line**, for example «رواه البخاري (٦٤٠٥)» or «رواه مسلم (٢٦٩٤)», shown with the hadith the whole time it is on screen and at least 2 seconds after. Write the **spoken source line** too: «رواه البخاري».

## Step 4. Tafsir and history
- Tafsir: name the work and author, give volume/page or a stable reference. Say clearly it is an explanation, not revelation.
- History: name the source (for example a named classical historian). Flag anything weak or Isra'iliyyat. Never state a disputed detail as fact.
- Never attribute a saying to a scholar unless you have the exact reference.
- The human story in the video is an illustration. Never present it as a real event, a hadith or a promise.

## Step 5. Build the ledger
Write `sources.json` with the fields in `rules/ISLAMIC_CONTENT_RULES.md` section 5. One entry per claim. Status is one of verified, disputed, unverified, rejected. Include `screen_source_line`, `spoken_source_line` and `checks_run` (an array of the checks you truly did, each with date and method).

## Step 6. Write `source-report.md`
- one table row per claim with its status;
- the exact evidence (quoted Arabic with diacritics and reference);
- the checks done for each ayah and hadith (three checks each, with results);
- any check not possible here (for example printed mushaf);
- disagreements between sources;
- what could not be checked in this workspace;
- open questions for the human reviewer.

## Verdict
- **PASS**: every material claim is verified and traceable, with three checks done or clearly listed as pending. Still needs human approval.
- **CONDITIONAL**: a point is disputed or needs scholarly judgement. Hold it for the reviewer with a clear question.
- **FAIL**: a claim is invented, untraceable, mismatched or wrongly graded. Remove it or stop the video.

## Never
- Rely on memory, a quote image, a snippet, or an AI answer as evidence.
- Guess a hadith number, grading, verse number or page.
- Write "verified" when only one weak or secondary source was found.
- Change Arabic (letters or diacritics) to make it fit a caption or a scene.
- Accept an ayah or hadith with a single check.
