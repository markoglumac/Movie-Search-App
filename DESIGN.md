---
name: Movie Search
description: A quiet, dark interface where movie posters are the only bright thing in the room.
colors:
  marquee-gold: "#f2b84b"
  house-black: "#0b0b0c"
  aisle: "#141416"
  seat-row: "#1c1c1f"
  seat-row-hover: "#232327"
  screen-white: "#ededef"
  usher-grey: "#a1a1aa"
  exit-sign-grey: "#7f7f88"
  hairline: "rgba(255, 255, 255, 0.08)"
  hairline-strong: "rgba(255, 255, 255, 0.14)"
  error-coral: "#f87171"
typography:
  display:
    fontFamily: "Geist, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', sans-serif"
    fontSize: "clamp(32px, 5vw, 52px)"
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "40px"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.5
    fontFeature: "'ss01', 'cv11'"
  body-long:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1
  caption:
    fontFamily: "Geist, ui-sans-serif, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.4
    fontFeature: "'tnum'"
rounded:
  sm: "6px"
  md: "8px"
  lg: "12px"
  full: "999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"
  3xl: "64px"
  4xl: "96px"
components:
  button-primary:
    backgroundColor: "{colors.screen-white}"
    textColor: "{colors.house-black}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "0 16px"
    height: "40px"
  button-primary-hover:
    backgroundColor: "#ffffff"
  button-secondary:
    backgroundColor: "{colors.seat-row}"
    textColor: "{colors.screen-white}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "0 16px"
    height: "40px"
  button-secondary-hover:
    backgroundColor: "{colors.seat-row-hover}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.usher-grey}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "0 16px"
    height: "40px"
  button-ghost-hover:
    backgroundColor: "{colors.seat-row}"
    textColor: "{colors.screen-white}"
  input-search:
    backgroundColor: "{colors.aisle}"
    textColor: "{colors.screen-white}"
    typography: "{typography.body}"
    rounded: "{rounded.lg}"
    padding: "0 52px 0 46px"
    height: "52px"
  input-search-focus:
    backgroundColor: "{colors.seat-row}"
  nav-link:
    backgroundColor: "transparent"
    textColor: "{colors.usher-grey}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "0 12px"
    height: "36px"
  nav-link-active:
    backgroundColor: "{colors.seat-row}"
    textColor: "{colors.screen-white}"
  poster-card:
    backgroundColor: "{colors.aisle}"
    rounded: "{rounded.md}"
  icon-button-overlay:
    backgroundColor: "rgba(0, 0, 0, 0.55)"
    textColor: "#ffffff"
    rounded: "{rounded.full}"
    size: "36px"
  count-badge:
    backgroundColor: "{colors.seat-row-hover}"
    textColor: "{colors.screen-white}"
    rounded: "{rounded.full}"
    height: "20px"
    padding: "0 6px"
---

# Design System: Movie Search

## Overview

**Creative North Star: "The Dark Auditorium"**

The house lights are down. The room is near-black, neutral and quiet, and the only bright, saturated thing in view is the screen: the TMDB posters and backdrops. Everything the interface draws itself (surfaces, borders, text, controls) is a shade of grey, so whatever color the user sees comes from the films. The UI is the room, not the show.

The interface is refined and restrained. Corners are soft, surfaces are separated by small steps in tone and hairline borders rather than shadows, and state changes are quick and slight. Hierarchy comes from type weight and size in a single family (Geist), not from color or ornament. Copy is plain and functional, set in sentence case.

This system replaced a faux-editorial look (serif display type, uppercase monospace labels, film grain, numbered lists, themed puns) and explicitly rejects it. It also rejects streaming-service clones and glassmorphism or gradient styling.

**Key Characteristics:**
- Near-black neutral canvas; posters provide all the saturated color.
- One sans-serif family; hierarchy through weight, size and tight tracking on headings.
- Flat surfaces in tonal steps with hairline borders; one shadow, on the detail poster.
- Soft 6–12px corners; circular only for icon overlays and badges.
- A single warm accent, Marquee Gold, used only for ratings and saved states.
- Quick, small motion (120–200ms) that respects reduced-motion settings.

## Colors

A neutral greyscale with a faint cool cast and one warm accent held in reserve.

### Primary
- **Marquee Gold** (`marquee-gold`): the only chromatic UI color. Used for rating stars and the saved/bookmarked state (the filled bookmark on cards, the bookmark icon on an active Save button). Never used for text blocks, backgrounds, links or primary buttons.

