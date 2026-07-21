# Dubai Development Pipeline — 3D Model

An interactive, self-contained 3D visualization of the upcoming real-estate
development pipeline across four Dubai submarkets — **Downtown Dubai**,
**Business Bay**, **Marasi Drive** and **Dubai Design District (d3)** — plus a
sales & marketing contacts directory for the developers active there.

Open `index.html` directly in a browser — no build step, no server, no
external dependencies (pure HTML/CSS/JS, CSS 3D transforms for the model).

## What it shows

**3D Pipeline Model tab**
- Each district is a ground plate holding one 3D block per project.
- Block **height = stage of progress** (short stub → full tower) and
  **colour = stage**:
  - Grey — Pre-Launch
  - Blue — Pipeline Stage
  - Amber — Early Construction
  - Rust orange — Under Construction
  - Green — Handover
- Drag to orbit, scroll (or `+`/`-`) to zoom, click a block for project
  details (developer, timeline, description, source), use the legend to
  filter by stage, and the district panel to jump/zoom to one area.

**Contacts Directory tab**
- Sales & marketing contacts for the developers/master-developers behind
  these projects, spanning C-suite, executive and team-level enquiry desks.
- Searchable and filterable by level.

## Data & methodology

Project and contact data was compiled in July 2026 from each organisation's
own public materials (official websites, investor relations pages, press
releases) and mainstream trade press (Construction Week, Zawya, AGBI,
Gulf Business, World Construction Network, Foster + Partners project pages).

**Deliberate exclusions:** the contacts directory does not include personal
mobile numbers, direct-dial extensions or personal inboxes sourced from
data-broker sites (ZoomInfo, RocketReach, SignalHire, ContactOut, LeadIQ) or
scraped from LinkedIn — those are frequently stale, resold without consent,
and unverifiable. Where no individually named person is publicly disclosed
at a level (this is almost always true at junior/team level), the row lists
the real, published department contact channel instead of a blank or a
guess. Full methodology notes are on the Contacts Directory tab.

**Freshness:** off-plan real estate timelines and org charts change often.
Treat every date, title and phone/email here as indicative and confirm
directly with the company before relying on it. This is a planning/
discussion aid, not a substitute for licensed GIS/BIM survey data or a
CRM export.

## Files

- `index.html` — the whole application (data, 3D scene, contacts table).
