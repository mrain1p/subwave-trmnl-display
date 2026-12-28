# Changelog

All notable changes to this plugin are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.0] — 2026-09-14

### Added

- **TRMNL X layouts.** Every view now targets the Framework's `lg` breakpoint
  (TRMNL X, 1040×780) as well as TRMNL OG, so the larger panel gets content
  rather than whitespace: a bigger wordmark, avatars and show title; longer
  description clamps via `data-clamp-lg` / `data-clamp-lg-portrait`; and, on X
  only, a **Coming Up** column on the half-horizontal layout listing the rest of
  the day, the show description on the half-vertical layout, the next show on
  the quadrant, and the host's tagline on the full and half-horizontal layouts.
- **Programming Guide Length** now defaults to 16 with a ceiling of 24 and caps
  TRMNL OG only; TRMNL X always fills its taller guide column.
- On TRMNL X the full layout also shows the current show's mood tags and the
  next show's description under Coming Up, which sits at the foot of the column;
  the quadrant shows the full show name.
- **TRMNL OG re-budgeted for Framework 3.3.0**, which draws descriptions at a
  12px pitch: the full layout shows up to 18 lines (was 11), half horizontal 7
  (was 2), the quadrant 7 (was 2), and half vertical gains a 3-line description.
  The host's tagline and the quadrant's NEXT line now show on OG as well.
- **Every panel measured rather than eyeballed.** Each of the four views was
  rendered at both device sizes in both orientations against the real framework
  CSS and runtime, and the painted height compared with the panel height. All
  sixteen now fill 87&ndash;100% with nothing clipped and nothing ellipsised,
  except half horizontal on a portrait TRMNL OG (72&ndash;84%, see below).
- **The quadrant lists what is coming up on TRMNL X** instead of a single NEXT
  line, which is what closed the largest remaining gap (69% &rarr; 90% filled).
- **`tools/classcheck.py`** checks every class in the markup against the shipped
  Framework stylesheet, and CI now runs it and `tools/check.py` on every push.
- **`tools/preview.py`** renders every layout for TRMNL OG and TRMNL X, both
  orientations, with the real Framework CSS and runtime &mdash; no Ruby or
  Docker needed.

### Fixed

- **Single-line clamps dropped their last character** on about half of renders
  (`YOSEMITE F...`, `WITH CLI...`). The clamp engine measures a shrink-wrapped
  element against its own width and rounds the two figures differently, so every
  clamped line now takes the full width of its column.
- **The full layout lost its guide column in portrait.** The two columns now
  stack (`portrait:flex--col`) and the guide takes the remaining height.
- **Guide rows that did not fit were clipped mid-row** instead of dropped. The
  overflow engine only hides `.item` children and budgets against its parent's
  height, so each row is now an `.item` carrying its own rule, inside a wrapper
  that is exactly the remaining space.
- **The NEXT line's host name was clamped a character short** (`with Da...`);
  it is no longer clamped.
- **The host's tagline was ellipsised on six of the sixteen panels.** It gets
  two lines now, which is what removed the last truncated text anywhere.
- **Half vertical truncated every guide title in portrait** (`THE TRAIL AHE...`):
  a 225px-wide cell cannot hold a fixed time column and a 16px title side by
  side, so in portrait the row stacks the time above the title.
- **The quadrant clipped its description in portrait** once the NEXT row
  stacked, and on TRMNL X reserved so much height for the description that only
  one upcoming show fitted.
- **Every block carrying `lg:flex` was given a 10px gap it did not ask for.**
  The framework's `lg:flex` sets `gap` directly and outranks the `gap--*`
  utility, so on TRMNL X the gaps came back whatever the markup said. They came
  out of the overflow budget, costing the quadrant a guide row (87% &rarr; 93%
  of the panel filled).
- **The guide's time column wrapped on TRMNL X.** "10AM&ndash;11AM" needs 83px
  at the 13px label TRMNL X uses and the column was 76px, so those rows rendered
  two lines tall. The column is 84px now, 88px on TRMNL X.