### Neutral
- **House Black** (`house-black`): the page canvas, the sticky top bar (at 80% opacity) and dark text on light buttons.
- **Aisle** (`aisle`): the first surface step. Poster placeholders, the resting search field, skeleton base.
- **Seat Row** (`seat-row`): the second surface step. Secondary buttons, the active nav pill, focused search field, hovered ghost buttons.
- **Seat Row Hover** (`seat-row-hover`): the third step, for hover on secondary surfaces and the count badge.
- **Screen White** (`screen-white`): primary text and the primary button fill. Never pure white at rest; pure `#fff` appears only on primary-button hover.
- **Usher Grey** (`usher-grey`): secondary text, such as ledes, overview copy, inactive nav and ghost-button labels.
- **Exit Sign Grey** (`exit-sign-grey`): tertiary metadata only (years, counts, field labels, placeholders). It sits near the 4.5:1 floor on House Black, so never go any darker for text.
- **Hairline** (`hairline`) / **Hairline Strong** (`hairline-strong`): borders and dividers, as white at 8% and 14% opacity, so they read correctly on any surface step.

### Semantic
- **Error Coral** (`error-coral`): error states only, used as a 25% border and a 6% tinted fill behind plain text. The error text itself stays Screen White and Usher Grey.

### Named Rules
**The Screen Is the Only Light Rule.** All saturated color on a page comes from TMDB imagery. If a new element needs color to be understood, rethink its hierarchy before reaching for a new hue.

**The Gold Means Rated or Saved Rule.** Marquee Gold appears only on rating stars and saved states. Using it for anything else dilutes both meanings.

## Typography

**Display Font:** Geist (with ui-sans-serif, system-ui, -apple-system, Segoe UI fallback)
**Body Font:** Geist (same stack)

**Character:** a single neutral grotesk, technical without being cold. Headings are semibold with negative tracking for density; body text is regular weight at comfortable reading sizes. Stylistic sets `ss01` and `cv11` are enabled globally.

### Hierarchy
- **Display** (600, `clamp(32px, 5vw, 52px)`, 1.05, -0.035em): the movie title on the detail page. Uses `text-wrap: balance`.
- **Headline** (600, 40px, 1.1, -0.03em; 32px under 480px): page titles such as "Find a movie", "Favorites" and "Page not found".
- **Title** (600, 20px, -0.015em): section headings such as "Trending this week" and "Results". On the detail page, block headings ("Overview", "Details") step down to 14px/600.
- **Body** (400, 16px, 1.5): default text, ledes and the search input.
- **Body Long** (400, 17px, 1.65, max 68ch): the overview paragraph, in Usher Grey, with `text-wrap: pretty`.
- **Label** (500, 14px): buttons, nav links and card titles. Sentence case, no extra tracking.
- **Caption** (400, 13px, tabular figures): metadata such as years, ratings, counts and "Page 1 of 500".

### Named Rules
**The No Costume Type Rule.** No serif display faces, monospace labels, uppercase tracking or italics used for mood. One family, with hierarchy from weight and size.

**The Tabular Numbers Rule.** Any number that can change or sit in a column (ratings, years, page numbers, counts) uses tabular figures.

## Layout

The content container is 1280px max with 32px side padding (20px under 768px, 16px under 480px). Pages are one column, stacked vertically: a page intro (64px top padding, 40px on tablet), then a section heading row with a summary aligned right, then content.

The poster grid uses `repeat(auto-fill, minmax(176px, 1fr))` with 36px row and 20px column gaps. Under 768px the minimum drops to 140px (28/16 gaps), and under 480px it is a fixed 2 columns (24/12 gaps). Posters are always 2:3.

The detail page uses a two-column grid with a 280px poster column (220px at 1024px and below) and a 56px gap (40px at 1024px). It collapses to one column under 768px with a 180px poster. Info blocks are separated by 48px.

Spacing follows a 4px base. Common steps are 8, 12, 16, 20, 24, 28, 32, 40, 48, 56, 64 and 96 (footer top margin). Breakpoints are 480 / 768 / 1024px, written max-width first.

## Elevation & Depth

Flat by default. Depth comes from stepping up through House Black → Aisle → Seat Row → Seat Row Hover, plus inset hairline rings. The sticky top bar separates from content with an 80% House Black fill, a 12px backdrop blur and a bottom hairline, not a shadow.

### Shadow Vocabulary
- **Hero poster** (`box-shadow: 0 24px 48px -16px rgba(0, 0, 0, 0.7)`): only on the detail-page poster, where it sits over the backdrop image.
- **Focus halo** (`box-shadow: 0 0 0 4px rgba(255, 255, 255, 0.06)`): only on the focused search field.

### Named Rules
**The Flat by Default Rule.** Surfaces carry no shadow at rest. A new shadow needs a reason as strong as the detail poster's: an object sitting over imagery.

**The Inset Ring Rule.** Images and image placeholders get a 1px inset ring in Hairline, layered above the image, so dark posters keep their edge on the dark canvas.

## Shapes

The corners are soft and consistent. Small blocks (skeleton lines, the skip link) use 6px, buttons, nav pills and poster cards use 8px, and the search field, detail poster, error callouts and empty states use 12px. Fully round shapes are reserved for the icon button over posters, the favorites count badge and the empty-state icon disc. Borders are always 1px hairlines; the only dashed border is the empty Favorites state.

