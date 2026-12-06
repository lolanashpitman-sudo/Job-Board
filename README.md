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
- Search by company or role, a tier picker, and "Only new" / "Hide closed" toggles.
- Roles the daily check finds get a red **New** badge for 3 days and sort to the top of Open roles.
- **Your pipeline**: columns for Saved → Applied → Interviewing → Offer. Picking a stage on a card (or the quick button: Save, Mark applied, Got interview, Got offer) moves it out of Open roles and into that column. Passed roles go to a collapsed "Passed" list. Every move can be undone from the pop-up.
- The whole pipeline folds down to its summary line with the Hide / Show button (remembered next visit). Applied is sorted with follow-ups due first, then newest applications.
- Applications with no update for 30 days (no follow-up, no stage change) move automatically to a collapsed "No response" list; pick a stage to bring one back.
- Marking a role Applied records today's date (editable). After 7 days with no follow-up, the card shows a "Follow up" nudge; tap Done to log the follow-up and reset the timer.
- Tracked roles keep a copy of their card, so they stay in your pipeline even if the daily check later removes the posting.
- "+ Add a role" form for jobs you find yourself (goes straight into Saved; removable).
- Your filters, pipeline, dates, notes and added roles are saved in your browser (localStorage) only, so they don't sync between devices.

## Daily update
A cloud scheduled task ("Lola's Job Board daily check") runs every day at 7:00 AM Central. It checks every role, adds posting links, marks closed roles, removes ones closed over 2 weeks, searches for new roles every day (including a watch list: Partiful, Airbnb, Resy, Wonder, Grubhub, Depop, OpenTable, SevenRooms, Etsy, Dorsia, Krupp Group, Apple, Google) plus about 10 similar companies a day (restaurant and booking apps, event apps, resale and DTC brands, NYC hospitality groups, boutique PR agencies), adds up to 6 a day, and pushes to GitHub so the site redeploys. Manage it at https://claude.ai/code/routines/trig_01Ddj8iYcexbKPkavWiaTp8c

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
