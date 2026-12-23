# Codex instruction: build the Kernelscope dashboard from `kernelscope.json`

Build a **Kernelscope** page in Prashanth's webapp: an Apple-minimal Linux kernel
dashboard showing what the kernel is, what is changing right now, who is changing
it, and how to get started. Rebuild it to look and behave like the reference
Kernelscope dashboard described below.

- Schema: `kernelscope/v1`
- The JSON is **data-only**. Do not expect render instructions inside it; this
  file is the render/build instruction.
- Data URL (canonical):
  `https://raw.githubusercontent.com/prashanthkondedath/live-feed/main/kernelscope.json`
- Load it from the same feed location/configuration the app already uses for
  `today.json` / `trending.json`, with the filename changed to
  `kernelscope.json`. If the app reads a local/static copy during development,
  use the supplied `kernelscope.json` file.
- **Do not hardcode** versions, numbers, companies, heatmap values or feature
  lists in the app. Render whatever the current JSON edition contains. The feed
  updates daily (live fields) and per mainline release (editorial sections).

---

## 1. Pulling the changing data (read this first)

### Fetch

```js
const KERNELSCOPE_URL =
  "https://raw.githubusercontent.com/prashanthkondedath/live-feed/main/kernelscope.json";

async function loadKernelscope() {
  // Cache-bust: raw.githubusercontent.com is CDN-cached for a few minutes.
  // A timestamp query (or cache: "no-store") guarantees a fresh copy.
  const url = `${KERNELSCOPE_URL}?t=${Date.now()}`;
  const res = await fetch(url, { cache: "no-store" });
  if (!res.ok) throw new Error(`kernelscope.json HTTP ${res.status}`);
  const data = await res.json();
  if (data.schema !== "kernelscope/v1") {
    throw new Error(`Unexpected schema: ${data.schema}`);
  }
  return data;
}
```

- **CORS:** `raw.githubusercontent.com` serves
  `Access-Control-Allow-Origin: *`, so a plain browser `fetch` works from any
  origin. No proxy, no API key, no auth header.
- **Do not** fetch `github.com/.../blob/...` (that returns HTML) and do not use
  the GitHub REST API for this feed (rate limits; unnecessary).

### Refresh strategy

1. Fetch on page load and render.
2. Re-fetch when the tab regains focus **and** the loaded copy is older than
   12 hours, or on a 6–12 hour interval if the page stays open. Daily is
   enough: the feed itself updates about once a day (~08:45 America/Los_Angeles).
3. Show freshness in the UI from the JSON, e.g.
   `Updated Dec 23, 2026 · data as of …` using `generated_at` / `as_of`
   formatted in the feed `timezone` (`America/Los_Angeles`) unless the app has
   an established user-timezone convention.
4. **Stale fallback:** keep the last successfully loaded copy in
   `localStorage` (key e.g. `kernelscope:last-good`). If a fetch fails, render
   the cached copy and show a subtle "showing last saved data" note. Never show
   a blank dashboard because GitHub hiccuped.
5. **Schema check:** if `schema` is not `kernelscope/v1`, still try to render
   defensively (below), but log a warning; do not crash.

### Defensive rendering (required)

- Every field may be `null` or missing in a future edition (e.g.
  `changelog_url`, `source_url`, trend `first_time_contributors`). Render
  around missing values: hide the link/row, never print `null`/`undefined`/`NaN`.
- Arrays may grow or shrink (releases, companies, subsystems, merges). Map over
  them; do not assume counts. Derive all counts from the JSON.
- Numbers that are strings in `hero.stat_tiles[].value` (e.g. `"23,816"`,
  `"~3,500"`, `"+500%"`) are display strings: print them verbatim, do not parse.
