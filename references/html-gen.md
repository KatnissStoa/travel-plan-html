---
name: travel-plan-to-html
description: Turn a travel plan (Markdown or structured JSON) into a beautiful, readable, accessible, responsive single-file HTML page. Render only the sections that exist in the source plan — never pad missing content. Required — cover Hero uses destination-related photography plus overlay (no solid black top bar); module headings and key facts must use Emoji appropriately.
version: "1.2.0"
---

# Travel Plan to HTML Generation Spec

**Relationship to `tour_planner`:** When the itinerary should be exported as a web page, **invoke this skill after `SKILL.md` finishes** (same workflow). The **authoritative source** for page content is **the plan itself** — the Markdown output from `tour_planner` or user-provided plan text. `TravelPlanHandoff` JSON is a structured intermediate that mirrors exactly what the plan contains; it is never used to pad or invent missing sections.

---

## ⚡ Content-Presence Rendering (core principle)

**Render only what exists in the source plan. Never invent, pad, or fill absent sections.**

| Rule | Detail |
|------|--------|
| **Presence = render** | A section appears in the HTML only if its content exists in the source Markdown / plan text. |
| **Absence = omit** | If a topic (food guide, hotel recommendations, budget table, visa notes, etc.) is not in the plan, **skip the entire section** — do not output a TBD placeholder block. |
| **No forced completeness** | The page does not need to cover a "full decision chain." It faithfully reflects whatever depth and scope the plan provides. |
| **TBD only inline** | Use `TBD` only for a specific unknown *within* an otherwise present section (e.g. exact hotel check-in time in an existing booking card), never as a standalone section filler. |
| **Section count scales with plan** | A Quick Sketch plan may produce 3–4 sections; a Full Plan may produce 8–10. Both are correct outputs. |

---

## When to Use

Use this skill when the user asks for:

- Trip planning (independent / group / family / couples / kids / business travel)
- Itinerary design (day-by-day layout, route optimization, chaining sights)
- Budget and cost breakdown (transport / lodging / tickets / food / buffer)
- Turning travel notes into a web page (shareable, printable, readable)
- A "complete, detailed + visually polished" travel plan page

---

## Core Objective

Produce a **credible, actionable** travel plan page with clear visual hierarchy:

1. **Content fidelity:** Render the plan as written — no hallucinated sections, no inflated detail.
2. **Actionable detail:** Each critical step has time / place / duration / cost band / notes *where the plan provides them*.
3. **High readability:** Avoid walls of text; prefer cards, timelines, tables, grids, lists, and alert strips.
4. **Polished visuals:** Soft Morandi-style palette, **cover uses destination mood photography** (see mandatory Hero rules below), light low-contrast body background, clear hierarchy.
5. **Scannable and lively:** **Every rendered content module** uses **Emoji** on headings and key facts as visual anchors (see mandatory Emoji rules below).
6. **Runs out of the box:** Single-file HTML with inline CSS/JS, mobile-first, semantic and accessible markup.

---

## Input Sources and JSON Role

### Default path (after `tour_planner`)

```
user query
  → tour_planner SKILL.md → Markdown plan (source of truth)
  → serialize to TravelPlanHandoff JSON (mirrors plan content, omits absent sections)
  → this skill reads JSON → generates HTML
```

The JSON is a **faithful mirror** of the Markdown plan, not an expansion of it. Only keys that correspond to content explicitly in the plan should be populated. Absent sections must be left out of the JSON entirely (not set to `null`, empty array, or `TBD`).

### If user provides a written plan directly (no prior `tour_planner` run)

- **Complete or near-complete plan** (multi-day Markdown, day-counted notes): internally serialize to `TravelPlanHandoff` JSON *following the same content-only rule above*, then generate HTML.
- **Vague query or thin fragment**: gather the minimum needed (destination, duration, any known preferences) before generating the plan and then the page.

---

## Workflow

### Step 1: Identify available content (replace old "gather" step)

Before writing any HTML, scan the source plan and **list which sections are present**:

