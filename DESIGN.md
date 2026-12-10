---
name: Octavian Vacarciuc, CV
description: A Senior Backend Engineer's CV set as a station departure board; split-flap at night, printed timetable poster by day.
colors:
  board-black: "#0b0b0b"
  housing-black: "#121212"
  flap-module: "#262626"
  flap-module-top: "#2e2e2e"
  flap-seam: "#000000"
  signal-amber: "#f2c230"
  board-white: "#f2f1ec"
  board-text: "#d8d6cf"
  board-dim: "#9a978d"
  board-rule: "#2b2b2b"
  board-rule-strong: "#3a3a3a"
  poster-yellow: "#f6cf2c"
  poster-ink: "#111111"
  poster-text: "#1c1a12"
  poster-dim: "#4b410c"
  poster-rule: "#b8971a"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(40px, 6.2vw, 88px)"
    fontWeight: 700
    lineHeight: 0.92
    letterSpacing: "0.01em"
  headline:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(32px, 4vw, 52px)"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.01em"
  title:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(28px, 2.6vw, 36px)"
    fontWeight: 700
    lineHeight: 1
  flap:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(17px, 1.9vw, 27px)"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.02em"
    fontFeature: "tnum"
  lede:
    fontFamily: "Barlow, system-ui, Segoe UI, sans-serif"
    fontSize: "clamp(19px, 1.7vw, 22px)"
    fontWeight: 400
    lineHeight: 1.55
  body:
    fontFamily: "Barlow, system-ui, Segoe UI, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
    fontFeature: "tnum"
  line:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "15px"
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: "0.05em"
  label:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.12em"
  control:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "17px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  flap: "0.07em"
spacing:
  gutter: "clamp(16px, 4vw, 56px)"
  container-max: "1320px"
  section: "clamp(64px, 8vw, 104px)"
  board-pad: "clamp(18px, 2.4vw, 32px)"
  row: "12px"
  notice: "32px"
  cell: "28px"
components:
  button-primary:
    backgroundColor: "{colors.signal-amber}"
    textColor: "{colors.board-black}"
    typography: "{typography.control}"
    rounded: "{rounded.none}"
    padding: "14px 18px"
  button-primary-hover:
    backgroundColor: "{colors.board-white}"
    textColor: "{colors.board-black}"
  button-board:
    backgroundColor: "transparent"
    textColor: "{colors.board-white}"
    typography: "{typography.control}"
    rounded: "{rounded.none}"
    padding: "14px 18px"
  button-board-hover:
    textColor: "{colors.signal-amber}"
  flap-module:
    backgroundColor: "{colors.flap-module}"
    textColor: "{colors.signal-amber}"
    typography: "{typography.flap}"
    rounded: "{rounded.flap}"
    width: "0.66em"
    height: "1.36em"
  flap-module-live:
    backgroundColor: "{colors.signal-amber}"
    textColor: "{colors.board-black}"
    rounded: "{rounded.flap}"
  board-tab:
    backgroundColor: "transparent"
    textColor: "{colors.board-dim}"
    typography: "{typography.control}"
    rounded: "{rounded.none}"
    padding: "9px 12px"
  board-tab-hover:
    backgroundColor: "{colors.housing-black}"
    textColor: "{colors.board-white}"
  board-tab-active:
    textColor: "{colors.signal-amber}"
---

# Design System: Octavian Vacarciuc, CV

## Overview

**Creative North Star: "The Departure Board"**

The CV is read the way a traveller reads a station board: in seconds, row by row, with the live departure lit. At night (the default, dark theme) it is a split-flap board: a black housing, near-black flap modules cut by a hairline seam, amber characters set one per tile, white board headings. By day (light theme) the same information is the station's printed timetable poster: signal-yellow paper, black ink, a heavy black frame and ruled rows, no flaps. Both themes are one world, two materials; the structure, type and order never change between them.

