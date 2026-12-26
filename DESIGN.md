---
name: Royal Valley Luxury Restrooms
description: A boutique hotel, quietly presented; bottle green with a striped hero, warm linen, real photographs.
colors:
  lobby: "#13322b"
  lobby-deep: "#0b221d"
  lobby-2: "#1b4037"
  linen: "#ebe6dc"
  ink: "#16261f"
  ink-dim: "#4a564f"
  text: "#ece7dd"
  text-dim: "#b7c4b9"
  brass: "#b9925a"
  brass-hi: "#e0c591"
  oxblood: "#7a2e2e"
  rule: "rgba(185,146,90,.38)"
  line: "rgba(236,231,221,.14)"
typography:
  display:
    fontFamily: "Gilda Display, Didot, serif"
    fontSize: "clamp(2.5rem, 4.6vw, 4.1rem)"
    fontWeight: 400
    lineHeight: 1.06
    letterSpacing: "-0.005em"
  headline:
    fontFamily: "Gilda Display, Didot, serif"
    fontSize: "clamp(2rem, 3.8vw, 3rem)"
    fontWeight: 400
    lineHeight: 1.12
    letterSpacing: "-0.005em"
  title:
    fontFamily: "Gilda Display, Didot, serif"
    fontSize: "1.3rem"
    fontWeight: 400
    lineHeight: 1.3
  body:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 500
    lineHeight: 1.3
  button:
    fontFamily: "Hanken Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 600
    lineHeight: 1
rounded:
  button: "4px"
  photo: "6px"
  card: "6px"
  pill: "999px"
spacing:
  gutter: "clamp(16px, 4vw, 56px)"
  section: "clamp(72px, 9vw, 128px)"
  column-gap: "clamp(36px, 6vw, 88px)"
  list-row: "16px"
  control-gap: "12px"
components:
  button-brass:
    backgroundColor: "{colors.brass}"
    textColor: "{colors.lobby-deep}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    padding: "0.85em 1.5em"
    height: "48px"
  button-brass-hover:
    backgroundColor: "{colors.brass-hi}"
    textColor: "{colors.lobby-deep}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.text}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    padding: "0.85em 1.5em"
    height: "48px"
  button-ink:
    backgroundColor: "{colors.lobby}"
    textColor: "{colors.text}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    padding: "0.85em 1.5em"
    height: "48px"
  button-ink-hover:
    backgroundColor: "{colors.lobby-2}"
    textColor: "{colors.text}"
  linen-card:
    backgroundColor: "{colors.linen}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "clamp(24px, 4vw, 48px)"
  field-input:
    backgroundColor: "rgba(255,255,255,.55)"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    padding: "12px"
---

# Design System: Royal Valley Luxury Restrooms

## Overview

**Creative North Star: "The Quiet Hotel"**

The page behaves like a good hotel: calm, plain-spoken, nothing in the way. Bottle green, a slender serif, real photographs, and generous space carry the luxury. In December 2026 the owner asked for a less cluttered page, so the earlier props (door hanger, station doors, tilted cards, fact chips) were removed. Do not bring them back. The key-tag nav and the hero stripe stay: the owner asked for both.

**Key Characteristics:**
- The hero is a green lobby wall with a faint vertical stripe and a soft brass glow (`.lobby-wall`), at the owner's request. Every other section is flat: two greens, plus linen for About.
- The booking card is the only card.
- The primary action is brass on green and lobby green on linen.
- Copy speaks as "we", to a host about their guests.
- Each fact is stated in one place, plus the FAQ where a question needs it.

## Colors

- **Hotel Brass** (`brass`): primary button fill, crest, link underlines. **Polished Brass** (`brass-hi`): hover states, FAQ plus signs, focus ring.
- **Linen** (`linen`): the About ground (`.light`) and the booking card, always flat.
- **Oxblood** (`oxblood`): required asterisks, field errors, input caret. Never decoration.
- **Lobby Green** (`lobby`) and **Night Lobby** (`lobby-deep`): the green section grounds. **Lobby Shade** (`lobby-2`): ink-button hover.
- **Text / Text Dim** on green; **Ink / Ink Dim** on linen.
- **Line** (`line`): neutral hairline between list rows. **Rule** (`rule`): brass hairline on ghost and Menu buttons.

## Typography

Gilda Display (Didot, serif) speaks; Hanken Grotesk does everything functional. Both are self-hosted.

- **Display:** hero headline only, one color.
- **Headline:** section h2s, balanced wrap.
- **Title:** list items, values, FAQ questions. Never bold.
- **Body:** capped at 62ch; hero text at 44ch.
- **Label and button:** sentence case, no tracking. The only tracked capitals are "Luxury Restrooms" in the logo lockup.
- Phone numbers use `lining-nums tabular-nums`.

## Layout

One column `min(1240px, 100%)` with a fluid gutter. Sections use `section` padding and an even two-column split with `column-gap`. The gallery is one row of three photos at equal height (4:3, 3:4, 3:4). Order: hero, amenities, venue needs, gallery, about, FAQ, booking.

The nav collapses to a Menu button at 960px; splits stack at 860px. At 760px the gallery becomes one wide photo over two. Form fields go to one column at 520px.

## Elevation & Depth

Flat. No shadows; the only rotation is the nav tag hover; depth comes from the changes of ground.

## Shapes

Buttons 4px, photos and the booking card 6px. The Menu button is a pill; nav tags have one pill end.

## Components

### Buttons
Min-height 48px (42px in the header). On green: brass for Reserve, ghost for Call. On linen: ink for Reserve and Send, ink ghost for Call. Focus rings on linen grounds are lobby green. Pressing sinks 1px. Focus is a 2px polished-brass outline at 3px offset.

### Lists
Gilda title over a dim sentence, separated by `line` hairlines. No icons.

### Inputs / Fields
Translucent white on linen with a 1.5px bottom rule; solid white and a green rule on focus. Errors use an oxblood rule, a `#fbeeee` wash and a message below.

### Navigation
Four key tags and one brass button. Each tag has a pill end (`20px 6px 6px 20px`), a 14% brass wash, a hole ringed in 1.5px brass and a short brass tether; hover deepens the wash to 26% and tilts the tag -3deg. Sentence case. In the drawer the tags stack at 48px high. The small-screen drawer adds Reserve and Call buttons, and closes on link tap, Escape or an outside tap.

### FAQ
`details` rows, all closed by default, with a brass plus that turns 45deg when open. Answers mirror the FAQPage JSON-LD; change both together.

## Do's and Don'ts

### Do:
- **Do** remove something before adding something.
- **Do** let photographs stand alone, without overlays or captions.
- **Do** use `cubic-bezier(.16,1,.3,1)` and honour `prefers-reduced-motion`.

### Don't:
- **Don't** add a second card surface, icon rows, badges or chips.
- **Don't** add textures outside the hero, further tilts, shadows or decorative crests.
- **Don't** repeat a fact another section already states.
- **Don't** use oxblood for emphasis.
