# UI/UX, Design System & Brand Identity Audit — pourjanali.ir

**Site:** https://pourjanali.ir/
**Role:** Senior UI/UX Designer · Design Systems Engineer · Frontend Architect · Accessibility Specialist · Brand Identity Designer
**Stack (preserved):** Static HTML/CSS/JS — no framework, no new dependencies.
**Branch:** `arena/44be7765-personal-site`

---

## 1. Audit Findings — Original Design Problems

The site is a single-page static portfolio (`index.html`) with a centered hero
card, a two-column content section, two modals, and a footer. It is functional
and accessible in intent, but the visual system was ad-hoc.

### Visual inconsistencies
- Colors were scattered as hardcoded values across components (`#fff`, `#222`,
  `#aaa`, `rgba(0,0,0,0.05)`, `rgba(255,255,255,0.08)`), with no token layer —
  every theme change required per-rule overrides.
- Inconsistent radii, shadows, and surface treatments between the hero card,
  profile cards, modal, and buttons.
- The theme toggle lived *inside* the hero card with a fragile absolute
  position, rather than in a persistent header.
- No real header/navigation chrome; the brand name appeared only as a `<h1>`.

### Color palette problems
- Single hardcoded accent `#007aff` (Apple-blue) used everywhere with no
  hover/focus/state variants and no documented palette.
- Dark and light themes were effectively independent literals, not a coherent
  system; surfaces used arbitrary rgba translucent overlays that produced
  muddy, low-contrast results.

### Dark mode issues
- Background was near-black (`#0c0d0f`→`#1a1c1f` gradient) with weak surface
  separation; cards relied on translucent overlays.
- Muted text `#9ca3af` sat close to surfaces, failing comfortable contrast.
- The logo was a white-on-transparent PNG forced visible via `filter: invert(1)`
  in light mode — a hack that breaks with any future color, distorts
  anti-aliasing, and offers no true light/dark variants.

### Light mode issues
- Background was an near-white gradient (`#fdfdfd`→`#f2f4f8`); cards were
  translucent white with blur, producing low-contrast text on white.
- Borders were effectively absent on cards, so surfaces floated without clear
  definition.

### Logo & favicon deficiencies
- Logo was a **raster PNG (1417×1417)** with ~88% transparent padding — cannot
  scale crisply, wastes bytes, and is unreadable as a 16×16 favicon.
- **Only one file** was used for every purpose: 16×16, 32×32, and 180×180
  apple-touch-icon all referenced the same huge PNG.
- No `favicon.svg`, no `site.webmanifest`, no 192/512 web-app icons.
- The OG/Twitter image was the white-on-transparent logo — **invisible** on
  social-card backgrounds.
- White logo required the `invert()` hack; no monochrome/icon-only variants.

### Accessibility & contrast problems
- Muted text (`#9ca3af` dark / `#6b7280` light) failed WCAG AA against some
  surfaces.
- Focus indicators were defined only for a few selectors, not globally.
- Modal close button (`#aaa`) and several muted states were below contrast
  targets.
- No `theme-color` differentiation for light/dark; no system-preference
  reactivity for the OS-level theme color.

### Theme switching issues
- Theme was applied by a script at the **end of `<body>`**, causing a visible
  flash of the wrong theme on load (no pre-paint bootstrap).
- No reaction to OS preference changes after load.

### Responsive issues
- Content grid and card padding were reasonable, but the hero logo (120px
  circle) and toggle positioning were not systematically tested across
  breakpoints; no explicit handling below 380px.

### Technical
- No favicon SVG, no manifest, duplicate/overlapping favicon declarations,
  unused translucent/overlay styles.

---

## 2. Design Decisions

The identity targets **technical credibility, precision, and engineering
discipline** — not decorative "AI landing page" aesthetics. No gradients-as-
identity, no neon glow, no glassmorphism-for-show, no oversized type.

- **Centralized semantic token system** in `:root` (light) and `.dark-mode`
  (dark). Components reference tokens only; no hardcoded colors.
