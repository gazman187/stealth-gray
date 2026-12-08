# Stealth Gray — design system

Direction: **premium and calm**. A near-monochrome graphite identity, so the
products carry the colour. Quiet surfaces, generous space, one typeface.

## Logo
- **Mark:** an isometric block broken into three facets (light, mid, dark gray)
  with a clean gap between them: literally "shades of gray", and the gap is the
  quiet, unseen part. No literal "stealth" imagery.
- **Lockup:** mark + "Stealth" in ink + "Gray" in mid-gray, DM Sans SemiBold,
  outlined (no font needed). Files in `brand/`:
  - `stealth-gray-logo.svg` (light backgrounds), `stealth-gray-logo-reversed.svg` (dark)
  - `stealth-gray-mark.svg`, `stealth-gray-app-icon.svg`, `favicon.svg`
- Clear space: half the mark's height on every side. Minimum
  width for the full lockup: 120px. Below that, use the mark alone.

## Colour
| Token | Value | Role |
|---|---|---|
| `--paper` | `#F4F4F1` | page background |
| `--surface` | `#FBFBF9` | raised panels |
| `--line` | `#DCDDD8` | borders, dividers |
| `--ink` | `#1B1D21` | headings, body, primary buttons |
| `--ink-2` | `#4A4F57` | secondary text |
| `--muted` | `#6B717A` | labels, captions (4.6:1 on paper) |
| `--graphite` | `#1B1D21` | dark bands, footer |
| `--on-graphite` | `#F2F2EF` / `#A9AFB8` | text on graphite |
| `--steel` | `#4A6A85` | focus rings, the only accent |
| facets | `#C3C7CD` / `#80868F` / `#2A2E34` | logo mark only (reversed: `#E4E6E9` / `#9AA1AB` / `#5A616B`) |

Product colours (Practice Test NI: navy `#072653`, blue `#2563B8`, gold `#F6B52E`,
teal `#087E86`, ivory `#FBF7EE`) appear only inside that product's showcase, never in Stealth Gray UI.

## Typography
**DM Sans** (variable, self-hosted in `fonts/`, SIL Open Font License). No
Google Fonts call, so no third-party requests or cookie banner needed for fonts.

| Style | Size / line height | Weight |
|---|---|---|
| Display | clamp(44px, 6.4vw, 80px) / 1.02 | 600, -0.035em |
| H2 | clamp(32px, 4vw, 48px) / 1.1 | 600, -0.025em |
| H3 | 22px / 1.3 | 600 |
| Lead | 20–22px / 1.55 | 400 |
| Body | 17px / 1.65 | 400 |
| Label | 13px / 1.4, uppercase, +0.14em | 500 |

## Spacing and shape
- 8px scale: 8, 16, 24, 32, 48, 64, 96, 128. Sections 112px apart (72px mobile).
- Content width 1160px; text measure 60–68ch.
- Radius: 10px (buttons, inputs), 20px (panels), 28px (product showcase).
- One shadow, for product imagery only: `0 24px 60px rgba(27,29,33,.12)`.

## Components
- **Primary button:** ink fill, paper text; hover lifts 1px; focus 3px steel ring.
- **Secondary button:** 1px ink-20% border, ink text; hover surface fill.
- **Links:** ink, underlined with 1px offset line; hover steel.
- **Numbered rows** instead of identical feature cards.

## Imagery
Real product screenshots and the product's own artwork only. Line icons at 1.75px
stroke where needed. No stock photos, no gradients on text, no emoji.
