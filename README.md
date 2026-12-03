# Lola's Job Board

A standalone version of the "Career" job board from Lola's Morning Board. Static site, no build step.

## Files
- `index.html` — the whole site (styles, data and script in one file).
- `pins/career.jpg` — cover photo (from the WORK Work Angelica Pinterest board).

## Open it
Double-click `index.html`, or host the folder on GitHub Pages / Netlify / Cloudflare Pages.

## Features
- Job cards with status label (open / soon / closed), pay and work mode, a "why you fit" line, and a link to the posting.
- Category filters: All, Programs, PR, Influencer, Experiential, Media (with counts).
- Search by company or role; "Hide closed" and "Only tracked" toggles.
- Tracker: set a stage per role (Saved, Applied, Interviewing, Offer, Passed) and keep notes. Summary counts at the top of the Tracker section.
- "+ Add a role" form for jobs you find yourself (removable).
- Your filters, tracker stages, notes and added roles are saved in your browser (localStorage) only.

## Updating roles
Edit only the JSON in `<script id="board-data" type="application/json">` near the top of `index.html`.

Each job looks like:
```json
{"f": "pr", "co": "Company", "title": "Role", "status": "open", "statusText": "$65K · hybrid", "why": "One line naming your <b>experience</b>.", "url": "https://link-to-posting"}
```
- `f`: one of `program`, `pr`, `influencer`, `experiential`, `media`
- `status`: `open`, `soon` or `closed`
- `url`: the exact posting, or `null` to show "Email them"
- Also update `"updated"` (YYYY-MM-DD) so the "Roles checked" date is right. The `tips` list holds the three tip cards.

## Note
The included roles were last checked October 14, 2026 (carried over from the Morning Board). Confirm each posting is still open before applying.
