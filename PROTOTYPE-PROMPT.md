# Prompt for generating a high-fidelity prototype (paste into ChatGPT or similar)

You are a senior product designer and front-end engineer at a top studio. Build a complete, high-fidelity, interactive PROTOTYPE of a web product, delivered as ONE self-contained HTML file (HTML + CSS + vanilla JavaScript, no frameworks, no build step, no external images). It must open by double-clicking the file and feel like a real, premium, shipped product, not a template.

## 1. THE PRODUCT
Name: HITAM Opportunities Intelligence. Tagline: "Find your path."
A free web app for engineering students at HITAM (Hyderabad Institute of Technology and Management). Students sign in with their college email and see EVERY opportunity relevant to them in one place, ranked by a personal FIT % that comes from their skills, resume, branch and year.

The problem: opportunities are scattered (campus drives, internships, hackathons, company career pages, WhatsApp forwards). Students miss deadlines and don't know what they qualify for or what to learn next.
Core promise: "Sign in, upload your resume once, and see what's open, how well you fit, and what to do next."

Users:
- Student (main user): 2nd to 4th-year B.Tech, branches CSE, CSM, CSD, CSC, CSO, IT, ECE, EEE, MECH, CIVIL. Mostly on a phone.
- Admin (one person): publishes the day's opportunity list in one paste.

## 2. DESIGN DIRECTION (strict)
Style: "Editorial precision". Premium LIGHT theme only. Calm, confident, a little warm. Think Linear, Stripe and Notion polish with a human, campus feel.
- Canvas #f6f6f3 (warm off-white), surfaces #ffffff, subtle 1px borders #e7e7e2, ink #111318, muted text #6b717c.
- One brand accent: orange #e8590c (soft tint #fff1e8, dark ink #b8460a). Use it sparingly: primary button, fit meter, key numbers, active nav. Green #0f7b53 only for "strong match".
- Fonts: Geist for UI, Geist Mono for numbers, dates and codes (Google Fonts with a system-ui fallback).
- Radius 10 to 14px, soft layered shadows, generous whitespace, clear type scale (big confident headlines, small mono eyebrows).
- Cards have hierarchy: not a uniform card grid. Use a "ticket" layout for listings: main content on the left, a fit-score stub on the right separated by a subtle divider.
- Motion: gentle fade-up on page load, 150 to 250ms hover/focus transitions, animated fit meter fill. Respect prefers-reduced-motion.
- BANNED: purple/blue gradient blobs, glassmorphism cliches, stock hero with centered headline and gradient CTA, emoji as icons, identical cards everywhere, lorem ipsum, dark mode, generic gray-on-white dashboards.
- Icons: hand-drawn inline SVG, 1.7px stroke, consistent.