- **The quadrant showed nothing about what was coming during an unscheduled
  gap**, because its Coming Up block sat inside the on-air branch. It was the
  only one of the four views that behaved that way. The block now sits outside
  the branch, guarded so it never renders an empty header.
- **The quadrant's ON AIR badge was plain text while its NEXT badge was a
  pill**, so the hierarchy was inverted on the panel with the least room. ON AIR
  is a filled pill now, as it is on the other three views.
- **Half vertical's ON AIR and UNSCHEDULED pills hung off the centre axis** of
  an otherwise centred column.
- **A gap in the schedule hid the next show entirely.** `next_id` took the next
  hour whose id differed from the current show, so an unbooked hour set it to
  nil: the Coming Up block vanished while the guide column carried on listing a
  later show. It now finds the next booked hour. A station whose grid is fully
  booked never saw this; one with an overnight gap saw it every evening.
- **The full layout's description was under-clamped on TRMNL OG**, pushing the
  Coming Up block off the panel for long write-ups. A bare span in a block
  wrapper takes the wrapper's line height while the clamp engine measures a
  block; the description is a flex item again.

### Changed

- The half-horizontal masthead sits inside the on-air column so that, on TRMNL
  X, the guide column can run the full height beside it.
- On the NEXT line the host's name sits at the right edge of the row and the
  show title takes the free width, which is what keeps the title from being
  clamped a character short.
- **TRMNL Title Bar is a switch** rather than a Hidden / Shown menu, which is
  what TRMNL's linter now asks of a two-way choice. It is still off by default,
  and an install that had already chosen Shown keeps its bar.

## [1.1.0] — 2026-08-29

### Note

- Identified as a **community plugin** in the README, the plugin description and
  the author bio &mdash; independent of SUB/WAVE and TRMNL.

### Added

- **Masthead Subtitle field.** Free text for the line under the wordmark &mdash;
  a web address, a slogan. Blank falls back to the station's own tagline, then
  to its hostname.
- **Show Description Size field** (Large / Normal / Small), setting type size
  and line clamp together so long write-ups end in an ellipsis rather than a
  clipped line.
- **DJ Artwork treatments.** Dithered, High contrast, Outlined or Hidden. A
  1-bit panel dithers whatever it is sent, and dark low-contrast portraits
  become noise; High contrast drives the background to solid black first,
  Outlined adds a hairline edge.
- **TRMNL Title Bar field**, off by default. The full layout already carries a
  station wordmark; the bar earns its place in mashups.
- **`tools/dither_avatar.py`** &mdash; resizes to the rendered size, hardens the
  tones and applies an Atkinson dither before the image reaches TRMNL. Better
  results than any client-side treatment.
- **Plugin icon** (`icon.png`, `icon.svg`).

### Changed

- **Markup rewritten against the TRMNL Framework.** Inline styles went from 46
  to zero: `flex`/`gap` for layout, `p--`/`m--` for spacing, `bg--black` and
  `text--white` for inverted blocks, `divider` and `divider--v` for rules,
  `title`/`label`/`description` for type, and `data-clamp` in place of
  `-webkit-line-clamp`. The guide list uses `data-overflow` so the runtime drops
  rows that do not fit.
- **Responsive behaviour.** The full layout's two columns stack in portrait
  (`portrait:flex--col`), and the description clamps to fewer lines there.
- Masthead subtitle set at 12px so a long web address and the date fit on one
  line instead of truncating.
- **Alignment corrected against the real Framework defaults.** `.layout` and
  `.flex--row` both centre on both axes, and the `flex--left` / `flex--top`
  modifiers only exist compounded with a direction class &mdash; so they are now
  always paired. Every nested flex container carries an explicit `gap--*`,
  because bare `.flex` applies a 10px gap that was compounding into what looked
  like excess padding.
