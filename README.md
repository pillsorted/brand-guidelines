# PillSorted Brand Guidelines

> Source: [PillSorted Brand Asset Library](https://www.figma.com/design/Z2nkh8e6JZWs7sRTxkZzQo/PillSorted-Brand-Asset-Library?node-id=0-1) (Figma)
> This file is the single source of truth for all Claude-generated documents across PillSorted projects.

---

## 1. Colors

### Primary

Main brand colour. Which pink sits behind white text depends on the text size: see the rule below the table.

| Token | HEX | Usage |
|-------|-----|-------|
| **Brand** | `#eb1f79` | Large brand fills, highlighted headings at 24 px and up, or 18.66 px and up at Bold 700, accent lines, borders, icons |
| **Action** | `#e1146e` | Filled buttons, badges, tags and selected states with white text on them |
| **Link** | `#cc0a5a` | Text links and text-only actions (Brand Pink 700) |

**White text on pink:** Brand `#eb1f79` only behind large text, 24 px and up (or 18.66 px and up at Bold 700). Below that, for button labels, badges and tags, use Action `#e1146e`. White on Brand is 4.2:1, which meets WCAG AA for large text (3:1) but not for normal text (4.5:1). White on Action is 4.6:1.

**Pink text:** Brand `#eb1f79` is 4.2:1 on white, too low for text under 24 px, or under 18.66 px at Bold 700. Links take Link `#cc0a5a`, which is 5.6:1 on white and 4.8:1 on the Soft Pink gradient.

### Secondary

Purple harmony companion — illustration accents, badges, thumbnail backgrounds.

| Token | HEX | Usage |
|-------|-----|-------|
| **Purple 600** | `#9758a1` | Illustration accents, badges |
| **Purple 500** | `#b377be` | Lighter purple accents |
| **Gradient 400** | `Brand Pink 400 → Purple 500` | Decorative gradients |
| **Gradient 700** | `Purple 700 → Purple 500` | Dark decorative gradients |

### Accent

Subtle tints for backgrounds, tag fills, section washes, highlights — **never used as text**.

| Token | HEX | Usage |
|-------|-----|-------|
| **Brand 50** | `#fef1f8` | Very light pink tint backgrounds |
| **Brand 100** | `#fee5f3` | Light pink tint, tag fills |
| **Purple 200** | `#edddf1` | Light purple tint backgrounds |
| **Gradient 200** | `Scarlet 100 → Purple 200` | Soft gradient washes |

### Text

Typographic hierarchy — body, supporting, captions, disabled.

| Token | HEX | Usage |
|-------|-----|-------|
| **Text** | `#162948` | All headings and body copy — never use pure black |
| **Text Supporting** | `#454e5f` | Descriptions, captions, secondary info (Shuttle Gray 700) |
| **Text Placeholder** | `#5c697f` | Placeholder text, a field's resting label and its unit, in a field the patient can use (Shuttle Gray 600). In a disabled field they are Text Supporting at 64% |
| **Text Disabled** | `#b2bac7` | Text of an item that can't be picked, such as a day with no slots, and the unfilled part of a date mask. Not a disabled button or field, whose text is Text Supporting at 64% |

### Neutrals

Structural grays — borders, dividers, component surfaces.

| Token | HEX | Usage |
|-------|-----|-------|
| **Divider** | `#dcdfe5` | Horizontal rules, section separators (Shuttle Gray 150) |
| **Border** | `#dcdfe5` | Table borders, card outlines |
| **White** | `#ffffff` | Primary surface color |
| **White Smoke** | `#f6f6f9` | Subtle surface differentiation |

### Backgrounds

Page-level and surface backgrounds. **Web app (PFA):** Gradient Soft Pink on every screen that is on PFA; screens not moved yet keep their current background. **Print:** prefer White Smoke.

| Token | HEX | Usage |
|-------|-----|-------|
| **White Smoke** | `#f6f6f9` | Page background (print preferred), alternating table rows |
| **Alice Blue** | `#f6f6ff` | Info panels, callout boxes, highlighted sections |
| **White** | `#ffffff` | Default document/page background |
| **Gradient 200** | `Scarlet 100 (#fde7e6) → Purple 200 (#edddf1)` | Soft tinted background |
| **Gradient 700** | `Purple 700 → Purple 500` | Hero/feature backgrounds |
| **Gradient Soft Pink** | `#fff0f2 → #fde8f9`, top to bottom | Page background for every screen of the patient-facing web app (PFA). Its two colours are not on the primitive scales |
| **Gradient Pink Lilac** | `#f58ab9 → #c7b8ea`, at 196.71° | The circle behind a white featured icon in the patient-facing web app (PFA), and behind an option card's icon in sign-up. Its two colours are not on the primitive scales |

### Semantic

System feedback colors — success, error, info, warning. Each has a primary fill (icons, borders), a secondary fill (background) and a text colour. The primary fills are not text colours: Success and Error are below 4.5:1 on white.

| State | Primary Fill | Secondary Fill | Text | Usage |
|-------|-------------|----------------|------|-------|
| **Success** | `#19b07b` | `#d3f8e4` | `#0a7252` (Emerald 700) | Confirmations, completed states |
| **Error** | `#e84b51` | `#fde7e6` | `#b31d2e` (Scarlet 700) | Validation errors, critical warnings |
| **Info** | `#419ef0` | `#dceffd` | `#162948` (Text) | Informational callouts, tips |
| **Warning** | `#f18f0f` | `#fdefc8` | `#b1490c` (Amber Gold 700) | Caution notices, attention required |

### Color Primitives (Full Scales)

Complete 50–950 ramps for building extended palettes. The semantic tokens above should be preferred; use primitives only when a specific shade is needed.

| Family | 50 | 100 | 200 | 300 | 400 | 500 | 600 | 700 | 800 | 900 | 950 |
|--------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| **Brand Pink** | `#fef1f8` | `#fee5f3` | `#ffcbe9` | `#ffa1d5` | `#ff67b7` | `#fa3a98` | `#eb1f79` | `#cc0a5a` | `#a80c4a` | `#8c0f41` | `#560123` |
| **Shuttle Gray** | `#f6f6f9` | `#edeef1` | `#d6dae1` | `#b2bac7` | `#8895a8` | `#6a788d` | `#5c697f` | `#454e5f` | `#3c4350` | `#353a45` | `#23272e` |
| **Navy** | `#f6f6ff` | `#dceffd` | `#c1e4fc` | `#97d4f9` | `#65bcf5` | `#419ef0` | `#2c81e4` | `#236bd2` | `#2357aa` | `#224b86` | `#162948` |
| **Emerald** | `#edfcf5` | `#d3f8e4` | `#abefce` | `#74e1b3` | `#3ccb94` | `#19b07b` | `#0e9e6e` | `#0a7252` | `#0b5a42` | `#0a4a38` | `#042a20` |
| **Scarlet** | `#fef3f2` | `#fde7e6` | `#fbd1d0` | `#f7abaa` | `#f27a7b` | `#e84b51` | `#d93f4c` | `#b31d2e` | `#961b2c` | `#801b2c` | `#470a13` |
| **Purple** | `#fbf7fc` | `#f6eff8` | `#edddf1` | `#dfc2e5` | `#cc9ed4` | `#b377be` | `#9758a1` | `#7e4685` | `#6a3c6f` | `#58345b` | `#361939` |
| **Amber Gold** | `#fffaeb` | `#fdefc8` | `#fbde8c` | `#f9c74f` | `#f7b128` | `#f18f0f` | `#d56b0a` | `#b1490c` | `#903910` | `#762f11` | `#441604` |

**Brand Pink 650** `#e1146e` sits between 600 and 700. It exists for the **Action** token above and is not part of the regular 50–950 ramp.

**Shuttle Gray 150** `#dcdfe5` sits between 100 and 200. It exists for field borders and dividers in the PFA design system and is not part of the regular 50–950 ramp.

**Brand Pink 25** `#fbf9fa` sits above 50: the brand pink's hue at 20% saturation and 98% lightness, a near-white. It exists for the page background of website pages whose content sits on white cards (the shop's product page, the blog, the medicine pages, the grey sections of the home and landing pages) and is not part of the regular 50–950 ramp.

