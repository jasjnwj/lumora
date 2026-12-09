# Lumora

A study app: quizzes, flashcards, school curriculum chapters, daily plan, streaks, achievements.
It is a static site (plain HTML, CSS and JavaScript). No build step.

## Put it online with GitHub Pages (free)
1. Create a GitHub account and click **New repository**. Name it e.g. `lumora`, set it to **Public**, tick **Add a README** (or leave it empty).
2. Click **Add file → Upload files** and drop in everything from this folder:
   `index.html`, `privacy.html`, `LICENSE`, `config.js`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`. Commit.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
4. After a minute your site is at `https://YOUR-USERNAME.github.io/lumora/`.
5. Open it on a phone and choose **Add to Home Screen** to install it like an app. It also works offline after the first visit.

To update the app later, upload a new `index.html` over the old one. If people still see the old version, change `lumora-v1` in `sw.js` to `lumora-v2`.

## Own domain (optional)
Settings → Pages → Custom domain, then add the DNS records GitHub shows you.

## What works on GitHub Pages
- Lessons, quizzes, chapters, flashcards (your own decks), daily challenge, review queue, streaks, achievements, search, languages, school levels, 7-day trial.
- Progress is saved in each person's own browser (localStorage).

## What does NOT work yet (needs a backend)
- AI tutor, photo questions and AI-written curriculum quizzes
- Cloud accounts, email and password login, syncing between devices
- Global leaderboard
- Real payments and Pro unlocking for other people
  (you can put a payment link in `config.js`, but granting Pro automatically needs a server)

These pieces need a service like Supabase or Firebase (free plans exist) and an AI API key kept on a server, never in this file.

## Before you invite students
- Open `privacy.html` and `LICENSE` and replace `[lumora]`, `[jazoon141@outlook.com]`, `[lumora]` and `[jazoon141@outlook.com]` with your own details. Have the policy checked by someone qualified if you can.
- If you switch on accounts, AI or analytics later, update the privacy policy first.
- The questions were written for this app. Check them before using them for exams.
