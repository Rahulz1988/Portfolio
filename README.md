# Rahul Ajithkumar — Portfolio

A single-page portfolio site built with plain HTML, CSS and JavaScript (no build step, no framework).

## Structure
```
index.html        the whole page
css/style.css      all styling
js/script.js       nav toggle, scroll reveal, footer year
assets/            put a real photo here if you want to replace the initials on the ID card
firebase.json      hosting config
```

## Before you deploy — things to double check
- The "2026 — Present" start date for the Marian Engineering College role in the Experience
  section is a placeholder. Open `index.html`, search for `2026 — Present`, and set the real date.
- Swap the `RA` initials in the ID card (`#idCard` in `index.html`) for a real photo if you'd like —
  drop the image in `assets/` and replace the `.idcard__photo` div with an `<img>` tag.
- Update the LinkedIn URL / phone / email in the footer if anything has changed since the resume.

## Deploy to Firebase Hosting

1. Install the Firebase CLI (one-time):
   ```
   npm install -g firebase-tools
   ```
2. Log in:
   ```
   firebase login
   ```
3. From inside this folder, initialize hosting (skip if `firebase.json` already exists, as it does here):
   ```
   firebase init hosting
   ```
   - Choose "Use an existing project" or create a new one in the Firebase console first.
   - When asked for your public directory, enter `.` (this folder).
   - Choose **No** for "configure as a single-page app" if asked again (already set in `firebase.json`).
   - Choose **No** to overwrite `index.html`.
4. Deploy:
   ```
   firebase deploy
   ```
5. Firebase will print a live URL like `https://your-project.web.app` — that's your site.

To make future edits: change the HTML/CSS/JS files directly, then run `firebase deploy` again.

## Local preview
Just open `index.html` in a browser, or run a tiny local server:
```
npx serve .
```