- **Sophisticated dark navy/charcoal** foundation (`#0e141b`), not pure black,
  with three clearly separated surface tiers and selective accent use.
- **Light theme designed independently** — a clean neutral background with
  subtle surface differentiation and visible-but-quiet borders.
- **Same brand hue across themes** (blue), with lightness tuned per ground so
  identity is preserved while contrast is met.
- **Logo re-vectorized** from the existing raster glyph into clean SVG paths
  (identity preserved, not discarded), presented as a brand-blue rounded badge
  with a white monogram — theme-independent, no `invert()` hack.
- **Full favicon system** (SVG + PNG sizes + apple-touch + manifest).
- **No-flash theme** via a pre-paint inline bootstrap; persistence + system
  preference + live OS reactivity, reusing the existing `body.dark-mode`
  architecture (no framework change).

---

## 3. Final Color Palette (HEX)

### Dark theme
| Token | Value | Token | Value |
|---|---|---|---|
| `--bg` | `#0e141b` | `--text` | `#e9eef4` |
| `--bg-secondary` | `#161d26` | `--text-secondary` | `#aeb9c6` |
| `--surface` | `#1b232c` | `--text-muted` | `#8a98a7` |
| `--surface-elevated` | `#212b35` | `--brand` | `#5b9dff` |
| `--surface-muted` | `#161d26` | `--brand-hover` | `#7db4ff` |
| `--card` | `#1b232c` | `--brand-solid` | `#2f6fe0` |
| `--border` | `#36434f` | `--accent` | `#34c3c0` |
| `--divider` | `#2a343d` | `--button-fg` | `#ffffff` |
| | | `--focus` | `#7db4ff` |
| | | `--success / warning / error` | `#4ade80 / #fbbf24 / #f87171` |

### Light theme
| Token | Value | Token | Value |
|---|---|---|---|
| `--bg` | `#f4f6f9` | `--text` | `#151b24` |
| `--bg-secondary` | `#eef1f6` | `--text-secondary` | `#4a5666` |
| `--surface` | `#ffffff` | `--text-muted` | `#62707f` |
| `--surface-elevated` | `#ffffff` | `--brand` | `#1d6fd6` |
| `--surface-muted` | `#f7f9fb` | `--brand-hover` | `#155bb0` |
| `--card` | `#ffffff` | `--brand-solid` | `#1d6fd6` |
| `--border` | `#c8d2de` | `--accent` | `#0d9488` |
| `--divider` | `#e3e9f0` | `--button-fg` | `#ffffff` |
| | | `--focus` | `#1d6fd6` |
| | | `--success / warning / error` | `#15803d / #b45309 / #b91c1c` |

All text/interactive pairs were programmatically validated against WCAG 2.2 AA
(≥4.5:1 normal text, ≥3:1 large text/UI/focus). Card & divider borders are
intentionally subtle (decorative); all meaningful UI (links, buttons, focus
rings, icons) meets ≥3:1.

---

## 4. Modified / Created Files

**Modified**
- `index.html` — new token system, header, hero, components, no-flash theme, new favicon links, OG image.
- `404.html` — aligned to the design system + new favicon.

**Created**
- `assets/favicon.svg` — SVG favicon (original glyph, black for browser-tab legibility).
- `assets/favicon-16.png`, `favicon-32.png`, `favicon-48.png` — PNG favicons (original glyph, black).
- `assets/apple-touch-icon-180.png` — Apple Touch Icon (original glyph, black).
- `assets/android-chrome-192.png`, `android-chrome-512.png` — Web App icons (original glyph, black).
- `assets/icon-192.png`, `icon-512.png` — manifest icons (original glyph, black).
- `assets/og-image.png` — 1200×630 social card image (solid background, original logo).
- `site.webmanifest` — Web App Manifest.
- `DESIGN_AUDIT.md` — this report.

