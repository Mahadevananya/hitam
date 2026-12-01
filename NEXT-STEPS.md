# Next steps (current backlog)

Already built: sign-in gate, 5-item navigation, All-open board with fit %, HITAM internships, Career Hub (projects, tracks, portals), placements history, resume studio, tracker, admin daily update, new logo.

## Highest value
1. **Real apply links.** Many daily-listed opportunities have no official link in the pasted text. Add the company career URLs (a lookup table keyed by company, filled by the admin) so every card has a direct Apply button.
2. **Deadline reminders.** Email or push before a saved listing closes (needs Firebase Cloud Messaging or a scheduled function).
3. **Installable phone app.** Add a web manifest and service worker (PWA), or wrap `site/` with Capacitor.
4. **Official data feed.** Send `docs/CDC-DATA-REQUEST.md` so the daily paste can become an automatic feed.

## Good next
5. Admin tools: edit or hide a single listing, mark "applied by N students" (counts only), see daily sign-ins.
6. Resume: tailored bullet rewrites per listing, PDF export of the improved resume.
7. Alumni and referral directory (opt-in), mock interview practice.
8. WhatsApp digest of the day's top matches (the digest text is already generated in `data/digest.txt`).
9. Accessibility pass with a screen reader, and a Telugu/Hindi interface option.

## Housekeeping
- Keep CDC data private (Firestore only, never in the repo).
- Himalayas data must not be redistributed; it is gitignored and published only with the site.
- Run `node --test tests/*.test.js` before every push.
