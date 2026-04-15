# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Sun Appart Beauty** is a beauty salon booking website for a hair/lash salon in Abidjan, Côte d'Ivoire. The entire application — HTML, CSS, JavaScript, and base64-encoded images — lives in a single file: `sun-beauty-appart.html`. There is no build system, package manager, or external dependencies. Open the file in a browser to run it.

## Development Workflow

Since there is no build step, development is:

1. Edit `sun-beauty-appart.html`
2. Open (or reload) the file in a browser to test

For quick iteration, use a local static server if browser security restrictions block local resources:
```bash
python3 -m http.server 8080
# then open http://localhost:8080/sun-beauty-appart.html
```

## Architecture

### Single-File Structure

The file is organized in order:
1. `<head>` — Google Fonts imports, all CSS in a single `<style>` block (~600 lines)
2. `<body>` — HTML markup for all sections
3. `<script>` — all JavaScript, starting around line 1081

### Configuration Variables (line ~1081)

All business-specific settings are declared at the top of the `<script>` block:

```js
var WA_TEL = '2250789296455';                // WhatsApp recipient number
var WAVE_URL = 'https://pay.wave.com/m/M_ci_wiAd7Hrqqex9/c/ci/';
var OM_NUM = '07 89 29 64 55';               // Orange Money number
var APIKEY = 'METS_TON_APIKEY_ICI';          // CallMeBot WhatsApp API key (placeholder — must be set)
var SALON_EMAIL = 'Sunlappartbeauty@gmail.com';
```

**`APIKEY` is required for WhatsApp booking confirmations to work.** It must be obtained from the CallMeBot service and set here.

### Services Catalog (line ~1082)

Services are defined in the `SVCS` array. Each entry has `id`, `name`, `price` (XOF), `img` (CSS variable name for embedded base64 image), and `label`. Service `id:8` has an optional `img2` for a second image. To add/modify a service, update `SVCS` and add the corresponding `--IMG_xxx` CSS variable with the base64 image.

### Booking Flow (Multi-Step Modal)

The booking modal uses steps named `s0`–`s8`, toggled by `showStep(id)`. State is tracked in global variables: `selSvc` (selected service object), `selPay` (payment method string), `omCapture` (Orange Money captured amount).

| Step | Purpose |
|------|---------|
| `s0` | Service selection recap |
| `s1` | Personal info form (name, phone, date, time, location) |
| `s2` | Animated transition |
| `s3` | Payment method selection (Wave / Orange Money / Djamo / On-site) |
| `s4` | Orange Money manual transfer UI |
| `s5` | Wave payment countdown + deep link |
| `s6` | Djamo deep link with app-store fallback |
| `s7` | Sending confirmation (progress animation) |
| `s8` | Final recap table |

`goS1()` validates the form before advancing from `s1→s2→s3`. `startSend()` calls the CallMeBot WhatsApp API and advances to `s8`.

### Payment Integrations

- **Wave** — deep link `wave://send?...` with fallback to `WAVE_URL`; 30s countdown timer in step s5
- **Orange Money** — manual transfer to `OM_NUM`, user enters amount, copy-to-clipboard
- **Djamo** — deep link `djamo://send?...` with iOS/Android store fallback after 1.5s timeout
- **Sur place** — no payment, just booking

### Phone Validation

`filterPhone(el)` enforces Côte d'Ivoire mobile numbers: must start with `01`, `05`, or `07` and be exactly 10 digits. Input is filtered in real time.

### Geolocation

`detectGeo()` uses the browser Geolocation API then reverse-geocodes with Nominatim (`nominatim.openstreetmap.org/reverse`). A custom permission overlay is shown before the browser prompt. Users can skip and enter location manually (`fGeo` input: commune, quartier, rue).

### CSS Design System

CSS custom properties (`:root`):

| Variable | Value | Use |
|----------|-------|-----|
| `--gold` / `--gold2` / `--gold3` | `#C9A55A` / `#E8C87A` / `#F7EDD8` | Primary brand |
| `--rose` / `--rose2` / `--rose3` | `#F2D4D7` / `#E8A0A8` / `#C06070` | Accent |
| `--wv` | `#00B797` | Wave brand color |
| `--om` | `#FF7900` | Orange Money brand color |
| `--dj` | `#5B5BD6` | Djamo brand color |

Fonts (Google Fonts): **Playfair Display** (display/headings), **Outfit** (body/UI), **Cormorant Garamond** (marquee/accent).

Scroll-reveal is handled by adding `.reveal`, `.reveal-left`, or `.reveal-right` classes in HTML; `initReveal()` uses `IntersectionObserver` to add `.vis` when elements enter the viewport.

### Embedded Images

All images are base64-encoded as CSS custom properties on `:root` (e.g. `--IMG_TRESSES: url('data:image/...')`). This is why the file is ~2.3 MB. When adding new images, encode them to base64 and add a new `--IMG_xxx` variable, then reference it in `SVCS`.

## Key Conventions

- **Language**: All UI text is in French. Keep new user-facing text in French.
- **Currency**: Prices are in XOF (West African Franc). Use `fmt(n)` for formatting — it uses `Intl.NumberFormat('fr-CI', {style:'currency', currency:'XOF'})`.
- **JavaScript style**: ES5 (`var`, `function` declarations, no arrow functions, no `const`/`let`). Keep additions consistent with the existing style.
- **No external dependencies**: Do not introduce `<script src="...">` from CDNs. Keep the file self-contained.
- **Minification**: CSS and JS are not minified — keep them readable. Long style rules are on single lines per selector, matching the existing format.