- Respect the honesty labels in the data:
  - `heatmap.subsystems[].cells[*].intensity_0_5_editorial` is an **editorial
    rating**, not a measured count. Label it as such (legend/note). Never
    present it as commits or percentages.
  - `heatmap.release_split_7_4[].share_pct_approx` is approximate: show `~50%`.
  - `who_builds.basis` explains companies are the latest published breakdown
    (7.3; 7.4 employer table is subscriber-only). Show that basis note.
  - `next_release_watchlist` items are queued/expected, not guaranteed. Show
    `status_note` and per-item `status`.
  - Surface `meta.data_quality.notes` somewhere (footer or "About this data"
    disclosure). Do not silently drop the caveats.

### What changes, and how often

| JSON fields | Cadence | Meaning |
|---|---|---|
| `generated_at`, `as_of`, `hero.live_pill`, `live.releases`, `live.recent_merges`, `live.commit_activity_52w` | **Daily** (~08:45 PT) | Live kernel.org releases, newest mainline merges, 52-week commit activity. |
| `hero.stat_tiles`, `whats_new`, `heatmap`, `who_builds`, `fundamental_shifts`, `next_release_watchlist` | **Per mainline release** (~9–10 weeks) | Editorial analysis for the current release cycle. |
| `components`, `how_it_works`, `get_started`, `glossary` | Rarely | Evergreen learning content. |

Your UI must handle a new mainline release appearing in `live.releases` /
`hero.live_pill` before the editorial sections catch up. That is normal.

---

## 2. Design system (Apple-minimal)

Match this look exactly; it is the point of the page.

- **Typography:** system font stack (`-apple-system, "SF Pro Display",
  "Helvetica Neue", Arial, sans-serif`). Big, tight headlines
  (hero ~48–64px desktop, ~36px mobile, weight 700, letter-spacing -0.02em),
  section titles ~32–40px, body 16–17px, secondary text muted grey.
- **Colour:** near-white background (`#fbfbfd`) / near-black text (`#1d1d1f`)
  in light mode; true dark (`#000` / `#161617` cards, `#f5f5f7` text) in dark
  mode via `prefers-color-scheme`. **One** accent colour (a calm blue,
  e.g. `#0066cc` light / `#2997ff` dark) for links, the live pill and selected
  states. Heatmap uses its own sequential scale (below) — the only place with
  saturated colour.
- **Surfaces:** soft rounded cards (border-radius 18–24px), hairline borders
  (`rgba(0,0,0,0.08)`), very subtle shadows, generous white space
  (section padding ~64–96px desktop, ~40px mobile; max content width ~1080px,
  centred).
- **Nav:** frosted glass sticky top bar (`backdrop-filter: blur(20px)
  saturate(180%)`, translucent background), wordmark "Kernelscope" left,
  anchor links right: Learn · Live · Heatmap · Components · Get Started.
  On mobile the links scroll horizontally; they must not clip or wrap ugly.
- **Icons:** clean inline SVG line icons (1.5–2px stroke, rounded caps),
  **no emoji icons**, no icon-font dependency. Map the JSON `icon` name strings
  via the table in §5; unknown names fall back to a generic circle/spark icon.
- **Motion:** subtle only — fade/translate-in on scroll is fine, hover lift on
  cards (translateY(-2px) + shadow), smooth anchor scrolling. Respect
  `prefers-reduced-motion`.
- **No stock-photo dependence.** Visuals are diagrams, tiles, bars and the
  heatmap built from the data (CSS/SVG). Nothing should look broken offline.

---

## 3. Page structure (in this order)

### 3.1 Hero
- Eyebrow/live pill from `hero.live_pill`: pulsing dot + `label` + `detail`
  (e.g. "● Mainline 7.4 · Released Dec 20, 2026").
- `hero.title` as wordmark/headline, `hero.tagline` as the big line
  ("The Linux kernel, made visible."), `hero.subtitle` beneath.
- Stat tiles row from `hero.stat_tiles[]`: big `value`, `label`, small `note`.
  4 tiles desktop, 2×2 mobile.

