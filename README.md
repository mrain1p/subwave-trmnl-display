<p align="center">
  <img src="icon.png" alt="" width="160">
</p>

# SUB/WAVE Radio for TRMNL

[![Buy me a coffee on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/mrain1p)

> **A community plugin.** Built and maintained independently by a SUB/WAVE
> operator. Not affiliated with, endorsed by, or supported by
> [SUB/WAVE](https://www.getsubwave.com/) or [TRMNL](https://trmnl.com) — please
> raise issues here rather than with either of them.

A TRMNL plugin that shows what's on air, who's hosting, and the rest of the day's
programming for any self-hosted [SUB/WAVE](https://www.getsubwave.com/) internet
radio station.

Paste your station URL. Everything else — station name, tagline, DJs, artwork,
the full 7×24 schedule — is read from your own station's API. No account, no API
key, no third-party service in the middle.

Built for both **TRMNL OG** and **TRMNL X**. The larger panel gets a bigger
masthead and artwork, longer show descriptions, more guide rows, and on the
half-horizontal layout a second column listing the rest of the day.

![The full layout, 800×480](docs/full.png)

## Requirements

- A SUB/WAVE station reachable from the public internet. TRMNL fetches the data
  from its own servers, so a LAN address or a `.local` hostname will not work.
- Nothing else. SUB/WAVE serves `/api/schedule` and `/api/now-playing` with open
  CORS and no authentication.

## Install

> **Pending approval in the TRMNL recipe store.** Once it is listed you will be
> able to install it in one click from Recipes. Until then, import the plugin
> export below — it takes about a minute and needs no tooling.

### Import the plugin export

1. Download **[`dist/subwave-radio-trmnl.zip`](dist/subwave-radio-trmnl.zip)**
   (use GitHub's download button, not "view raw").
2. In TRMNL, open **Plugins → Private Plugin → Import new** and choose the zip.
   The plugin is created and added to your playlist automatically.
3. Open its settings and set **Station URL** to your station's public origin,
   for example `https://radio.yourstation.com`. **No trailing slash.**

That is the whole setup. Station name, tagline, DJs, artwork and the full 7×24
schedule all come from your own API.

### From source

Only needed if you want to change the templates or contribute back.

```sh
git clone https://github.com/mrain1p/subwave-trmnl-display.git
cd subwave-trmnl-display
bundle install                    # needs Ruby >= 4.0
bundle exec trmnlp login          # or export TRMNL_API_KEY=...
```

Install through Bundler rather than `gem install trmnl_preview`. The gem declares
`ruby >= 3.4` but depends on `trmnl-liquid`, which needs **4.0**, so a plain
`gem install` quietly falls back to 0.3.2 — a version with no `push` command at
all. Bundler reports the real conflict instead of hiding it.

Change `id:` at the top of `src/settings.yml` to your own plugin's id — or delete
the line to create a new one — then `bundle exec trmnlp push`.

## Configuration

Only the first field is required.

| Field | Type | What it does |
| --- | --- | --- |
| **Station URL** | url | Your station's public origin, e.g. `https://radio.yourstation.com`. **No trailing slash.** |
| **Station Name** | string | Overrides the wordmark. Blank uses the name your station reports. |
| **Masthead Subtitle** | string | The line under the wordmark. Blank uses your station's tagline; type your own to show a web address. |
| **Station UTC Offset** | number | Only needed if your TRMNL sits in a different time zone than the station. See [Time zones](#time-zones). |
| **DJ Artwork** | select | Dithered / High contrast / Outlined / Hidden. Dark art dithers into noise on 1-bit panels &mdash; see [DJ artwork](#dj-artwork). |
| **Show Description Size** | select | Large / Normal / Small. Sets type size and how many lines fit before the description ellipses. |
| **Programming Guide Length** | number | 3–24 blocks in the guide column on the full layout on TRMNL OG, which fits about 11. Rows that do not fit are dropped. TRMNL X always fills its taller column. |

## Layouts

All four TRMNL layouts are implemented. The screenshots are TRMNL OG (800×480);
on TRMNL X (1040×780) every layout scales up and shows more &mdash; the
half-horizontal layout, for instance, gains a Coming Up column.

| | |
| --- | --- |
| **Half horizontal** — 800×240 | **Quadrant** — 400×240 |
| ![](docs/half-horizontal.png) | ![](docs/quadrant.png) |

**Half vertical** — 400×480

![](docs/half-vertical.png)

## How it works

The plugin polls two endpoints and merges them:

```
{{ station_url }}/api/schedule      → shows, personas, the 7×24 grid
{{ station_url }}/api/now-playing   → station name and tagline
```

TRMNL exposes the merged payloads as `IDX_0` and `IDX_1`. The templates walk the
grid to find the block covering the current hour, merge runs that cross midnight,
and skip unscheduled hours rather than rendering an empty panel.

There is deliberately **no "now playing" track line.** TRMNL's fastest refresh is
15 minutes, so a track name on an e-ink panel is wrong more often than it's right.
That space goes to the show description, which stays true for the whole block.
`/api/now-playing` is still polled — `dj.station` and `dj.tagline` are what let the
masthead configure itself.

## Local development

```sh
export STATION_URL=https://radio.yourstation.com
bin/trmnlp serve
```

Open <http://localhost:4567>. `bin/trmnlp` uses the Ruby gem if you have it and
falls back to the Docker image if you don't. Edit anything in `src/` and the
preview reloads.

Without Ruby or Docker, `tools/preview.py` renders every layout for TRMNL OG
and TRMNL X in both orientations and serves them locally:

```sh
pip install python-liquid
export STATION_URL=https://radio.yourstation.com
python tools/preview.py --serve
```

It loads the real Framework CSS and runtime from trmnl.com, so line clamps and
overflow behave as they do on the device. `--at 2026-09-10T17:30` renders as of
a given UTC time.

## Deploying from GitHub

Create `.github/workflows/trmnl.yml` with the following. It lints every pull
request and pushes to TRMNL on every commit to `main`:

```yaml
name: TRMNL

on:
  pull_request:
  push:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # repo-specific checks: settings.yml parses, no undefined Liquid
      # variables, no inline styles, no off-scale size tokens, no merge markers
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install pyyaml
      - run: python tools/check.py

      # TRMNL's own linter -- the same checks the submission reviewer runs
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.4"
      # Pin the major. `lint` and `push` do not exist before 0.9.0, and 0.9+
      # needs Ruby >= 3.4 -- an unpinned install silently falls back to 0.3.2,
      # which fails with: Could not find command "lint".
      - run: gem install trmnl_preview -v "~> 0.11"
      - run: trmnlp version
      - run: trmnlp lint

  push:
    needs: check
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.4"
      - run: gem install trmnl_preview -v "~> 0.11"
      - run: trmnlp push --force
        env:
          TRMNL_API_KEY: ${{ secrets.TRMNL_API_KEY }}
```

Then add one repository secret:

> Settings → Secrets and variables → Actions → New repository secret
> **Name** `TRMNL_API_KEY` **Value** your key from TRMNL account settings

The push targets the plugin id in `src/settings.yml`. **If you forked this repo,
change that id first** — otherwise CI pushes at a plugin your key doesn't own and
fails.

## Notes and limits

### Time zones

SUB/WAVE publishes the schedule grid in station-local time and reports its IANA
zone in the payload, but TRMNL's Liquid has no filter that converts an IANA zone
to a UTC offset. The plugin therefore renders in **the TRMNL device's own time
zone**, which is correct when you're running your own station at home. If your
panel lives somewhere else, set Station UTC Offset by hand.

The clean fix is upstream: if `/api/schedule` also returned a numeric
`utcOffset`, the template could read it and the field could disappear.

### Trailing slashes

Field values are interpolated into the polling URL verbatim, and `{% assign %}` tags
don't execute there, so the URL can't be normalised inside the plugin. A trailing
slash produces `//api/schedule` and a 404.

### DJ artwork

Persona artwork is loaded cross-origin from your station on every refresh. If
your server is slow or briefly down, you get an empty box.

A 1-bit panel dithers whatever you send it. Dark, low-contrast portraits turn
into noise, because a flat mid-dark region is the worst case for dithering: half
the pixels end up on. The **DJ Artwork** setting offers three treatments —
plain dithering, a contrast push that drives the background to solid black
before the panel dithers, and a hairline outline that separates the portrait
from the page.

The bigger win is upstream, in what your station serves.
`tools/dither_avatar.py` fixes the tones before TRMNL ever sees the image:

```sh
python tools/dither_avatar.py cliff.png cliff-tuned.png
```

It autocontrasts, lifts the shadows (gamma 1.8 by default, tuned to SUB/WAVE's
persona art, which runs very dark), sharpens, and leaves the result grayscale so
TRMNL can dither it at whatever size each layout needs. Serve that from your
station and every slot improves at once.

`--mode dither` also applies an Atkinson dither and returns 1-bit at an exact
size. Atkinson propagates only 6/8 of the error and discards the rest, so it
clips toward pure black and white instead of spreading grey — but only use it
when you control the final pixel size, since scaling an already-dithered image
destroys the pattern.

## Checks before pushing

```sh
python tools/check.py
```

Verifies `settings.yml` parses, and that no template carries an undefined Liquid
variable, an inline `style` attribute, an `<img>` missing `image-dither`, or a
leftover merge marker.

```sh
python tools/classcheck.py
```

Checks every CSS class in the markup against the shipped Framework stylesheet.
A class that does not exist fails silently &mdash; the markup renders, just
without the styling &mdash; so nothing catches it until a panel looks wrong on a
device you did not test. CI runs both on every push.

The YAML check is the one that matters: TRMNL silently ignores a `settings.yml`
it cannot parse rather than reporting an error, so a stray `: ` inside an
unquoted description can drop every form field without any visible failure.

## Changelog

See [CHANGELOG.md](CHANGELOG.md). Current release: **1.2.0**.

## License

[MIT](LICENSE).

SUB/WAVE is a project of [getsubwave.com](https://www.getsubwave.com/) and TRMNL
is a product of [trmnl.com](https://trmnl.com). This plugin is an independent
community contribution to both, and neither project is responsible for it.
"SUB/WAVE" and "TRMNL" are used here only to say what the plugin works with.

## Support

SUB/WAVE Radio for TRMNL is free. If it's useful to you, you can
[buy me a coffee on Ko-fi](https://ko-fi.com/mrain1p) ☕
