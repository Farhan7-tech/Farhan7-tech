# Profile design generator

Every image on the profile README (hero, buttons, section headings, project cards, toolkit marquee, footer) and the banner and footer on every public repo's README are produced by [`build.js`](./build.js). Don't hand-edit the SVGs. Change `build.js` and rebuild.

## Rebuild

```bash
cd design
npm install
npm run build                      # profile images -> ../assets
npm run stats                      # refresh stats.json from GitHub (needs the gh CLI), then build
node build.js --repos ./repos-out  # banner.svg + footer.svg for every public repo
node build.js --live ./live-out    # the "Now" and stats cards (needs GITHUB_TOKEN)
node build.js --still a.svg b.svg  # strip the grow-in animations from the 3D graph
node build.js --counter            # font subset for ../counter (the profile views Worker)
```

`npm run build` writes all 36 profile SVGs into `../assets`. Commit them, and the profile updates within a few minutes. GitHub caches images for about 5 minutes.

`--repos` writes `<repo>/banner.svg` and `<repo>/footer.svg`. Each repo keeps its copies in `.github/assets/`, so copy them there and commit in that repo.

The `Profile assets` workflow (`.github/workflows/profile-assets.yml`) runs every 6 hours. It rebuilds the "Now" and stats cards from one GitHub GraphQL call, plus the 3D contribution graph and the snake, and publishes them to the `output` branch. Only public repos are named. Private work is counted in the totals, exactly as on the profile page, but never named.

## Common edits

| To change... | Look in `build.js` for... |
| --- | --- |
| Hero headline, subtitle, meta row | `function hero()` |
| The YUSR test, CI and merged PR numbers | nothing: run `npm run stats` (they live in `stats.json`) |
| A project card's copy or tags | `cardYusr()`, `cardGraveyard()`, `cardGraveyardRun()`, `cardDawaguard()`, `cardRecallroom()`, `cardSnapbuy()`, `cardSkylink()`, `cardEmail()` |
| The "Also in the lab" list | `rows` in `cardLab()` |
| Toolkit pills | the `TOOLKIT` list |
| Section headings | the `heading(...)` calls at the bottom |
| Buttons | the `button(...)` calls at the bottom (links live in `../README.md`) |
| A repo banner (title, tagline, tags, visual) | the `REPOS` list |
| A theme's colours | the `THEMES` object |

## Performance

Chrome redraws an SVG in an `<img>` in full on every frame while anything inside it moves. The first version of these images stacked a full-canvas noise filter, animated 10px blurs, clipped drifting orbs and endless loops, and the hero alone froze the page for about half a second. The rules that keep it smooth:

- No `feTurbulence`, animated `blur()`, blend modes or canvas-wide masks. Grain is a 72px tiled PNG, and orbs and grid are gradient fills.
- Every loop has a finite count, so an image costs nothing once it settles.
- Text is visible from the first frame. Only each card's visual animates, and it finishes in about 2 seconds (`PACE` scales every delay).
- Clipping uses nested `<svg>` boxes (`clipBox`), not `<clipPath>`.
- Each SVG embeds only the glyphs it draws.

## Layout

The README column is 846px wide on desktop and about 308px on a phone. Cards use fixed pixel widths that add up to 840, so they sit side by side on desktop and stack on phones. Full-width images have an `-m` version for phones, chosen with `<picture>` and `max-width: 767px`.

## Design system

- **Themes:** every project owns a theme in `THEMES`.
  - `personal` (emerald/violet): hero frame, headings, toolkit, footer, numbers.
  - `yusr` (terracotta `#D85A30`, cream `#F4EEE2`, base `#070605`): only YUSR AI content, meaning the YUSR card, the YUSR button, the CI cards in the hero and the YUSR-WEBSITE repo.
  - `snapbuy`: receipt paper with a lime marker.
  - `skylink`: night sky with stars.
  - `graveyard`: night blue and lantern yellow, for Graveyard Shift.
  - `dawaguard`: warm paper with a terracotta alert, for DawaGuard.
  - `recall`: charcoal with recall red, for RecallRoom.
  - `holo`: holographic, for the AI Email Assistant.
  - `phosphor`: CRT terminal, for the lab card.
  - `challenge`: cobalt.
  - `diary`: warm paper.
  - `java`: espresso with Java orange, for the Prodigy tasks.
- **Visuals:** `vis*` functions draw each project's animated illustration. Cards and repo banners both use them.
  - receipt printer with a PAID stamp
  - orbit transfer with a rolling code
  - request pipeline
  - self-typing email
  - CRT listing
  - month grid
  - notebook
  - thermometer
  - guessing pointer
  - contact stack
  - sudoku solve
- **Type:** Geist (sans), Geist Mono (labels), Instrument Serif italic (accent words). Subsets of each font are embedded in every SVG, so they render the same for every visitor.
- **Surfaces:** double-bezel cards (outer tray, inner core, top highlight), soft glow orbs, film grain. Paper themes get a soft shadow instead of glow.
- **Motion:** staggered fade-up entries for visuals, using `cubic-bezier(0.32, 0.72, 0, 1)`, odometer digits, and SMIL reveals that stay hidden until they start. Motion switches off when the visitor prefers reduced motion.
- **Page themes:** profile headings and buttons ship `-light` and `-dark` variants, chosen with `<picture>`. Cards, slabs and banners carry their own surface in both modes.
- **Grid:** bento cards share one height (452) and use widths in 12-column units (800/400, 600/600, 500/700, 700/500), so the rows line up in the README.