### 3.2 Live now (`#live`)
- Release cards/table from `live.releases[]`, in JSON order: moniker badge
  (mainline / stable / longterm / linux-next), `version` large,
  `released_date`, `plain_english` guidance, links to `source_url` /
  `changelog_url` / `gitweb_url` when non-null. `is_eol: true` gets a red/amber
  **EOL** badge and visually muted card.
- "Which one should I care about?" is answered by `plain_english` per card —
  do not add your own version advice.
- Release-cycle strip from `live.release_cycle[]`: 5 phases as a horizontal
  stepper (vertical on mobile) with `phase`, `duration`, `detail`.
- Recent merges list from `live.recent_merges[]`: `subject` (truncate with
  ellipsis, full text in `title`/tooltip), `author`, relative date from `date`,
  `sha_short` in mono, whole row links to `url`. Show ~10 with "show all"
  expanding to the full list.
- 52-week commit activity from `live.commit_activity_52w[]`: GitHub-style
  calendar heatmap or bar chart of weekly `total`; tooltip shows week date
  (from `week_epoch`, seconds) + total. Note the final week is partial
  (`live.commit_activity_note`).

### 3.3 What's new (`whats_new`)
- Heading uses `whats_new.release` (e.g. "What's new in 7.4") + `summary`.
- Feature cards from `whats_new.features[]`: icon, `title`, `summary`,
  `why_it_matters` (labelled, e.g. "Why it matters:"), `subsystem` as a mono
  chip. Grid: 3 cols desktop, 1 col mobile.

### 3.4 Contribution heatmap (`#heatmap`) — the centrepiece
- Title `heatmap.title`, legend for intensity 0–5, and the honesty note from
  `heatmap.intensity_scale.meaning`.
- **Dense matrix:** rows = `heatmap.subsystems[]` (26), columns =
  `heatmap.lenses[]` (5). Each cell coloured by
  `cells[lens.id].intensity_0_5_editorial` on a sequential scale
  (0 = card background/grey, 1 pale, … 5 deep saturated — e.g. blues or
  orange-red "heat"; keep text contrast ≥ 4.5:1, put the number in the cell).
  Row label: subsystem `name` + `path` in small mono.
- **Interaction:** hover (desktop) / tap (mobile) a cell → selection ring +
  explanation panel below/beside the matrix showing subsystem name, lens label,
  intensity, and `cells[lens.id].note`. Keyboard: cells are focusable buttons,
  Enter/Space selects, arrow keys move if feasible.
- **Mobile:** matrix scrolls horizontally with the subsystem label column
  sticky (`position: sticky; left: 0`) and a solid background. No clipped
  labels; this intentional scroll is the correct behaviour.
- **Dataset toggle** under the matrix, two views:
  1. *Release split:* horizontal bars from `heatmap.release_split_7_4[]`
     (`area`, `~share_pct_approx%`, `note`).
  2. *linux-next pipeline:* bars from
     `heatmap.linux_next_top_trees.trees[]` (`tree`, `commits`), with
     `as_of` + `context` + `source` shown.
- `heatmap.hottest_callouts[]` as 3 highlight cards.

### 3.5 Who builds Linux (`who_builds`)
- Title, `insight` as the verdict line, `basis` as a visible note, totals from
  `who_builds.totals`.
- Companies ranked list/bars from `who_builds.companies[]`: `rank`, `name`,
  bar scaled to `share_pct`, `changesets` + `share_pct%`, `focus_typical_areas`,
  `notable`. "Unknown affiliation" is a real row — keep it, it is the story.
- Main contributors from `who_builds.contributors[]` (rank, name, changesets,
  area) + `contributors_note` caveat.
- Roles from `who_builds.roles[]` as cards (Torvalds, stable maintainers,
  subsystem maintainers, LWN statistics).