Density is a board's density: tight rows, fixed columns, uppercase condensed data, generous section breaks between the board and the departure notices below it. Everything is flat and square. Depth exists in exactly one place, the flap module, where the upper half of a tile and its seam imply the mechanism. Motion exists in exactly one form: stepped flips. On load the board scrambles and settles once, top row first; reduced motion and the light poster show the settled board.

The world refuses the developer-portfolio template: no hero section with a portrait, no facts card, no chip grid of technologies. Skills are a ruled two-column table ("lines served"), not tags.

**Key Characteristics:**
- Split-flap character modules for board data only: times, destinations, statuses.
- One inverted amber row (the live departure); all other rows amber-on-black.
- Barlow Condensed uppercase for everything the board would print; Barlow for sentences.
- Tabular numerals on the whole page.
- Zero radius, zero shadows, 1px rules; the light poster swaps to a 3px ink frame.
- Stepped flap motion only; state changes are short colour transitions.

## Colors

A near-monochrome housing with one signal colour; in daylight the signal colour becomes the paper and black becomes the signal.

### Primary
- **Signal Amber** (`signal-amber`): the board's only colour. Flap characters, the live clock, notice dates, the "Stack" label, skill-row headings, list bars, the primary button, the focus ring, text selection and the 6px top rule of the closing "last call" block. In light theme this role is taken by Poster Ink.

### Neutral (dark: split-flap board)
- **Board Black** (`board-black`): the page and the ink printed on lit amber tiles and the primary button.
- **Housing Black** (`housing-black`): the board's housing panel and tab hover fill; one step lifted from the page.
- **Flap Module** (`flap-module`) and **Flap Module Top** (`flap-module-top`): the lower and upper halves of every character tile; the top half is a shade lighter.
- **Flap Seam** (`flap-seam`): the 1px split drawn across the middle of each tile, under the character.
- **Board White** (`board-white`): headings, the "via" role line, emphasised running text, secondary button labels.
- **Board Text** (`board-text`): body copy.
- **Board Dim** (`board-dim`): column heads, line descriptions, metadata, inactive tabs, footer.
- **Board Rule** (`board-rule`) and **Board Rule Strong** (`board-rule-strong`): 1px row dividers and the structural rules that close a block (board head, notices, info grid, outline buttons).

### Neutral (light: printed timetable poster)
- **Poster Yellow** (`poster-yellow`): paper for page and housing alike; also the ink on inverted elements.
- **Poster Ink** (`poster-ink`): headings, signal role (replaces amber), the 3px board frame, strong rules, the primary button fill.
- **Poster Text** (`poster-text`): body copy.
- **Poster Dim** (`poster-dim`): metadata and inactive tabs; a dark olive that stays legible on yellow.
- **Poster Rule** (`poster-rule`): hairline row dividers, a darker printed yellow.

### Named Rules
**The One Signal Rule.** Each theme has one signal colour (amber at night, ink by day) and it marks data, state and the primary action only. Never introduce a second accent hue.

**The One Lit Row Rule.** Only the live row (NOW / YOUR TEAM / BOARDING) is inverted: amber tiles with ink characters, a darker amber seam. Every other row stays amber on black. One lit row per board.

**The Same Board Rule.** Themes swap materials through the same custom-property names; no component may branch its layout or content by theme. Print uses the same mechanism (white paper, black ink, no bar or actions).

## Typography

**Display Font:** Barlow Condensed 500/600/700 (with Arial Narrow, sans-serif), self-hosted, latin and latin-ext subsets.
**Body Font:** Barlow 400/500/600 (with system-ui, -apple-system, Segoe UI, sans-serif), self-hosted.

**Character:** A condensed transport grotesk that reads as signage and board lettering, paired with its own regular-width family for sentences, so the page sounds like one voice switching between the board and the printed notice.

