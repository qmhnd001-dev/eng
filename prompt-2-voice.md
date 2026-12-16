# Task 2: a clear, natural voice for the app

Context: this folder contains english-coach.html, a single-file web app (Arabic RTL UI, English learning). Work on a COPY: first save a backup as english-coach.backup2.html and never modify any backup.

Problem: the app reads English text aloud with the browser's speechSynthesis and picks the first English voice it finds. That is often a robotic, hard-to-understand voice. Fix this without changing anything else in the app.

## 1. Generate natural male English audio

Use the Python package edge-tts (pip install edge-tts). Voice: en-US-AndrewNeural (fallback en-US-GuyNeural). Use a slightly slow rate (for example --rate=-10%).

a) One MP3 per built-in text clip. These are the 40 entries of the CLIPS data in the app. Save them as audio/clip-01.mp3 ... audio/clip-40.mp3, generated from each clip's `text`.

b) One short MP3 per vocabulary word or phrase. These come from the VOCAB array and from the `words` of every clip. Save them as audio/words/<slug>.mp3, where slug is the lowercase word with every non-alphanumeric character replaced by "-".

## 2. Use the files in the app

Make the clip "Listening" step and the speaker buttons next to words play these files with an HTML audio element. Offer speed options 0.75 / 0.9 / 1.0 using playbackRate, plus play and stop buttons.

If a file fails to load (for example the audio folder is missing), fall back to the existing speechSynthesis code and keep working.

## 3. Voice setting for the fallback

Add a small dropdown that lists the device's English voices. Prefer names that contain "Natural", "Online", "Google", or "Microsoft Guy/Andrew/Ryan". Remember the choice in localStorage.

## 4. Sentence highlighting (optional)

Keep the current sentence highlighting working if possible. Use the edge-tts word or sentence boundary events to save audio/clip-XX.json with sentence start times, and highlight the current sentence while the MP3 plays. If this is too complex, skip it and tell me.

## 5. Hosting

The app must stay usable as a static site (index.html plus the audio folder). Tell me exactly which files and folders to upload to Netlify, and rename the final HTML to index.html in the output folder.

## Test and report

Test with Playwright (a Chromium is available): the clip page plays audio without errors, the fallback works when the audio folder is removed, and there are no console errors. Report the total size of the audio folder.