## Components

### Buttons
Refined and restrained. All share a 40px height, 8px radius, 14px/500 label, 8px icon gap and 120ms color transitions. Disabled buttons drop to 40% opacity.
- **Primary:** Screen White fill with House Black text, turning pure white on hover. Use one per view for the main action (Save to favorites, Browse movies, Go to Discover). It is 44px tall on the detail page.
- **Primary, active/saved:** switches to the Secondary style, with the bookmark icon in Marquee Gold and the label "Saved".
- **Secondary:** Seat Row fill with a Hairline border, moving to Seat Row Hover and Hairline Strong on hover. Used for Try again and Go back.
- **Ghost:** transparent with Usher Grey text, gaining a Seat Row fill and Screen White text on hover. Used for Back, pagination and Previous/Next.

### Inputs / Fields
- **Search field:** 52px tall, 12px radius, Aisle fill, Hairline Strong border, an 18px search icon inset 16px from the left in Exit Sign Grey.
- **Hover:** the border lightens to white at 22%.
- **Focus:** the border goes to white at 40%, the fill steps up to Seat Row, and a 4px Focus halo appears.
- **Affordances:** a 36px clear button appears once there is text. When empty, a small `/` key hint shows that the shortcut focuses the field; it is hidden on touch devices and while focused.

### Navigation
- **Top bar:** 60px tall and sticky, with the wordmark (a 15px/600 label plus an 18px two-bar frame glyph) on the left and nav links on the right.
- **Nav links:** 36px pills with a 14px/500 label in Usher Grey, Screen White on hover. The active route is Screen White on a Seat Row pill.
- **Count badge:** shown only when there are favorites. A 20px round badge in Seat Row Hover with 12px/600 tabular figures.

### Poster Card (signature component)
- **Structure:** a 2:3 poster frame (8px radius, Aisle placeholder, Inset Ring), then the title (Label, clamped to 2 lines), then a meta row (Caption: year, plus a gold star and rating).
- **Link:** the poster and text form one link. The save button is a sibling, never nested inside the link.
- **Hover:** the poster scales to 1.03 over 400ms with an `cubic-bezier(0.2, 0.8, 0.2, 1)` ease-out, and the save button fades in.
- **Save button:** a 36px round button over the poster's top-right corner, black at 55% with an 8px blur and a 16px bookmark icon. It is hidden at rest on hover-capable devices, always visible on touch and when saved. The saved icon is filled in Marquee Gold.
- **Missing poster:** a centered film icon in Exit Sign Grey on Aisle.

### Loading and Empty States
- **Skeletons** match the real layout (poster, title line, meta line) with a 1.4s linear shimmer from Aisle to Seat Row. The detail page uses a 1.6s opacity pulse.
- **Empty states** are centered: a 15–16px/500 title, a 14px Usher Grey explanation and at most one primary action.
- **Errors** appear in a 12px-radius callout with an Error Coral 25% border and 6% fill, a plain title, the reason, and Try again where retrying makes sense.

## Do's and Don'ts

### Do:
- **Do** let posters and backdrops carry the color. Keep every UI surface on the House Black → Seat Row Hover scale.
- **Do** keep Marquee Gold for rating stars and saved states only.
- **Do** use one Primary button per view, with Secondary or Ghost for everything else.
- **Do** use tabular figures for ratings, years, counts and page numbers.
- **Do** give every image a 1px Hairline inset ring and a 2:3 frame (posters) that reserves its space before load.
- **Do** keep transitions between 120 and 200ms on color, opacity and transform only, and honor `prefers-reduced-motion`.
- **Do** keep a visible 2px Screen White focus outline on every interactive element.
- **Do** write sentence-case, plain copy ("No favorites yet", "Couldn’t load movies").

### Don't:
- **Don't** bring back the faux-editorial look: no serif display type, uppercase monospace labels, letter-spaced kickers, film grain, "01/02" numbering, drop caps or themed puns like "Threading the projector…".
- **Don't** build a streaming-service clone: no signature brand red, autoplaying carousels or full-viewport hero banners.
- **Don't** recolor, resize above the app's wordmark, or otherwise alter the TMDB logo in the footer. It is a third-party brand mark (12px tall, 85% opacity at rest) and its built-in gradient is the one allowed exception to the next rule.
- **Don't** use glassmorphism or gradient styling: no frosted cards, neon gradients or glow effects. Backdrop blur is allowed only where it keeps controls readable over moving content or imagery (the sticky top bar, the save button over posters).
- **Don't** add shadows to cards, buttons or inputs at rest.
- **Don't** use text darker than Exit Sign Grey on House Black.
- **Don't** nest interactive elements (a button inside a clickable card).
- **Don't** use emoji or Unicode symbols (→ ✓ +) as icons. Use the inline stroke icon set (24px grid, 2px stroke, round caps).