### Hierarchy
- **Display** (700, clamp(40px, 6.2vw, 88px), 0.92, uppercase): the name in the board head only.
- **Headline** (700, clamp(32px, 4vw, 52px), 1, uppercase): section titles. The closing call scales up to clamp(40px, 6vw, 84px) with a 14ch measure.
- **Title** (700, clamp(28px, 2.6vw, 36px), 1, uppercase): employer names on departure notices.
- **Flap** (600, clamp(17px, 1.9vw, 27px); 15.5px under 420px): characters in flap modules.
- **Role** (Barlow Condensed 500, clamp(19px, 2vw, 25px), 1.25, 0.03em): the role line under the name.
- **Lede** (Barlow 400, clamp(19px, 1.7vw, 22px), 1.55, max 62ch): the summary paragraph; key figures in 600 signal colour.
- **Body** (Barlow 400, 17px / 16px under 760px, 1.6): notice bullets and running text, max 75ch. Job title on a notice is Barlow 600 21px; the via line on the board is Barlow 500 17px.
- **Line** (Barlow Condensed 500, 15px, 0.05em): the "PHP · Laravel · ..." line under a via, and stack lists at 16px.
- **Label** (Barlow Condensed 600, 14-15px, 0.12em, uppercase): column heads, info-cell headings, the clock caption.
- **Control** (Barlow Condensed 600, 15-17px, 0.08em, uppercase): buttons (17px), tabs and the theme switch (15px).

### Named Rules
**The Board Prints Condensed Rule.** Anything the board itself would display (names, headings, column heads, data, dates, buttons, tabs) is Barlow Condensed, mostly uppercase. Anything a person would read as a sentence is Barlow, sentence case.

**The Tabular Everywhere Rule.** `font-variant-numeric: tabular-nums` is set on the body; years, times and dates must align column to column.

## Layout

One centred column, max 1320px, side gutter clamp(16px, 4vw, 56px). The first viewport is the board: a full-width housing panel (padding clamp(18px, 2.4vw, 32px)) under a 56px sticky top bar. Inside, a head row (name and role left, live Chisinau clock right, closed by a strong rule), then the departures table.

The departures table is fixed-layout with four columns sized in flap units so columns hold whole tiles: Time (6.2 x flap size), Destination (14.8 x), Via (remainder), Status (6.3 x, right-aligned). Rows are 12px top and bottom, divided by 1px rules. The live row sits alone in its own table, followed by the remark and the boarding actions, then the past departures in a second table sharing the same column grid.

Below the board, sections open with clamp(64px, 8vw, 104px) of space. Departure notices are a two-column grid (minmax(220px, 300px) meta column, fluid content) with a 48px gap and 32px vertical padding (22px for short notices), ruled top and bottom. Skills are a ruled table with a 260px heading column. Information is a three-cell grid divided by vertical rules.

Responsive:
- **900px:** nav collapses to the Contact tab plus the theme switch; notices and the info grid stack to one column; skill headings narrow to 190px.
- **760px:** the departures table becomes a grid per row (time left, status right on line one; destination and via full-width below); column heads hide visually; the clock drops beside its caption; the skills table stacks heading over content; body drops to 16px.
- **420px:** flap size fixes at 15.5px; buttons stretch to share the row.

## Elevation & Depth

Flat. There are no shadows anywhere. Depth is tonal and mechanical: the housing sits one step above the page, and each flap tile carries a lighter upper half, a 1px black seam and a darker lower half. During a flip, the upper half falls over the seam with a 3D rotateX on a pseudo-element; that is the only perspective on the page. The light poster has no depth at all: modules go transparent and the board gains a 3px ink frame instead.

### Named Rules
**The Flat Housing Rule.** No box-shadow, no blur, no glass. If something needs to separate, it gets a rule or a housing tone, never a shadow.

## Shapes

Square. Every panel, button, tab, table and rule is 0 radius. The one exception is the flap tile, rounded 0.07em so a run of tiles reads as physical modules rather than a striped bar. Lines are 1px, with three heavier marks: the 3px ink board frame in light theme, the 10x4px signal bar that bullets notice lists, and the 6px signal rule that opens the closing call.

## Components