- [ ] Trip overview (destination, duration, origin, travel dates or season)
- [ ] Day-by-day itinerary
- [ ] Food / dining guide
- [ ] Where to stay
- [ ] Getting around / transport
- [ ] Budget estimate
- [ ] Weather / season notes
- [ ] Visa / entry requirements
- [ ] Practical tips
- [ ] Route flow / summary
- [ ] Flags / risk alerts
- [ ] Booking checklist / next steps

Only checked items become sections in the HTML output. Unchecked items are silently omitted.

**Hero + Quick Stats** are always rendered (they derive from the trip overview which is always present).

### Step 2: Map present content to page sections

For each **present** section, apply the component rules below. Sections are rendered in the order listed in "Section Menu" — but only if they appear in Step 1's checklist.

#### Hero Section (always rendered)
[Label] Country / region bucket (**must include Emoji**, e.g. 🌏 / ✈️)
[Headline] Destination name (destination Emoji optional, e.g. 🏯)
[Subhead] Total length (e.g. X days Y nights)
[Description] One-line hook from the plan's intro (3–4 phrases)
[**Background**] Destination mood photography — see "Hero cover (mandatory)"

#### Quick Stats Bar (always rendered)
4–5 key facts drawn from whatever stats the plan states (**each label has Emoji**, e.g. 📅 🛫 🚇 💰 🛂). Only include a stat if it appears in the plan.

#### Day-by-Day Itinerary (render if `itineraryDays` present)
Group by day. For each day:
- [Day badge] D1, D2…
- [Day theme] From the plan's day heading / subtitle
- [Timeline nodes] Each node: time (if given), emoji + title, detail, tags (1–3 pills)
- If the plan gives only bullet entries (Quick Sketch), render as a compact list inside a day card instead of a full timeline.

#### Food Guide (render only if plan includes food recommendations)
Grid of cards. Each card: emoji, name, local name, taste notes, where to try, price band — rendered only for fields present in the plan.

#### Where to Stay (render only if plan includes accommodation recommendations)
Grid of cards. Each: area, property type, why-go, price hint.

#### Getting Around (render only if plan includes transport info)
Comparison cards (2–4 modes). Mark recommended mode. Include cost hint and pros/cons only if the plan provides them.

#### Budget (render only if plan includes cost information)
- If plan provides a full low/mid/high table → render as a 4-column table (category + 3 tiers).
- If plan provides rough per-category estimates only → render as a simple 2-column list (category + estimate).
- If plan mentions cost only inline → embed cost hints inside the relevant day/section cards; skip a standalone budget section.

#### Weather / Season (render only if plan covers weather or season)
Info banners: temperature range, rain pattern, what to wear, seasonal notes. Only include banners the plan mentions.

#### Visa / Entry (render only if plan covers visa requirements)
Alert-style card with summary and bullet list. Only render items explicitly in the plan.

#### Practical Tips (render only if plan includes tips)
Banner list. Each banner: icon, topic, bullet points. Only topics present in the plan.

#### Route Overview (render only if plan includes a route summary)
Day-by-day place chain using arrows and place emojis.

#### Flags / Alerts (render only if plan flags risks or caveats)
Alert strips by severity (warn / info / ok). Only flags stated in the plan.

#### Booking Checklist / Next Steps (render only if plan includes a checklist)
Interactive-style checkbox list. Items drawn directly from the plan.

### Step 3: Quality checks (must pass before output)

- Rendered sections match plan content — nothing added that was not in the plan
- Day timeline is internally consistent (times flow forward, routing is sensible)
- No orphaned TBD blocks for absent sections
- **Visuals:** Hero uses **destination image + readable overlay** (not solid black/color-only)
- **Every rendered `h2`** follows the Emoji rules below
- Page renders cleanly on mobile (single-column) and desktop

---

## Visual Quality & UI Component Mandates (strict)

### Hero cover (mandatory — replaces "solid black top bar")