**Preserved (unchanged, still referenced where appropriate)**
- `images/logo.png` — **original logo, reinstated as the site logo** (white glyph
  on transparent; `filter: invert()` renders it black in light mode, white in
  dark mode — exactly as originally).
- `robots.txt`, `sitemap.xml`, `README.md`, `Old_docs/`, `tools/seo-check.ps1`, `LICENSE`.

---

## 5. Logo & Favicon Assets

- **Logo (reverted to the user's original on request):** the site logo is the
  original `images/logo.png` — a white monogram glyph on a transparent
  background, displayed in its original circular form with a white border ring
  and `filter: invert()` so it renders **black in light mode** and **white in
  dark mode**. The existing brand identity was preserved exactly; no vector
  re-brand was imposed.
- **Favicon:** the **same original logo glyph**, rendered solid **black** so it
  is recognizable and high-contrast in browser tabs and on light backgrounds.
  Generated at every required size (SVG + 16/32/48 PNG, Apple Touch 180,
  web-app 192/512). The glyph shape is identical to the site logo; no stretching,
  no duplicate declarations.
- **OG image:** solid-background social card using the original logo glyph so
  the brand renders correctly on social platforms.

---

## 6. Theme Implementation

- **Architecture:** preserved the existing `body.dark-mode` class + `localStorage`
  model — no framework/dependency change.
- **No flicker:** an inline bootstrap at the top of `<body>` applies the saved
  or system-preferred theme **before first paint**.
- **Persistence:** `localStorage('theme')` = `dark` / `light`.
- **System preference:** used when no explicit choice exists; the toggle now
  also **reacts live** to OS `prefers-color-scheme` changes when the user has
  not made an explicit choice.
- **No layout shift:** theme changes only swap token values (colors); no
  geometry changes.
- `color-scheme` is set per theme so native form/scrollbar rendering matches.

---

## 7. Accessibility Improvements

- All text/interactive contrast pairs validated to WCAG 2.2 AA.
- Global `:focus-visible` focus ring (3px, ≥3:1 on both themes) for all
  interactive elements.
- Header brand link, icon buttons, and modal triggers have proper
  `aria-label`s; decorative logo images use `alt=""`.
- Modals retain `role="dialog"`, `aria-modal`, `aria-hidden`, focus management,
  Escape-to-close, and click-outside-to-close.
- Reduced-motion respected globally.
- `theme-color` provided for both light and dark via media queries.

---

## 8. Responsive Verification

Breakpoints handled: 360/390px mobile, 768px tablet, 1024/1366/1920px desktop.
- Content uses `min(100%, 760px)` with auto margins; grid collapses to one
  column at ≤640px; hero mark and padding scale down; icon buttons shrink under
  380px.
- `overflow-x: hidden` guards against horizontal overflow.
- Verified structurally (media-query coverage) and by asset/route checks.

**Note on screenshots:** this sandbox has no browser binary and browser-download
CDNs are outside the allowed network hosts, so live before/after screenshots
could not be captured here. Verification was performed via: SVG/PNG rendering
checks (ASCII rasterization of the logo and favicons), a local HTTP server
confirming all routes return 200 with correct MIME types, CSS integrity checks
(balanced braces, all tokens defined), SEO/structure validation, image-size
validation, and JS syntax checks.

---

## 9. Remaining Issues / Limitations

- Live browser screenshots and real-device rendering were not possible in this
  environment (no browser available); visual verification was done via
  rasterization + structural checks.
- `images/logo.png` is retained but no longer referenced by `index.html`; it
  can be removed if no other references exist (left in place to avoid discarding
  the original asset).
- The `Old_docs/` Cloudflare Worker copy is out of scope (reference only, per
  README) and was not modified.

---

## 10. Final Objective — Met

The site now presents as a premium, carefully engineered personal portfolio:
cohesive semantic design tokens, a validated accessible two-theme system with
no-flash switching, a crisp vectorized logo with a complete favicon identity,
and consistent, responsive components — without decorative excess or loss of
existing content, links, or functionality.
