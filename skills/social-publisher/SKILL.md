---
name: social-publisher
description: Prepare honest platform metadata and captions, and publish only with explicit human approval for the exact post.
---

# Social Publisher (v3)

## Hard gate
Never publish, schedule, edit or delete a public post without explicit approval for that exact video, caption, account and platform. Never use browser automation or unofficial endpoints to get around platform limits. Never upload if a platform requires a label you cannot set honestly.

## Metadata per platform
Prepare separate files under `metadata/`:

### YouTube Shorts (`youtube.md`)
- Title (Arabic, honest, under 60 chars where possible; no bait).
- Description: 1–2 plain sentences, the source references (surah:ayah, collection + number + grading), honorifics, "Translation of the meaning" for any English, and a note that the content is education and not a fatwa.
- Tags: only relevant words (topic in Arabic and English, "قرآن", "حديث", "تفسير" as fits).
- Visibility: private or unlisted for review. Never public before approval.
- Audience: "not made for kids" only when true per platform rules; otherwise follow the actual rules.
- Altered or synthetic content disclosure: mark yes if the video uses realistic synthetic voice or imagery as the platform requires.

### Instagram Reels (`instagram.md`)
- Caption: short, clean, with references. Hashtags 3–8 relevant, no spam.
- Cover frame suggestion.
- Account and permissions needed.

### TikTok (`tiktok.md`)
- Caption: short Arabic line with a reference note.
- Privacy and interaction settings.
- AI-generated content label: on if synthetic voices or images are used as the platform defines. Follow the platform's current rules.
- Account and permissions needed.

## Publishing procedure
1. Inspect official API docs and connected tools. Confirm account type, scopes, upload limits and media rules.
2. If no official API is connected, produce a manual upload package: the final MP4, cover image, caption file, and a simple step list for the owner. Do not pretend to post.
3. Show the owner: file, caption, account, platform, visibility. Wait for a clear yes for each platform.
4. Publish only the approved items. Keep tokens in secret storage.
5. Check the platform response. Report the real status and URL. If processing is pending, say pending.
6. Save a record in `publishing-log.md`: date, platform, account, post URL, status, caption used, visibility.

## Analytics
Track what the platform actually provides, with the collection date: views, average watch percent, completion, likes, comments, shares, saves, follows. Do not invent numbers. Use results to pick topics and improve clarity. Never use them to justify exaggerated or sensational content.

## Never
- Write "uploaded" or "published" without a confirmed platform response.
- Change a caption to be more provocative after approval.
- Add unsupported religious claims to a title or hashtag.
