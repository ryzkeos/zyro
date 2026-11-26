# Zyro AI

AI Assistant Under Arkeos.

## About

Zyro is a full chat app with two models behind one interface. Xenon 1.0 handles fast everyday tasks, and Yuruzu 1.0 handles reasoning and image understanding. Replies stream in as they are written, conversations are saved, and the app installs on a phone or desktop like a native app.

A reply can be stopped, resumed, regenerated, copied and branched, and images can be uploaded on Yuruzu. Every past chat is searchable, titles are written automatically, and chats can be pinned or renamed.

It is made to feel personal. There are 5 personas and 6 color themes, light and dark mode, and a place to add your own AI instructions. Accounts support email verification and password reset, guest mode works with no sign up at all, and push notifications keep the app useful in the background.

The app and its api run together as one Next.js project. PostgreSQL holds the accounts and conversations, Upstash Redis caches the prompts, and the provider keys stay in the environment. Version 2.1.0 is the rewrite era: the old Flask backend and Vite frontend are gone, and every route now lives inside the app.

## Credits

- Author: John Ruenz (ryzkeos)
- Published: November 1, 2026
- Models: Xenon 1.0, Yuruzu 1.0
- Built with: Next.js, React, TypeScript, Tailwind CSS, Drizzle ORM, PostgreSQL, Upstash Redis
- Credits to Gemini and Groq for the AI model providers.

## Version history

Versions v0.1 to v1.5.0 were built before this repository existed and are not tracked here. Their history is in the web-projects repository.

### v0.1 (2026-10-31) Backend And Frontend Split

- Split the project into backend and frontend folders.
- Added a backend env example and the first readme.

### v1.5.0 Model Update

- Updated the models behind Xenon and Yuruzu.

### v1.6.2 Ports In Readme

- Merged the port numbers into the readme.

### v1.6.3 Self Booting App

- App.tsx boots itself.
- Moved settings files into config folders.

### v1.6.4 (2026-11-01) Structure Import

- Imported the project into the backend and frontend structure and renamed it to zyro_ai.
- Added install and deploy scripts in scripts/.
- Fixed type imports and vite client types so tsc passes.

### v1.6.5 (2026-11-03) Prompt Cache Fix

- Fixed the reply cache key in ai_cache.py. It only used the first 500 characters of each message and the first 200 of the system prompt, so long prompts that differ later got the wrong cached reply for up to an hour.
- The key now uses the full message text and system prompt.

### v2.0.0 (2026-11-04) Next.js Rewrite

- Rewrote the app as a single Next.js project. The Flask backend and the Vite frontend are gone.
- Moved every api route into src/app/api with the same paths and the same database tables.
- Added shared server code in src/server for auth, conversations, ai providers, cache, push and email.
- Added the install and deploy scripts for the Next.js app, the PWA icons and the manifest.

### v2.1.0 (2026-11-06) Stream Errors, Model Updates And Password Toggle

- Surfaced mid stream AI errors to the client and buffered partial stream lines.
- Fixed the client crash on load for logged in users, where the list api now returns the messages and the hasMessages flag.
- Updated the Xenon model on Groq and fixed the duplicate history label and the shared persona and theme picker.
- Added the show and hide eye on the password fields and kept the logged in user across a refresh.