- Trend chart from `who_builds.trend[]`: bars/line of
  `non_merge_changesets` per `release`, with `developers` annotated; handle
  `developers_approx` / null `first_time_contributors` gracefully.

### 3.6 What fundamentally changes + next release
- `fundamental_shifts[]` as verdict-first cards: icon, `title`, `verdict`
  (prominent), then `evidence` and `implication` labelled as such. Keep the
  evidence/interpretation separation visible.
- `next_release_watchlist`: heading with `version`, merge-window date,
  `status_note`, `timing_estimate` labelled as estimate, items with `status`
  chips (queued/expected).

### 3.7 Explore the kernel (`#components`)
- Search input + optional filter chips. Search matches component `name`,
  `tagline`, `path`, `key_concepts`.
- Grid of `components[]` (14): icon, `name`, `tagline`, `path` mono chip.
- Tap/click opens a **detail sheet** (modal on desktop, bottom sheet on
  mobile): `analogy`, `key_concepts[]` as chips/list, `start_here`.
  Close on backdrop tap, ✕, and Escape; focus-trap basics; return focus to the
  card on close.

### 3.8 How it works (`#learn`)
- Layer diagram from `how_it_works.layers[]`: stacked horizontal bands
  Apps → System calls → Kernel subsystems → Device drivers → Hardware, each
  with `detail`. Pure CSS/SVG.
- Worked example: `how_it_works.worked_example.title` + numbered `steps[]`.

### 3.9 Get started (`#get-started`)
- Numbered roadmap from `get_started.steps[]`: `title`, `detail`,
  `commands[]` in mono code blocks each with a **Copy** button
  (`navigator.clipboard.writeText`, button feedback "Copied" for ~1.5s;
  fallback: select the text), `links[]` as accent links.
- Long commands must wrap or scroll inside their block — never overflow the page.

