# Ship or Die — Crew Profile Extraction

Extract Ship or Die crew profile data from the browser and save one markdown file per profile.

Reference files:

- Crew profile URLs: `crew.json`
- Crew status/rank definitions (do **not** copy into profile files): `crew_status_and_rank.md`
- Example output: `crew/chico-charlesworth.md`

Output directory:

`crew/<slug>.md`

Where `<slug>` is the final path segment of the profile URL, e.g. `https://www.ship-or-die.com/u/chico-charlesworth` → `chico-charlesworth.md`.

---

## Before starting

Ask the user:

> How many profiles should be processed in this batch? (default: **5**)

- If the user gives no number, process **5** profiles.
- If the user gives a number, process exactly that many **new** profiles (see skip rules below).
- Do **not** start extraction until the batch size is confirmed.

---

## Profile queue

1. Read `crew.json` and take the `profiles` array (ordered as stored).
2. For each profile URL, derive `<slug>` from the final path segment.
3. **Skip** any profile where `crew/<slug>.md` already exists.
4. Build the queue from remaining profiles only, preserving `crew.json` order.
5. Process the first *N* profiles from that queue, where *N* is the batch size confirmed above.

If the queue has fewer than *N* remaining profiles, process all remaining profiles and report how many were left.

---

## Processing rules

**One profile at a time.** Never parallelize browser extraction across profiles.

For each profile in the batch:

1. Extract and write `crew/<slug>.md`.
2. **Pause 10 seconds** before starting the next profile (unless this was the last profile in the batch).
3. Continue until the batch is complete.

**Always use the browser** (e.g. Cursor IDE browser MCP) when reading:

- Ship or Die profile pages (`https://www.ship-or-die.com/u/<slug>`)
- Ship or Die mission pages (`https://www.ship-or-die.com/u/<slug>/ship/<id>`)
- X/Twitter profile pages (`https://x.com/<handle>` or `https://twitter.com/<handle>`)

Do **not** substitute curl, web fetch, or cached search results for live profile or X data.

Reference mission page (field layout): `https://www.ship-or-die.com/u/jack-friks/ship/6a1d44112c7a8d88497b1bfb`

---

## Browser workflow — Ship or Die profile

1. Navigate to the profile URL.
2. Lock the browser tab before interactions; unlock when done with that page.
3. Wait for the page to finish loading (heading visible, trophies/missions rendered — not stuck on "Loading dashboard").
4. Extract:

| Field | Notes |
| --- | --- |
| Name | From the main `h1` |
| Bio | Tagline/description below the name |
| X handle | From the "Follow on X" / `x.com` link; store handle and full URL |
| Crew status | Current value only: `On Deck`, `At Risk`, or `Overboard` |
| Rank | Current value only: `Noob`, `Shipper`, `Captain`, or `Legend` |
| Trophies earned | Count (e.g. `2 / 24`) plus table of **earned** trophies (not locked) with trophy name and requirement text |
| Missions | All missions from Shipped startups and/or Mission logbook tabs |

5. For missions, click **Mission logbook** (and **Shipped startups** if count > 0) to reveal all mission links.
6. For each mission link, **open the mission page in the browser** and capture:

| Field | Notes |
| --- | --- |
| Name | Mission/startup name (mission page `h1`) |
| Mission type | e.g. Marketing, Building, Ship — from profile list or mission page |
| Status | e.g. In progress, Shipped — if shown |
| URL | Full `https://www.ship-or-die.com/u/<slug>/ship/<id>` link |
| Mission bio | Tagline under the mission name on the mission page |
| Site URL | From the **Visit site** link on the mission page |
| Revenue | Dollar amount shown under Revenue (e.g. `$2,559`); use `—` if not shown |
| GitHub repo | Repo path under Commits (e.g. `jackfriks/couples-app`); link as `https://github.com/<owner>/<repo>` if no direct link |
| Total commits | Number shown under Commits |

7. If a field is missing on the page, write `—` or `Not available` rather than guessing.