### Flap Module (signature)
Every character of board data sits in its own fixed tile.
- **Size:** 0.66em wide, 1.36em tall, 0.09em gap; a space is a 0.4em transparent gap.
- **Fill:** linear gradient of Flap Module Top above the midline, a 1px Flap Seam, Flap Module below; character in Signal Amber.
- **Live variant:** top half amber lightened 10% with white, bottom amber, seam amber darkened 30% with black; character in Board Black.
- **Behaviour:** markup holds plain text in a `.flap` span; script splits it into aria-hidden tiles and keeps the real text in a screen-reader-only twin. Without script, the text sets as plain condensed amber caps (the live row gets a solid amber band).
- **Motion:** on load each tile shows a scrambled character from A-Z0-9 and flips 4-9 times at 55ms intervals before landing; start delay 140ms + 110ms per row + 14ms per tile. Each flip is a 70ms stepped colour tick plus a 70ms fall of the upper half (cubic-bezier(.5, 0, 1, 1)). Runs once; skipped under reduced motion and in light theme.
- **Light theme:** tiles become transparent; the characters stay fixed-width, so data reads as widely tracked printed caps. The live row is a solid ink band with yellow characters.

### Departure Board Table
- Column heads in Label style, Board Dim.
- Each past row is fully clickable to its notice (the destination stays the real link); hover lifts the row 4% toward Board White and underlines the via.
- Via cell: role in Barlow 500 Board White, line below in Line style Board Dim.

### Buttons
Drawn as board controls.
- **Shape:** square (0), 1px border.
- **Primary:** Signal Amber fill and border, Board Black text, 14px 18px padding, Control type, optional 18px stroke SVG icon at 10px gap.
- **Hover:** primary inverts to Board White fill with Board Black text; secondary keeps its transparent fill and turns border and label Signal Amber. Transitions 150ms on colour only.
- **Secondary:** transparent, Board Rule Strong border, Board White label.
- **Focus:** 2px Signal Amber outline, 3px offset (global).

### Navigation
A thin row of board tabs in the sticky top bar: Control type 15px, Board Dim, 9px 12px padding, no border. Hover fills Housing Black and turns Board White; the current section turns Signal Amber. The monogram is two 22x28px flap tiles (O, V). The theme switch is a tab with a 1px Board Rule Strong border reading "Light" or "Dark".

### Departure Notice
The detail card for one departure, drawn as a ruled notice rather than a card: no fill, no radius, rules above and below. Left column: employer in Title type, dates in Barlow Condensed 600 18px Signal Amber, location in Board Dim 15px. Right column: job title, a dim one-line description, bullets marked by a 10x4px signal bar with key phrases in Board White 600, then a Stack line with a Signal Amber uppercase "Stack" lead-in.

### Lines Served (skills table)
A ruled two-column table: category heading in Barlow Condensed 600 18px uppercase Signal Amber, values as plain comma-separated body text. Never chips.

### Information Grid
Three ruled cells (work authorization, education, languages). Cell headings in Label style Board Dim; facts in Board White 600 with a dim 15px detail line. Language levels are right-aligned Barlow Condensed in Signal Amber.

## Do's and Don'ts

### Do:
- **Do** set times, destinations and statuses as flap modules, and only those; headings and sentences stay as type.
- **Do** keep exactly one lit (inverted) row on any board.
- **Do** route every themed colour through the shared custom properties so dark, light and print stay one board.
- **Do** use Signal Amber (Poster Ink by day) for data, state and the primary action only.
- **Do** size board columns in multiples of the flap size so tiles never clip.
- **Do** keep authored motion stepped (flap ticks) and let reduced motion show the settled board.
- **Do** separate with 1px rules and housing tone.

### Don't:
- **Don't** add box-shadows, blurs, gradients beyond the flap tile, or rounded corners outside the flap tile.
- **Don't** introduce a second accent hue or tint rows with colour other than the lit row.
- **Don't** render skills or stack as chips or tag pills; they are ruled lines of text.
- **Don't** build a hero-plus-facts-card portfolio layout; the board is the first viewport.
- **Don't** use smooth eased fades or slides as authored motion; UI state changes are 150ms colour transitions only.
- **Don't** put small uppercase labels above headings; column heads and cell headings label data, not titles.
- **Don't** show flap tiles in the light poster; the poster is printed, not mechanical.