- **Solid rules.** `.divider` is hard-coded to border level 6, a 12px-period
  dithered pattern that renders as light dots. All rules now use
  `border--h-black` / `border--v-black`, the only unconditionally solid ones.

- **`src/shared.liquid`.** Shared markup is injected ahead of every view, so
  the one CSS rule the Framework has no utility for (a `filter`, used by the
  High contrast artwork option) is defined once there instead of in a `<style>`
  block per view.
- **An explicit "station unreachable" state.** Previously an offline station
  rendered as "Unscheduled", which reads as *nothing is booked right now* rather
  than *the plugin cannot see your station*. Now distinguished by checking that
  shows and the grid both came back.
- Both full-layout columns carry explicit widths, so a container-query base and
  `grow` cannot disagree about the split.

### Removed

- **The now-playing track line.** TRMNL's fastest refresh is 15 minutes, so a
  track name is stale more often than not. That space went to the show
  description. `/api/now-playing` is still polled for station name and tagline.

### Fixed

- Templates read form fields from `trmnl.plugin_settings.custom_fields_values`
  with a bare-name fallback, so they work whichever way TRMNL supplies them.
- Schedule blocks crossing midnight merge into one guide row instead of two.
- Unscheduled hours render an explicit state rather than a blank panel.

## [1.0.0] — 2026-08-29

First public release. Rebuilt from a private single-station plugin into one any
SUB/WAVE operator can install.

### Added

- **Station URL form field.** The only required setting. Station name, tagline,
  DJ personas, artwork and the weekly grid are all read from that station's API.
- **Masthead Subtitle field.** Free text for a web address or slogan; falls back
  to the station's own tagline, then to its hostname.
- **Show Description Size field.** Large / Normal / Small / Extra small, setting
  type size and line clamp together so long write-ups end in an ellipsis instead
  of a clipped line.
- **Station Name, Station UTC Offset, DJ Artwork and Programming Guide Length**
  fields, all optional with working defaults.
- **`half_vertical` and `quadrant` layouts**, which did not previously exist.
- **`/api/now-playing` polling**, used for masthead branding.
- Local preview via `bin/trmnlp serve`, and CI that lints pull requests and
  pushes to TRMNL on merge to `main`.

### Changed

- **`half_horizontal` rewritten.** It previously dumped raw JSON into a `<pre>`
  tag; it now renders the on-air show, host and description.
- Schedule blocks that cross midnight merge into a single row in the guide
  instead of appearing twice.
- Unscheduled hours render an explicit "Unscheduled" state rather than a blank
  panel.
- Templates read form fields from `trmnl.plugin_settings.custom_fields_values`
  with a bare-name fallback, so they work whichever way TRMNL supplies them.

- **`src/shared.liquid`.** Shared markup is injected ahead of every view, so
  the one CSS rule the Framework has no utility for (a `filter`, used by the
  High contrast artwork option) is defined once there instead of in a `<style>`
  block per view.
- **An explicit "station unreachable" state.** Previously an offline station
  rendered as "Unscheduled", which reads as *nothing is booked right now* rather
  than *the plugin cannot see your station*. Now distinguished by checking that
  shows and the grid both came back.
- Both full-layout columns carry explicit widths, so a container-query base and
  `grow` cannot disagree about the split.

### Removed

- **The now-playing track line.** TRMNL's fastest refresh is 15 minutes, so a
  track name is stale more often than not. The space went to the show
  description.

### Fixed

- Polling URL interpolation uses `{{ station_url }}`. TRMNL's help center writes
  this as `##{{ station_url }}`; the `##` is documentation escaping and is passed
  through into the fetched URL literally, degrading the plugin.

[1.2.0]: https://github.com/mrain1p/subwave-trmnl-display/releases/tag/v1.2.0
[1.1.0]: https://github.com/mrain1p/subwave-trmnl-display/releases/tag/v1.1.0
[1.0.0]: https://github.com/mrain1p/subwave-trmnl-display/releases/tag/v1.0.0
