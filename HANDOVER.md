# HANDOVER: HITAM Opportunities Intelligence ("Find your path.")

Everything you need to continue this project is in this zip. Start with section 2.

## 1. What this is
A free web app for HITAM engineering students. They sign in with their `@hitam.org` Google account, upload a resume, and see every opportunity (campus drives, internships, hackathons, live company roles, HITAM's own internships) ranked by a personal **fit %**. It also has a Career Hub (projects, learning tracks, career portals), placement history, a resume checker, an application tracker and an admin page for the daily update.

- Live site: https://applydone.github.io/hitam-opportunities/
- Code repo (public): https://github.com/ApplyDone/hitam-opportunities (you can also just clone this)
- Brand: tagline "Find your path.", logo in `docs/brand/logo-mark.svg`, light theme, orange accent `#e8590c`, fonts Geist and Geist Mono.

## 2. Run it in 3 minutes (Windows, Mac or Linux)
You need only **Node.js 20 or newer** (https://nodejs.org). There is nothing to install: no `npm install`.

```
node build.js          # builds dist/ and site/
node serve.js          # open http://localhost:5177/?preview
node --test tests/*.test.js   # 57 tests, should all pass
```
`?preview` on localhost skips sign-in and loads sample data, so you can see the whole app straight away.
Same commands as `npm run build`, `npm run serve`, `npm test`.

## 3. How it is built (simple)
| Part | What |
|---|---|
| App | Plain JavaScript, HTML, CSS. No framework. Files in `src/` are joined into ONE html file by `build.js` (order is in `build.js`) |
| Login | Firebase Authentication (Google), only `@hitam.org` plus one admin account |
| Database | Firebase Firestore: `users/{uid}` (private profile), `notices` (student posts), `cdc/{opps|projects|portals|tracks}` (daily admin data) |
| Hosting | GitHub Pages |
| Daily jobs | GitHub Actions (`.github/workflows/daily-jobs.yml`), every 6 hours: tests, collect data, build, deploy |
| Data collectors | `ingest/` (Node, no dependencies): Greenhouse, Lever, Ashby, SmartRecruiters, Himalayas API, hitam.org public API |

Read `docs/ARCHITECTURE.md` for the full picture and `docs/NEXT-STEPS.md` for ideas.

## 4. Map of the code
- `src/engine.js`: eligibility and **fit % scoring** (pure functions, easy to port to any language)
- `src/cdc-import.js`, `src/cdc-seed.js`: readers for pasted CDC Explorer pages, plus project/track fit
- `src/resume.js`, `src/skills-dict.js`: resume reading and skill detection
- `src/auth.js`, `src/store.js`: sign-in, cloud sync, app state
- `src/views-*.js`: one file per screen; `src/main.js`: router and actions; `src/theme.css`: whole design
- `firebase/firestore.rules`: security rules (see section 6)
- `tests/`: automated tests

## 5. Making it work on your own accounts
The Firebase web config in `config/firebase.json` points to the original project. To run your own copy:
1. Create a Firebase project, enable **Authentication → Google** and **Firestore**.
2. Replace the values in `config/firebase.json` (these web keys are public by design).
3. Add your site address under Authentication → Settings → Authorized domains.
4. Put the admin Google email's SHA-256 (lowercase) in `config/admin.json`:
   `node -e "console.log(require('crypto').createHash('sha256').update('admin@example.com').digest('hex'))"`
5. Publish `firebase/firestore.rules` in the Firebase console, after replacing `ADMIN_EMAIL_HERE` with the admin email. **Never commit the real email.**
6. Push to GitHub, enable Pages (source: GitHub Actions) and run the "Daily jobs" workflow. Full steps in `SETUP.md`.

## 6. Privacy rules (important)
- **CDC Explorer data is internal and behind login. Never commit it to a public repo.** It is stored only in Firestore, readable by signed-in `@hitam.org` accounts. A git-ignored `seed/` folder is for local copies (it is not in this zip).
- Himalayas jobs (`data/remote.json`) may be shown on the site but not redistributed, so that file is not in this zip. `node ingest/run.js` recreates it.
- Resumes are read in the browser and never uploaded. No student names or roll numbers are stored in the placement data.
- Students should not see "CDC" wording; listings are labelled HITAM and the section is called Career Hub.

## 7. Daily admin routine
Sign in at `/#/admin` with the admin Google account, paste CDC Explorer pages (any mix of Opportunities, Multi-Stack projects, Career Portals, Learning Tracks), press Read, check the preview, press Publish. Closed cards and past deadlines are skipped; no deadline means "Rolling".

## 8. Other platforms (what to reuse)
- **Phone app (Android/iOS):** the web app is already mobile-first. Fastest route is a PWA (add a manifest and service worker) or wrap `site/` with Capacitor. A native rebuild in Flutter or React Native can reuse the logic in `src/engine.js` and `src/cdc-seed.js` (plain functions) and the same Firebase project.
- **React/Next.js or other web stacks:** keep the Firebase project, rules and `ingest/` jobs; rewrite only the `views-*.js` screens. The data shapes are documented by `cdcItemToOpp` in `src/cdc-seed.js` and the tests.
- **Backend later:** move `ingest/` to a scheduled cloud function if you outgrow GitHub Actions.

## 9. Known gaps and what to build next
- Many CDC listings have no official apply link in the pasted text; they fall back to a generic link. Adding real company career URLs is the biggest win.
- `docs/NEXT-STEPS.md` is the current backlog (reminders, PWA, official data feed, admin tools).
- `docs/CDC-DATA-REQUEST.md` is an unsent draft asking the college for an official data feed.
- `docs/PROTOTYPE-PROMPT.md` is a ready prompt for generating a high-fidelity UI prototype with ChatGPT or similar.

## 10. Zip contents
Source (`src/`), build and dev server (`build.js`, `serve.js`), collectors (`ingest/`), tests, data snapshots, Firebase rules and config, GitHub Actions workflow, docs and brand. Not included: `.git` history, `node_modules` (none needed), `dist/` and `site/` (rebuilt by `node build.js`), private `seed/` data, `data/remote.json`.
