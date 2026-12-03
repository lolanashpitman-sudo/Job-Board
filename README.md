# Lola's Job Board

A standalone version of the "Career" job board from Lola's Morning Board. Static site, no build step.
Live at https://lolanashpitman-sudo.github.io/Job-Board/

## Files
- `index.html` — the whole site (styles, data and script in one file).
- `pins/career.jpg` — cover photo (from the WORK Work Angelica Pinterest board).

## Features
- Job cards with a status label, pay and work mode, a priority tier (T1–T3), type and area tags, a "why you fit" line, and a link to the posting ("Find posting" searches for it when there's no link yet).
- **Type** filter: Full-time, Programs, Internships, Part-time.
- **Area** filter: Events & Hospitality, PR & Comms, Influencer & Social, Brand & Marketing, Strategy & Partnerships, Tech & Product, Media & Entertainment. Counts follow the chosen type; empty combinations are greyed out.
- Search by company or role, a tier picker, and "Hide closed" / "Only tracked" toggles.
- Tracker: set a stage per role (Saved, Applied, Interviewing, Offer, Passed) and keep notes. Summary counts at the top of the Tracker section.
- "+ Add a role" form for jobs you find yourself (removable).
- Your filters, tracker stages, notes and added roles are saved in your browser (localStorage) only.

## Daily update
A cloud scheduled task ("Lola's Job Board daily check") runs every day at 7:00 AM Central. It checks every role, adds posting links, marks closed roles, removes ones closed over 2 weeks, adds new fits on Mondays, and pushes to GitHub so the site redeploys. Manage it at https://claude.ai/code/routines/trig_01Ddj8iYcexbKPkavWiaTp8c

## Updating roles by hand
Edit only the JSON in `<script id="board-data" type="application/json">` near the top of `index.html`.

Each job looks like:
```json
{"kind": "fulltime", "area": "events", "co": "Company", "title": "Role", "tier": 2, "status": "open", "statusText": "$65K · hybrid", "why": "One line naming your <b>experience</b>.", "url": "https://link-to-posting"}
```
- `kind`: `fulltime`, `program`, `intern` or `parttime`
- `area`: `events`, `pr`, `influencer`, `brand`, `strategy`, `tech` or `media`
- `tier`: 1, 2 or 3 (your priority)
- `status`: `open`, `soon`, `check` (not confirmed yet) or `closed`
- `url`: the exact posting, or `null`
- Also update `"updated"` (YYYY-MM-DD). The `tips` list holds the tip cards.

The site is public, so don't put your GPA or private contacts' names in it.