---

## 2. Logo

### Lockup Variants

| Variant | Description | When to Use | Min Height |
|---------|-------------|-------------|-----------|
| **Clean** | Heart symbol + "PillSorted" wordmark (no tagline) | Minimal contexts, small sizes | 36 px |
| **Wordmark** | Heart symbol + "PillSorted" + "PERSONAL PHARMACY" tagline | **PREFERRED** — default for most uses | 36 px |
| **Symbol** | Heart icon only | Favicons, app icons, very small spaces | 16 px |
| **Proportional** | Compact horizontal layout | Navigation bars, tight horizontal layouts | 20 px |
| **Byline** | "from" above the Wordmark lockup, in one solid Shuttle Gray 400 | The foot of AskPillSorted's launch and welcome screens: a quiet sign-off, not the brand's main logo, so the Wordmark inside it is smaller than its own minimum | 49.6 px (the Wordmark in it 28 px) |

### Colour Modes

| Mode | Lockups | Use On |
|------|---------|--------|
| **Default (Pink)** | All (Clean, Wordmark, Symbol, Proportional) | White, PS Accent/Background colours, PS Neutrals, clear uncluttered photographs |
| **Invert (White)** | All (Clean, Wordmark, Symbol, Proportional) | PS Primary or Secondary colours, clear uncluttered photographs |
| **Secondary (Shuttle Gray 600)** | Wordmark, Proportional only | White and White Smoke — document footers, subdued contexts |
| **Byline (Shuttle Gray 400)** | Byline only | Gradient Soft Pink — the foot of AskPillSorted's launch and welcome screens |