**Do not** include crew status or rank **definitions** in the output file. Record only the member's current status and rank values. Definitions live in `crew_status_and_rank.md`.

---

## Browser workflow — X (Twitter) profile

Only if the Ship or Die profile exposes an X/Twitter link:

1. Navigate to the X profile URL (e.g. `https://x.com/<handle>`).
2. Wait for profile content to load (bio, following/followers visible).
3. Extract:

| Field | Notes |
| --- | --- |
| Bio | Profile description |
| Location | If shown |
| Links | Website URL and any links in bio (label + full URL) |
| Following | Numeric count |
| Followers | Numeric count |
| Pinned tweet | Text and permalink if a pinned post exists; otherwise note `None` |

4. If X profile is private, blocked, or unavailable, record what was attempted and mark fields as unavailable — do not skip the Ship or Die section.

---

## Output format

Use `crew/chico-charlesworth.md` as the template. Each file must follow this structure:

```markdown
# <Display Name>

- **Profile URL:** <ship-or-die profile url>
- **Extracted:** YYYY-MM-DD

## Ship or Die

### Name
...

### Bio
...

### X (Twitter)
- **Handle:** [@handle](https://x.com/handle)
- **URL:** https://x.com/handle

(or "Not available" if no X link on profile)

### Crew status and rank

| Field | Value |
| --- | --- |
| Crew status | ... |
| Rank | ... |

### Trophies earned

**<earned> / <total>**

| Trophy | Requirement |
| --- | --- |
| ... | ... |

(or "None" if 0 earned)

### Missions (startups)

**Shipped startups:** <n>
**Mission logbook:** <n>

(or "None" if no missions)

#### <Mission name>

| Field | Value |
| --- | --- |
| Mission type | ... |
| Status | ... |
| URL | ... |
| Mission bio | ... |
| Site URL | ... |
| Revenue | ... |
| GitHub repo | ... |
| Total commits | ... |

(repeat `####` block for each mission)

## X (Twitter) profile

(omit this entire section if no X link on Ship or Die profile)

- **Profile URL:** https://x.com/<handle>
- **Extracted:** YYYY-MM-DD

### Bio
...

### Location
...

### Links

| Label | URL |
| --- | --- |
| ... | ... |

### Following / followers

| Metric | Count |
| --- | --- |
| Following | ... |
| Followers | ... |

### Pinned tweet

**Text:**
> ...

**Link:** ...
**Date:** ... (if shown)
```

Use today's date for `Extracted` fields.

---

## After each batch

When the batch is complete, **stop** and ask the user for review:

1. List every `<slug>.md` file created in this batch (with paths).
2. Summarise each profile in one line (name, status, rank, mission count, whether X data was captured).
3. Ask:

> Please review the files above. Reply **approve** to continue with the next batch, or tell me what to fix before continuing.

- Do **not** start the next batch until the user approves.
- If the user requests fixes, apply them, then ask for approval again.
- After approval, ask again how many profiles to process in the next batch (default: **5**), then repeat from [Profile queue](#profile-queue).

---

## Error handling

- **Page fails to load:** Retry once after a 5-second wait. If still failing, write a minimal markdown file noting the failure and continue to the next profile after the 10-second pause.
- **No X link on profile:** Complete the Ship or Die section only; omit the X section.
- **Profile already exists:** Skip silently; do not overwrite existing files unless the user explicitly asks to refresh a specific profile.
- **Rate limiting / login walls on X:** Record the blocker in the X section; do not invent data.

---

## Checklist per profile

- [ ] Navigated to Ship or Die profile in browser
- [ ] Extracted name, bio, status, rank, trophies, missions
- [ ] Opened each mission page in browser and captured bio, site URL, revenue, GitHub repo, commits
- [ ] Opened X profile in browser (if link exists)
- [ ] Wrote `crew/<slug>.md`
- [ ] Did not include crew status/rank definitions
- [ ] Paused 10 seconds before next profile