### 3.10 Glossary + footer
- `glossary[]` as a two-column definition list (term bold, definition muted).
- Footer: `attribution`, `meta.sources[]` (name + role, linked), freshness line
  (`generated_at` / `as_of`), and `meta.data_quality.notes` (or an "About this
  data" disclosure containing them).

---

## 4. Responsive & accessibility rules

- Breakpoints ~1024px and ~640px. Nothing overlaps or clips at 360px wide;
  the only horizontal scroll allowed is the heatmap matrix and the mobile nav.
- Semantic landmarks (`header/nav/main/section/footer`), one `h1`, section
  `h2`s in order. Anchor ids: `learn`, `live`, `heatmap`, `components`,
  `get-started`.
- All interactive elements are real `<button>`/`<a>`, visible focus rings,
  `aria-label`s where icon-only, heatmap cells announce
  "GPU / DRM drivers, linux-next pipeline, intensity 5 of 5".
- Colour is never the only signal: heatmap cells contain their number, EOL has
  a text badge, status chips have text.
- Dates: format `released_date` / `date` for humans ("Dec 20, 2026"); keep ISO
  in `datetime` attributes. Relative times ("2 days ago") optional for merges.

## 5. Icon-name mapping

JSON `icon` values are name strings. Map them to inline SVG line icons
(Lucide-style paths are fine); unknown → generic `spark`.

| JSON icon | Draw |
|---|---|
| `display` | monitor / display |
| `bolt` | lightning bolt |
| `signal` | radio/signal waves |
| `gauge` | speedometer gauge |
| `shield` | shield (check optional) |
| `cpu` | CPU chip |
| `layers` | stacked layers |
| `drive` | hard drive / storage |
| `folder` | folder |
| `globe` | globe with meridians |
| `plug` | plug / connector |
| `compass` | compass |
| `spark` | sparkles / star |
| `battery` | battery |
| `window` | app window / layers-in-frame |
| `gem` | gem |
| `clock` | clock |
| `activity` | pulse/activity line |

## 5A. Visual assets (logo, favicon, hero, icons) — use exact URLs

The feed ships a matching asset set. `kernelscope.json` → `assets` is the
manifest and the **only** source of asset URLs:

- `assets.logo.public_url` — Kernelscope mark (rounded-square SVG)
- `assets.favicon.public_url` — favicon SVG
- `assets.hero.public_url` — 1200×630 hero/OG panel SVG (kernel layers +
  heatmap motif)
- `assets.icons[]` — `{ id, label, path, public_url }` for every icon.
  Components, what's-new features and fundamental shifts reference an
  `icon_id`; resolve `icon_id → assets.icons[].public_url`. Never build an
  asset URL by string concatenation, never guess a filename, never use the
  manifest `path` as a URL — use `public_url` verbatim, exactly as published.
  (Constructed asset URLs 404; this rule exists because it has bitten before.)

How to use them:

- **Icons are `currentColor` single-stroke SVGs** (24×24 viewBox). Preferred:
  inline the SVG markup in the DOM (fetch the `public_url` once at build time
  or bundle the files) so `color` in CSS themes them for light/dark mode and
  hover/selected states. If you use `<img src="public_url">` instead, the icon
  renders in the inherited default colour (black) and will not follow dark
  mode — only do that inside a fixed-colour chip, or apply a CSS filter.
  Size icons 20–28px in cards, 16–18px inline; keep stroke weight as authored.
- **Logo:** nav wordmark companion and footer; `<img>` is fine (self-coloured).
- **Favicon:** `<link rel="icon" type="image/svg+xml" href="…favicon public_url…">`
  using the exact manifest URL, or download it into the app's public folder at
  build time.
- **Hero/OG:** use `assets.hero.public_url` for `og:image` / `twitter:image`
  (absolute URL required — the manifest URL already is) and optionally as a
  hero-side illustration panel. It is dark; place it on dark or neutral ground.
- **Fallback if an asset 404s:** hide the icon slot (keep layout), fall back to
  the generic `spark` icon from the manifest, and log the failing `icon_id`.
  Never substitute a guessed URL, an emoji, or a hotlinked third-party icon.
  A missing icon must never break the card or shift the layout.
- Cache assets aggressively (they change rarely); cache-busting is for the
  JSON, not the SVGs.

## 6. Acceptance checklist

- [ ] Page renders entirely from fetched `kernelscope.json`; grep the app
      source: no hardcoded kernel versions, company names with numbers, or
      heatmap values.
- [ ] Fetch uses the raw URL with cache-busting; schema checked; last-good
      copy cached and used on failure with a visible note.
- [ ] Freshness line shows `generated_at`/`as_of` from the JSON.
- [ ] Hero pill + stat tiles, live releases (incl. EOL badges), release cycle,
      recent merges, 52-week activity all populate from JSON.
- [ ] Heatmap matrix: 26×5, legend, tap/hover explanation, mobile sticky
      labels, dataset toggle (release split vs linux-next), editorial-intensity
      labelling visible.
- [ ] Who-builds: companies ranked with basis note, contributors with caveat,
      roles, trend chart.
- [ ] Fundamental shifts verdict-first; 7.5 watchlist labelled queued/estimate.
- [ ] Components: search/filter works, detail sheet opens/closes (Esc,
      backdrop), focus returns.
- [ ] How-it-works diagram + Wi-Fi worked example; get-started copy buttons work.
- [ ] Light + dark mode, 360px mobile with no clipped/overlapping text,
      keyboard navigation and focus rings throughout.
- [ ] Simulate a feed update: edit a local copy (e.g. bump stable version,
      change a heatmap intensity) and confirm the page reflects it with zero
      code changes. Simulate fetch failure: cached copy renders with note.
- [ ] Assets: logo/favicon/hero/icons all load from exact `assets` manifest
      `public_url` values (grep: no constructed asset URLs); icons theme with
      light/dark via `currentColor`; a deliberately broken icon id falls back
      gracefully with no layout shift.