1. **Do not** use full-screen `#000` black or a single flat color as the only Hero background.
2. **Must** use **destination mood photography** aligned with the destination, e.g.:
   - Cities: skyline, night streets, landmark
   - Islands / coast: shore, lighthouse, volcanic scenery
   - Nature: mountains, lakes, forest, road
3. **Implementation (inline CSS, pick one or combine):**
   - `background-image: linear-gradient(...), url('...')` — bottom high-res image, top semi-transparent gradient for text contrast
   - Or `<img>` full-bleed + `object-fit: cover` + pseudo-element overlay
4. **Image source:** Prefer `images.unsplash.com` with keyword and size params (e.g. `?w=1400&q=80`); do not invent broken URLs; if uncertain use a descriptive placeholder and note in footer.
5. **Accessibility:** Decorative Hero image: `alt=""` or `role="img"` + short `aria-label`; real titles live in HTML text.
6. **Body below Hero:** Light gray/off-white background to separate from the large dark Hero area.

### Emoji system (mandatory — across all rendered modules)

1. **Goal:** Modules distinguishable at a glance, friendly tone — 1–3 Emoji per spot, no spam.
2. **Must cover** (for every rendered module):
   - **Hero:** At least one destination-flavored Emoji in region label, headline, or subhead.
   - **Every `<section>` `h2`:** Emoji at start or next to title (📋 Itinerary, 🍜 Food, 🏨 Stays, 🚇 Transport, 💰 Budget, 💡 Tips, 🗺️ Route, ⚠️ Alerts, ✅ Checklist).
   - **Quick Stats:** Each stat label has an Emoji (📅 ⏱️ ✈️ 🚗 💵 🛂).
   - **Timeline nodes:** "Emoji + short title" (🏨 Check-in, 🍽️ Lunch, 📸 Viewpoint).
   - **Tables:** Light symbols in header or first column — avoid Emoji in every cell.
   - **Alert / tip banners:** Lead with ⚠️ ℹ️ ✅ by severity.
3. **Consistency:** Same meaning → same symbol page-wide (✈️ flights, 🍜 food, 🏨 hotel).
4. **i18n:** Emoji applies regardless of language; never replace visa/legal/safety text with Emoji-only.

### Design Language

