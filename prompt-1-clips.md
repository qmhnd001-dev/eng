# Task 1: real YouTube clips for all 40 topics

Context: this folder contains english-coach.html, a single-file web app (Arabic RTL UI, English learning, level A1+ to A2). Work on a COPY: first save a backup as english-coach.backup.html and never modify the backup.

## PART A - find real videos for all 40 topics

Use yt-dlp (pip install yt-dlp if missing) from this machine. For each topic in the list at the end, search YouTube (for example "ytsearch10:<topic> A2 English listening") and choose ONE video that:
- lasts 80-240 seconds and has English captions (prefer manual captions, else auto captions),
- is clear, slow English suitable for A1+/A2 and is not a kids' cartoon,
- has only male speakers as far as you can tell (check the title, description and thumbnail info; if you are unsure, mark it in the report),
- is different from all the other chosen videos (no duplicates, and no more than 5 videos from the same channel).

Download captions only (--skip-download --write-subs --write-auto-subs --sub-langs en --sub-format vtt). Clean them to plain text: no timestamps, no tags, no repeated lines. Add punctuation and capitalization WITHOUT changing, adding, or removing any word. Take a contiguous excerpt of 150-190 words.

If the excerpt contains any of: she, her, hers, woman, women, girl, lady, mother, sister, wife, mrs, or a clearly female name, reject that video and try the next search result.

From the excerpt ONLY, write:
- 8 useful A1+/A2 words or phrases. Each must appear word for word in the excerpt. Give each a short Arabic meaning.
- 3 comprehension questions: question, correct answer, 2 clearly wrong answers. They must be answerable from the excerpt only.

Process the topics in batches of 10 and retry on errors. NEVER invent a video, URL, caption, or text. If no suitable video exists for a topic, record {"topic": N, "status": "NOT FOUND"}.

Write packs.json (a JSON array, one object per topic) with this shape:

{"topic":1,"status":"OK","title":"...","channel":"...","videoUrl":"https://www.youtube.com/watch?v=...","approxMinutes":2,"titleAr":"عنوان عربي قصير","focus":"grammar or topic in Arabic","text":"...","words":[["word","Arabic meaning"], ... 8 items],"questions":[["question","correct","wrong1","wrong2"], ... 3 items]}

Also write report.md. For each topic list: video title, channel, URL, duration, caption type (manual or auto), and a "CHECK SPEAKERS" flag where the speaker's gender is unknown, with the timestamp 0:10-0:30 to check by hand.

Run a validation script and fix problems: every word appears in the text, every question has 4 distinct strings, every text is 150-190 words.

## PART B - put the clips into the app

In english-coach.html there is a JS array `const SEED_CLIPS = [...]` of clip objects with this shape:
{t, ar, f, text, words:[[word, meaning]], qs:[[question, correct, wrong1, wrong2]], video:"<11-character YouTube id>", channel, custom:true}

Keep the 4 existing entries (only if their videos are still valid) and add one entry per OK topic. Mapping: title -> t, titleAr -> ar, focus -> f, questions -> qs, videoUrl -> video (the 11-character id only). Keep the topic order.

Currently seeding happens only once (flag S.seeded), so new seeds would not appear for users who already opened the app. Change ONLY the seeding logic so that on every load, each SEED_CLIPS item whose video is not already in S.custom and not in a new list S.removedSeeds is added. Also make the delete button of a custom clip add its video id to S.removedSeeds. Do not change anything else in the file.

Test with Playwright (a Chromium is available): open the file, check that the clips tab shows all the seeded clips, delete one, reload, and confirm it does not come back. Check there are no console errors.

## Deliver

english-coach.html (updated), packs.json, report.md, and a short summary of which topics were NOT FOUND or need a manual speaker check.

## Topics (number: topic)

1 A morning at the market
2 My morning routine
3 What people are doing right now in the park
4 Yesterday at work
5 Places I have visited
6 Making tea at home
7 A trip by train
8 At the doctor's office
9 Buying a new phone
10 A football match
11 A lost wallet
12 Cooking rice and chicken
13 A Friday morning routine
14 At the airport
15 Learning to drive
16 A busy week schedule
17 Talking about the weather
18 Fixing a bike
19 A friend's new job
20 Buying clothes
21 A walk by the sea
22 Ordering at a restaurant
23 Studying for an exam
24 A camping trip
25 A phone call
26 How much money do you spend?
27 Weekend plans
28 A day at school
29 Working in a small shop
30 An old car
31 Visiting a farm
32 Saving water
33 Healthy habits
34 A problem at the bank
35 Learning English online
36 A cold day
37 Moving to a new house
38 A job interview
39 At the library
40 My year in review