### Logo Assets

Logo exports are stored in the `assets/logos/` folder within this repository.

**Default (Pink):**
- `PS-Logo-Pink` — Full logo with tagline
- `PS-Logo-Wordmark-Pink` — Wordmark lockup
- `PS-Logo-Proportional-Pink` — Proportional lockup
- `PS-Logo-Symbol-Pink` — Symbol only

**Invert (White):**
- `PS-Logo-White` — Full logo with tagline
- `PS-Logo-Wordmark-White` — Wordmark lockup
- `PS-Logo-Proportional-White` — Proportional lockup
- `PS-Logo-Symbol-White` — Symbol only

**Byline:**
- `PS-Logo-Byline-Gray` — "from" above the Wordmark lockup, Shuttle Gray 400 (`#8895A8`), 133 × 49.6. One image: the "from" is outlined DM Sans Medium, never set as text, and the Wordmark is the brand file recoloured

**Animated:**
- `PS-Logo-Wordmark-White-Animated` — Wordmark lockup in Invert (White), animated (Lottie, dotLottie, MP4, WebM); see [Animated Logo](#animated-logo)

### Clear Space

Always maintain minimum clear space around the logo.

| Context | Exclusion Area |
|---------|---------------|
| **Print & Signage** | Full height of the PillSorted heart symbol on all sides |
| **Digital** | Half the height of the PillSorted heart symbol on all sides |

> These are *minimum* exclusion areas. More space is preferred where possible.

### Logo on Backgrounds

**Acceptable:**

| Background | Logo Colour | Notes |
|-----------|-------------|-------|
| White `#ffffff` | Pink | Default pairing |
| PS Accent or Background colors (e.g. Alice Blue `#f6f6ff`) | Pink | Any brand accent/background token |
| PS Neutrals (e.g. White Smoke `#f6f6f9`) | Pink | Also valid for Shuttle Gray 600 secondary logo |
| PS Primary or Secondary colors (e.g. Brand Pink `#eb1f79`) | White | Cover pages, hero sections |
| Clear, uncluttered photographs | Pink | Photo must not compete with logo |
| Clear, uncluttered photographs | White | Dark or high-contrast photography |

**Unacceptable:**

| Background | Why |
|-----------|-----|
| Any colour outside PS Primary or Secondary palette | White logo only on brand-approved backgrounds |
| Cluttered photographs | Logo gets lost in visual noise |

### Animated Logo

The Wordmark lockup in Invert (White), animated. Designed by Csaba Hodgyai (2023 brand video), rebuilt as vector Lottie for the Ask PillSorted app launch screen (Nov 2026).

**What happens:** a pen dot touches down on the lower left of the heart, stretches into a short dash, then the line runs out both ways and closes on the upper right of the right lobe. The symbol swells softly as the heart seals, the tick draws in one stroke, the symbol shrinks and slides into the lockup, the letters of "PillSorted" rise in from left to right, then "PERSONAL PHARMACY".

| Spec | Value |
|------|-------|
| Length | 3.6 s; the full lockup is in place at about 3.0 s |
| Frame rate | 60 fps |
| Canvas | 360 × 200 (vector, scales to any size); the lockup is centred |
| Playback | Once, then hold the last frame. Never loop it as decoration |
| Background | Brand Pink `#eb1f79`, or another PS Primary or Secondary colour (it is the white logo) |
| Tick | Grey `#C7D4E8` in the animation; the static white lockup's tick is white |
| Reduced motion | Show the last frame (the static lockup) without playing |

**Files** (`assets/logos/Animated/`):

| File | Use |
|------|-----|
| `PS-Logo-Wordmark-White-Animated.json` | Lottie. iOS (lottie-ios), Android (lottie-android), React Native (lottie-react-native), Flutter (lottie), web (lottie-web) |
| `PS-Logo-Wordmark-White-Animated.lottie` | dotLottie: the same animation zipped (10 KB), for players that read `.lottie` |
| `PS-Logo-Wordmark-White-Animated-on-Pink.mp4` | 1080 × 600 video on Brand Pink: presentations, social, email GIF source |
| `PS-Logo-Wordmark-White-Animated-Transparent.webm` | 1080 × 600 video with transparency: web pages and video editing over brand backgrounds |

The Lottie uses only shapes, strokes, trim paths, transforms and opacity (no text layers, effects or expressions), so it plays the same on every Lottie player. Each letter is the brand SVG's own vector shape.

**In an app:** the operating system's launch screen is static (iOS launch storyboard, Android splash screen), so show the static lockup on Brand Pink there and play the animation on the app's first screen.

**Source:** generated by `assets/logos/Animated/source/build_animated_logo.py` from `assets/logos/Wordmark/PS-Logo-Wordmark-White.svg` and the heart and tick strokes of the 2023 After Effects animation (`source/heart-and-tick-strokes-2023.json`). The script writes the JSON and the `.lottie`; `source/render_videos.mjs` then renders the MP4 and WebM from the JSON (steps at the top of that file). Change timing or easing in the script and re-run both; don't edit the JSON by hand.

---

## 3. Typography

**Typeface:** [DM Sans](https://fonts.google.com/specimen/DM+Sans) (Google Fonts — variable, optical size 9–40)
**Webfont:** `https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400;1,9..40,500;1,9..40,600&display=swap`
**Weights:** Regular (400), Medium (500), SemiBold (600)
**Desktop install:** [Download DM Sans from Google Fonts](https://fonts.google.com/specimen/DM+Sans) — install locally to view Word documents with correct formatting.
**Word fallback:** If DM Sans is not installed, use Calibri as the fallback font. Never fall back to Times New Roman or other serif typefaces.

### On screens and in documents

Every text style (its size, weight and line height, and which style a text takes) is in the type scale of the PFA design system. The web app, landing pages, emails and documents all use that one scale, so this document does not repeat it:

https://pillsorted.github.io/Prototypes/PFA-Design-System/#foundations-type

In a document, paragraphs of running text sit 14px apart.

The print styles below are the only type styles kept here. They are for printed pages and are never used on a screen.

### Body (Print)

| Style | Size | Weight | Line Height | Letter Spacing | Paragraph Spacing |
|-------|------|--------|-------------|----------------|-------------------|
| **Body 12 / SemiBold** | 12px | SemiBold (600) | 150% | 0% | 0px |
| **Body 10 / Regular** | 10px | Regular (400) | 150% | 0% | 10px |
| **Body 10 / SemiBold** | 10px | SemiBold (600) | 150% | 0% | 10px |

---

## 4. Document Formatting

These rules apply to all Claude-generated documents (audits, reports, briefs, analyses).

**Template:** [`assets/templates/brand-template.docx`](./assets/templates/brand-template.docx) — reference Word document exercising all styles below. Use as a visual reference or starting point for `python-docx` generation.

### Cover Page

Used for formal documents (audits, compliance reports, proposals).

| Element | Specification |
|---------|--------------|
| **Background** | White (`#ffffff`) |
| **Logo** | Pink Wordmark lockup, top-left, 28 px height |
| **Document title** | Text colour (`#162948`), 36 px SemiBold, 120% line-height, vertically centred left |
| **Subtitle** | Text Supporting (`#454e5f`), `body17-regular`, below title, 12 px gap |
| **Status badge** | `caption`, white text on Action (`#e1146e`) background, 8 px padding, 8 px border-radius |
| **Metadata** | Vertical stack below title block, 24 px gap between items. Labels: 10 px SemiBold, 0.6 px letter-spacing, Text Supporting (`#454e5f`). Values: 12 px Regular, Text colour (`#162948`). 4 px gap between label and value |

### Body Pages (Letterhead)

| Element | Specification |
|---------|--------------|
| **Header** | Pink Wordmark logo, left-aligned, 28 px height, 24 px bottom padding |
| **Content area** | 32 px below header. 56 px right padding |
| **Section gap** | 24 px between sections |
| **Section headings** | H4 style — Link (`#cc0a5a`), 18 px SemiBold, -0.25 px letter-spacing |
| **Sub-headings** | Body 12 (print) SemiBold, Text colour (`#162948`) |
| **Body text** | Body 10 (print) Regular, Text colour (`#162948`), 150% line-height, 10 px paragraph spacing |
| **Bullet lists** | Disc style, 15 px left margin, 10 px spacing between items (last item: 0), Body 10 (print) Regular, 150% line-height |
| **Footer** | Date in 9 px Regular, Text Supporting (`#454e5f`), 12 px line-height, 36 px bottom padding |

### Data Tables

| Element | Specification |
|---------|--------------|
| **Container** | White background, 1 px `#dcdfe5` border, 12 px border-radius, overflow hidden |
| **Header row** | White background |
| **Header text** | Body 10 (print) SemiBold, Text colour (`#162948`) |
| **Body text** | Body 10 (print) Regular, Text colour (`#162948`), 150% line-height |
| **Cell padding** | 10 px horizontal, 8 px vertical |
| **Cell borders** | 1 px solid Divider (`#dcdfe5`) on all sides |
| **Row striping** | Alternate rows: White (`#ffffff`) → White Smoke (`#f6f6f9`) |
| **Summary/total row** | White Smoke background, same text style as body rows |

### Callout Boxes

Use semantic colours for callout/alert boxes in documents:

| Type | Background | Border/Accent | Text Colour | When to Use |
|------|-----------|---------------|-------------|-------------|
| **Info** | `#dceffd` | `#419ef0` left border | `#162948` | Informational notes, tips |
| **Warning** | `#fdefc8` | `#f18f0f` left border | `#162948` | Caution notices |
| **Error/Critical** | `#fde7e6` | `#e84b51` left border | `#162948` | Critical warnings, compliance issues |
| **Success** | `#d3f8e4` | `#19b07b` left border | `#162948` | Confirmations, positive outcomes |
| **Brand highlight** | `#fef1f8` | `#eb1f79` left border | `#162948` | Key takeaways, executive summary |

### Company Details (for document headers/footers)

| Field | Value |
|-------|-------|
| **Company** | PillSorted Pharmacy |
| **Address** | Carthouse 3, Copley Hill Business Park Cambridge CB22 3GN |
| **Phone** | 03334 050380 |
| **Website** | www.pillsorted.com |
| **Email** | help@pillsorted.com |

---

## 5. CSS Reference

### Font Import

```css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:ital,opsz,wght@0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400;1,9..40,500;1,9..40,600&display=swap');
```

### Design Tokens

```css
:root {
  /* Primary */
  --primary-brand:       #eb1f79;
  --primary-action:      #e1146e;   /* fill behind white text under 24 px */
  --link:                #cc0a5a;   /* text links and text-only actions */

  /* Secondary */
  --secondary-purple-600: #9758a1;
  --secondary-purple-500: #b377be;

  /* Accent */
  --accent-brand-50:     #fef1f8;
  --accent-brand-100:    #fee5f3;
  --accent-purple-200:   #edddf1;

  /* Text */
  --text:                #162948;
  --text-supporting:     #454e5f;
  --text-placeholder:    #5c697f;
  --text-disabled:       #b2bac7;

  /* Neutrals */
  --neutrals-divider:    #dcdfe5;
  --neutrals-border:     #dcdfe5;
  --neutrals-white:      #ffffff;
  --neutrals-white-smoke: #f6f6f9;

  /* Backgrounds */
  --bg-white-smoke:      #f6f6f9;
  --bg-alice-blue:       #f6f6ff;
  --bg-gradient-soft-pink: linear-gradient(180deg, #fff0f2 0%, #fde8f9 100%);
  --gradient-pink-lilac: linear-gradient(196.71deg, #f58ab9 1.04%, #c7b8ea 94.39%);
  --bg-white:            #ffffff;

  /* Semantic — Primary Fills (icons and borders, not text) */
  --semantic-success:    #19b07b;
  --semantic-error:      #e84b51;
  --semantic-info:       #419ef0;
  --semantic-warning:    #f18f0f;

  /* Semantic — Secondary Fills (backgrounds) */
  --semantic-success-bg: #d3f8e4;
  --semantic-error-bg:   #fde7e6;
  --semantic-info-bg:    #dceffd;
  --semantic-warning-bg: #fdefc8;

  /* Semantic — Text */
  --semantic-success-text: #0a7252;
  --semantic-error-text:   #b31d2e;
  --semantic-info-text:    #162948;
  --semantic-warning-text: #b1490c;

  /* Typography */
  --font-family:         'DM Sans', sans-serif;
  --font-weight-regular:  400;
  --font-weight-medium:   500;
  --font-weight-semibold: 600;
}
```

### Typography Classes

```css
/* Headings and body text come from the PFA design system's type scale (see Typography). */

/* Body (Print) */
.body-12-semi        { font-family: var(--font-family); font-weight: 600; font-size: 12px; line-height: 1.5; }
.body-10             { font-family: var(--font-family); font-weight: 400; font-size: 10px; line-height: 1.5; }
.body-10-semi        { font-family: var(--font-family); font-weight: 600; font-size: 10px; line-height: 1.5; }

/* Paragraph spacing — apply to containers, not inline text */
.body-10 p + p       { margin-top: 10px; }   /* Body 10 (print) paragraph gap */
.body-10-semi p + p  { margin-top: 10px; }   /* Body 10 Semi (print) paragraph gap */

/* List spacing */
.body-10 li + li     { margin-top: 10px; }   /* Print list item gap */
.body-10 li          { margin-left: 15px; }  /* Print list indent */
```

---

## Source

- **Figma:** [PillSorted Brand Asset Library](https://www.figma.com/design/Z2nkh8e6JZWs7sRTxkZzQo/PillSorted-Brand-Asset-Library?node-id=0-1)
- **Jira:** [DES-651](https://pillsorted.atlassian.net/browse/DES-651)
- **Last updated:** 2026-10-09