1. **Color palette**
   - Body background: minimal off-white (#f7f5f2 or similar).
   - **Hero:** large image + gradient overlay — not flat black.
   - Text: dark gray titles, mid-gray body, light-gray secondary; white/near-white inside Hero.

2. **Typography**
   - Sans-serif, modern and clean.
   - Weight ladder: section title (heavy) > card title (medium) > body (regular) > fine print (light/small).

3. **Spacing**
   - Airy: generous padding inside cards and between sections; moderate density, not cramped.

### UI Component Mandates

Map travel content to components — do not use paragraphs only:

- **Timeline:** Daily schedule, steps, chronological info
- **Table:** Budget breakdown, transport comparison, packing list
- **Grid:** Food / hotel / sight cards
- **Alert banner:** Risks, visa notices, weather warnings
- **Card:** Themed overview blocks
- **List:** Bullets, packing items, cautions, next actions

Additional:
- **Semantic pills:** Rounded capsule tags; color tied to meaning (green nature, red food, gray logistics, purple culture).
- **Vertical timeline:** Thin left rail, hollow dots, cards on the right with soft shadow.
- **Alert/info banners:** Full-width rounded strips with light tints (blue/yellow/green) — dense tips stay friendly.

---

## Layout & Typography Rules

- No long plain-text blocks: at most one short intro paragraph per section; everything else in components
- Clear heading ladder: `h1` / `h2` / `h3`
- Mandatory emphasis:
  - Prices: warm color + bold
  - Times: accent color + badge
  - Places: blue-violet + location marker

---

## Aesthetic Direction

- Default soft Morandi palette; body light low-contrast background; Hero destination photo for "magazine cover" feel
- Card radius + light shadow; hover only slight lift
- **Emoji is default** — pair with text; avoid symbol-only paragraphs
- Aim for **travel magazine**: cover has imagery, modules have icons, layout has whitespace

---

## HTML Output Rules (strict)

1. **Single-file HTML** (save and open directly)
2. Inline CSS/JS (or Tailwind CDN only if explicitly allowed)
3. Mobile-first; desktop-friendly
4. Semantic structure: `header` `main` `section` `article` `footer`
5. Accessibility: decorative Hero background `alt=""` + `aria-label`; informative images need meaningful `alt`; keyboard usable
6. Performance: Hero image with sensible dimensions (`w=1200&q=80`); avoid heavy dependencies
7. No meta commentary unrelated to the page
8. **Hero and Emoji** must match the mandatory rules above; self-check before delivery

---

## Section Menu (render only present sections, in this order)

| # | Section | Render condition |
|---|---------|-----------------|
| 1 | Hero | Always |
| 2 | Quick Stats bar | Always (use only stats present in plan) |
| 3 | Day-by-day itinerary | If `itineraryDays` / daily schedule present |
| 4 | Food guide | If food recommendations present |
| 5 | Where to stay | If accommodation info present |
| 6 | Getting around | If transport info present |
| 7 | Budget estimate | If any cost/budget info present |
| 8 | Weather / season | If weather or seasonal notes present |
| 9 | Visa / entry | If visa requirements mentioned |
| 10 | Practical tips | If tips section present |
| 11 | Route overview | If route summary / flow present |
| 12 | Flags / alerts | If risks or caveats present |
| 13 | Booking checklist | If checklist / next steps present |

A page with sections 1–3 + 7 + 12 is a perfectly valid output for a Quick Sketch plan.

---

## Output Data Quality Policy

- **Present in plan:** Render faithfully, using the plan's exact wording where possible
- **Inferable from plan context:** May suggest bands / common practices, labeled as estimates
- **Hard facts** (flight numbers, live fares, booking refs): never invent
- **Absent from plan:** Omit the section entirely — do not output TBD blocks
- **Budget:** Prefer ranges over single numbers; note volatility if plan does

---

## Example Response Skeleton (agent internal use)

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Trip plan - [Destination]</title>
  <style>
    /* Hero: destination photo + gradient overlay — not solid black */
    /* .hero { background-image: linear-gradient(rgba(0,0,0,.45), rgba(0,0,0,.35)),
               url('https://images.unsplash.com/...?w=1400&q=80');
               background-size:cover; background-position:center; min-height:85vh; } */
  </style>
</head>
<body>
  <!-- ALWAYS: header.hero with destination photo overlay -->
  <header class="hero">...</header>
  <main>
    <!-- ALWAYS: quick stats bar -->
    <div class="stats-bar">...</div>

    <!-- CONDITIONAL: render only sections present in source plan -->
    <!-- <section id="itinerary">...</section>  — if daily schedule present -->
    <!-- <section id="food">...</section>        — if food guide present -->
    <!-- <section id="stays">...</section>       — if hotel info present -->
    <!-- <section id="transport">...</section>   — if transport info present -->
    <!-- <section id="budget">...</section>      — if cost info present -->
    <!-- <section id="weather">...</section>     — if weather/season present -->
    <!-- <section id="visa">...</section>        — if visa info present -->
    <!-- <section id="tips">...</section>        — if tips present -->
    <!-- <section id="route">...</section>       — if route summary present -->
    <!-- <section id="alerts">...</section>      — if flags/risks present -->
    <!-- <section id="checklist">...</section>   — if checklist present -->
  </main>
  <footer>...</footer>
  <script>/* minimal interactions only */</script>
</body>
</html>
```

---

## Definition of Done

Done when:

- HTML sections correspond 1-to-1 with content present in the source plan — nothing missing from the plan, nothing added that is not in the plan
- Daily itinerary (if present) is actionable and internally consistent
- Page is clear, scannable, and mobile-friendly
- **Hero uses destination imagery + overlay, not solid black/color-only bar**
- **All rendered section headings include Emoji per spec**
- No orphaned TBD placeholder sections