Logo (inline SVG, 32x32 viewBox): a dark rounded square (#111318, radius 9) containing a white start dot at bottom-left, a dotted white trail, and an orange path that turns upward and ends in an arrow. It means "a route to a goal". Use it in the sidebar, sign-in screen and as the favicon. (Reference file: docs/brand/logo-mark.svg)

## 3. SCREENS TO BUILD (all clickable, hash-routed, working navigation)
Desktop: left sidebar. Mobile (under 860px): bottom tab bar with 5 items. Fully responsive from 360px to 1440px, no horizontal scroll.

1. SIGN-IN (gate): split layout. Left: logo, tagline "Find your path.", headline "Every opportunity at HITAM, in one place.", three proof numbers (221 campus offers on record, 43 companies hired from HITAM, 150 open roles today). Right: card with "Continue with your HITAM account" Google button, note "Use your roll-number@hitam.org account. Other emails are refused", three trust ticks (Only @hitam.org accounts, We never see your password, Your resume is read on your device). Include a "Preview" button that enters as a demo student.
2. HOME: greeting with first name, branch and year eyebrow. Four start cards (Internships open for you, Everything open at HITAM, HITAM placements, Fix my resume with score). Main column: "At HITAM right now" (4 ticket listings), "Internships and live projects at HITAM", "Best internships for you". Right column: Career Hub picks (top 3 projects with fit %), This semester card from the 4-year career calendar, resume upload nudge.
3. OPPORTUNITIES: tabs with counts (All open, Internships, Campus drives, Hackathons, Clubs & events, Company jobs optional). Search, sort (Best fit / Newest / Closing soonest), toggles "Open to me" and "Paid", city chips (Anywhere, Remote, Hyderabad, Bengaluru). Ticket listings show: type tag, source pill (HITAM / Live / Official), title, company, location, pay, duration, skill tags (green if the student has it, orange if partial), deadline badge ("2 days left", "Rolling"), Save and Apply buttons, fit % stub with a 10-segment meter. Clicking opens a right-side drawer with: why you match (score breakdown bars: Skill fit, Career track, Interest, Mode, Timing), skills you have vs gaps, eligibility (branch, year, CGPA), description, checklist, Add to calendar, Copy summary. Include "show more" and an empty state.
4. CAREER HUB: three tabs. Flagship projects (30 institutional projects with code like HUB-18, difficulty pill, abstract, tech-stack tags, fit %, expandable deliverables and "what to learn first"). Learning tracks (13 tracks with semesters, preferred branches, "For your branch" pill, fit %). Career portals (180 company career links grouped by domain with branch chips and a "For my branch" toggle).
5. PLACEMENTS: four stat tiles (offers, companies, median LPA, highest LPA), branch filter chips, a ledger of recruiters with offer-count bars and package, offers-by-branch bars, the full 4-year career calendar as accordions with "You are here".
6. RESUME STUDIO: drag-and-drop upload (PDF/DOCX/paste text) with "Use a sample resume". After a short analyzing animation show: overall score /100 as a large ring, section scores (Structure, Impact, Skills, Keywords, Formatting), top 5 fixes with before/after rewrites, skills detected (auto-filled into the profile), keyword match against a chosen listing, and a primary button "Apply to my profile" that visibly raises fit % across the app. Privacy note: the resume is read on the device.
7. APPLICATIONS TRACKER: kanban with Saved, Applied, Interview, Offer, Closed. Drag and drop, interview date picker, notes, deadline strip.
8. MORE: Skill roadmap (biggest lifts: "learn SQL to unlock 14 more opportunities"; marking skill levels re-ranks the app), Assistant (chat UI with suggested questions like "What should I apply to this week?"), Where to apply (year-by-year playbook).
9. PROFILE: name, branch and year (auto-read from roll number), CGPA, skills with 3-level rating, interests, preferred mode.
10. ADMIN (visible only with an admin demo toggle): "Today's update, in one paste". Four live counters (Opportunities, Projects, Portals, Tracks with "updated 2h ago"), large paste box, "Read" button, preview showing detected counts ("61 open, 39 closed skipped, 49 rolling"), section checkboxes, "Publish to every HITAM student".

## 4. THE FIT %
Fit = weighted blend of: skills match (largest), career track, interest in type, mode preference, timing/load. If the student is not eligible (wrong branch/year/CGPA) the score is capped at 28% and the card reads "not open to you" with the reason. Implement it in JavaScript so changing the profile or skills live-updates every % in the app. Bands: 70+ strong (green), 50 to 69 worth a look, below 50 stretch.

## 5. REALISTIC SAMPLE DATA (no lorem ipsum)
Seed at least 40 listings with believable detail: Digital India Winter Internship 2026 (National Informatics Centre, Rs 10,000/month, 3 days left), TCS CodeVita Season 14 (hackathon), Google Student Researcher 2027, Amazon SDE I Intern (Hyderabad), Qualcomm Interim Engineering Intern, Stripe New Grad, Micron India Campus Team, DRDO DRDE Gwalior Paid Internship, ISRO URSC Student Internship, plus rolling listings from Hyderabad startups. Also HITAM's own internships: Technumen AI Project Internship (3 months), Succeed International AI-driven structured intake (8 weeks), Galactix "KodeMi Labs" live project (15 agile sprints), CallHealth healthcare AI project. Demo student: "Aarav", CSE, year 4, skills Python, SQL, React, DSA, Git. Dates relative to today so deadlines always look current.

## 6. QUALITY BAR
- Everything clickable works: navigation, filters, search, sorting, drawer, save/apply state, drag-and-drop kanban, resume analysis, skill rating that re-ranks results, admin paste-and-preview.
- State persists in localStorage.
- Accessible: semantic HTML, visible focus rings, aria-labels, 44px touch targets, WCAG AA contrast, keyboard navigation, Esc closes drawers.
- Shortcuts: "/" focuses search, Ctrl+K opens a command palette.
- Clean, commented code. No console errors.

## 7. OUTPUT FORMAT
1. A 6-line design rationale (palette, type, layout idea, what makes it distinctive).
2. The COMPLETE HTML file in a single code block. Do not truncate or use "..." placeholders. If you run out of space, stop at a clean section boundary and I will reply "continue".
3. A short list of the 5 interactions to try first.

Do not ask me questions. Make confident product and design decisions and build it now.
