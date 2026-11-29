# Dynamic Island — Design Rules

The rules behind [index.html](index.html). The same rules live in a comment block at the top of the page's `<style>`, and every value below exists there as a CSS token. If the two disagree, the tokens in the code win.

> **Units.** Every size in the code is in `rem`, so the whole design scales with the reader's text size (rule 18). The numbers below are in **px at the default 16px root**, which is how the rules are reasoned about. Strokes are the only values kept in screen px (rule 15).

**Contents:**
[1 Grid](#1-grid) · [2 Shape](#2-shape) · [3 Concentric radii](#3-concentric-radii) · [4 Sensor zone](#4-sensor-zone) · [5 Boxes](#5-boxes) · [6 Expanded S](#6-expanded-s-84px) · [7 Expanded L](#7-expanded-l-184px) · [8 Type](#8-type) · [9 Colour](#9-colour) · [10 Icons](#10-icons) · [11 Alignment](#11-alignment) · [12 Continuity](#12-continuity) · [13 Motion](#13-motion) · [14 Controls](#14-controls) · [15 Strokes](#15-strokes) · [16 Curve clearance](#16-curve-clearance) · [17 Edge cases](#17-edge-cases) · [18 Magnification](#18-magnification) · [19 Word limits](#19-word-limits) · [20 Notch](#20-notch) · [21 What counts as media](#21-what-counts-as-media) · [22 Smart selection](#22-smart-selection) · [23 Moments](#23-moments-and-reminders) · [Tokens](#token-reference)

---

## 1. Grid

- The base unit is **4px**. Base tokens are multiples of 4.
- Any value off the grid (18, 6, 35…) is **derived** with `calc()` from base tokens. It is never typed by hand.

## 2. Shape

- Island radius = `min(height / 2, --r-max)`.
- That makes a short island a pill and a tall one a rounded rectangle.

| State | Size | Radius |
|---|---|---|
| Idle | 128 × 36 | 18 |
| Compact | 232 × 36 (grows to fit, rule 17) | 18 |
| Expanded S (call, timer) | 372 × 84 | 42 |
| Expanded L (music) | 372 × 184 | 44 |

## 3. Concentric radii

> **Inner R = Outer R − Padding.** Never Inner R = Outer R.

- Anything in a corner takes the container radius minus its inset.
- The inset is equal on x and y, so the two curves stay parallel.

| Surface | Outer R | Inset | Inner R | Item |
|---|---|---|---|---|
| Compact | 18 | 6 | 12 | 24 artwork → circle |
| Expanded S | 42 | 18 | 24 | 48 control → circle |
| Expanded L | 44 | 24 | 20 | 56 artwork |
| Card | 34 | 16 | 18 | 36 field / 48 tile |
| Segmented | 18 | 4 | 14 | thumb |
| Switch | 14 | 2 (+2 stroke) | 10 | thumb |
| Dropdown list | 22 | 4 | 18 | option |

Pills inside a surface, such as the progress track, use `height / 2`.

## 4. Sensor zone

- The centre `--w-idle` (128px) of the compact island is never covered.
- `--w-compact = --w-idle + 2 × --slot`. Content lives only in the leading and trailing slots.

## 5. Boxes

Every compact item sits in a **24×24 box** at the same inset on both sides, so the lead and trail mirror each other exactly.

| Content | How it uses the box |
|---|---|
| Artwork | Fills the box |
| Glyph | Drawn at 16 (4px optical padding) |
| Label | 4px padding on x (same optical edge as glyphs) |
| Live bars | 16 tall, centred |

## 6. Expanded S (84px)

**Layout:** `[lead 48] [meta] [actions 48 × n]`

- **Padding** is derived: (84 − 48) / 2 = **18**. Every 48 item is then vertically centred *and* concentric.
- **Gap:** `--gap` (12) between all items.
- **Timer** (also Pomodoro, stopwatch, Focus): `[action 48] [sub / hero / title] [action 48]`.
  - The middle is a centred stack: the sub (a bell + the time it rings, or Paused / Done) above the hero digits, the title ("Timer") below. Centred between two circles, it never meets a curve (rule 16), so stacking is fine here.
  - The hero is white digits, trimmed to cap height. The colour is the progress: what is left of a countdown is traced in the accent along the island's own outline (from the top centre, clockwise, over a `--c-track` track), and in the compact ring.
  - Pause is `muted`; Cancel / End is a danger tint (danger at 25%, danger glyph). Skip and Lap stay `muted`.
  - Compact: the progress ring leads, the time trails in the accent.
- **End insets:**
  - Circles at a pill end use `--pad-s` (concentric).
  - Square-shouldered text at a pill end uses `--pad-l` (24), because its corners would otherwise poke into the curve.
  - Round digits are placed by measurement (rule 16).

## 7. Expanded L (184px)

The height is **derived from its rows**, not chosen:

```
pad 24 + header 56 + gap 16 + progress 16 + gap 16 + transport 32 + pad 24 = 184
```

- The header aligns to the left padding line.
- The progress bar spans the full width between the padding lines.
- The transport controls centre on the panel axis.

## 8. Type

**Font:** Google Sans, weights 400–700. Cap height = 0.7em (`--cap`).

### Scale

- Sizes come from one base (**13px**) and one ratio (**1.15**). Each size is a step of that ratio, rounded to a whole px.
- Line-height = 1.2 × size, rounded **up** to the 4px grid.

| Step | Role | Size / line-height |
|---|---|---|
| −1 | micro | 11 / 16 |
| 0 | body | 13 / 16 |
| +1 | title | 15 / 20 |
| +3 | display | 20 / 24 |
| derived | hero | 36 (smaller than one control, so the clock does not overpower the title) |

### Roles

| Role | Size | Weight | Colour | Used for |
|---|---|---|---|---|
| micro | 11 | 400 | grey, tabular | progress times |
| body | 13 | 400 | white or grey | field labels, subtitles, hints |
| label | 13 | 600 | white / accent | buttons, segments, compact label, section headers (grey) |
| title | 15 | 600 | white | first line of a meta |
| display | 20 | 600 | white | avatar initial |
| hero | 36 | 400 | accent, tabular | one per surface |

### Rules

- Nothing is smaller than **11px**.
- Nothing is off the scale, except derived sizes. A derived size must sit at least 2 steps above the largest scale step (48 ≫ 20).
- At most **3 sizes** on one surface (an island panel or a card).
- Hierarchy = one step of size **or** 600 weight, plus colour (white → grey). Never colour alone.
- **2 weights only:** 400 for body, numbers and hero; 600 for titles, labels and buttons.
- Numbers that change use `tabular-nums`, so they don't jitter.
- Tracking: −0.02em at 28px and up, 0 below.
- Text inside a control 36px tall or less is body or label (13px).
- Single lines inside the island truncate with an ellipsis and never wrap.

## 9. Colour

- **Surface:** pure black.
- **Accent:** one per state. The page's controls follow the island's current accent.

| State | Accent |
|---|---|
| Idle | white |
| Music | artwork tint `#fda085` |
| Call | green `#30d158` |
| Timer | orange `#ff9f0a` |

- **Destructive:** red `#ff453a`.
- **Secondary fill:** white at 12%.
- **Text on accent:** `--on-accent` (black).

## 10. Icons

- **Grid:** one drawn set on a 24 grid, with ink kept inside the 2–22 live area.
- **Stroke:** 2px, round caps and joins.
- **Solid glyphs** (media, phone, heart) = fill **plus** the same stroke, so every corner gets the same rounding.
- **Line glyphs** = stroke only.
- **Optical centring:** asymmetric glyphs, like play, are centred by mass, not by bounding box.

| Context | Size |
|---|---|
| Compact | 16 |
| Inside a 48 control | 20 |
| Transport | 24 |
| Primary transport (play / pause) | 28 |
| Showcase tile | 48 tile, r = 34 − 16 = 18 |

**Set:** play, pause, next, prev, phone, heart, x, check, chevron, timer, mic, volume.

## 11. Alignment

- All items on one row centre on the row's axis.
- Left content aligns to the left padding line, and right content to the right one.
- Nothing floats between the lines.

## 12. Continuity

An element that appears in both the compact and expanded views (artwork, live bars, accent) keeps its colour **and** its side.

## 13. Motion

- **Only the island shape morphs.** Content never reflows: it is laid out at its final size and cross-fades with blur.
- Every transition goes through one timeline, and interrupting it continues from the current shape.

| Step | Start | Duration | Ease |
|---|---|---|---|
| Old content out (blur 8, scale .94) | 0 | 0.18s | power2.in |
| Width | 0.06s | 0.60s | back.out(1.25) |
| Height + radius (follows width) | 0.10s | 0.65s | back.out(1.1) |
| Bump on state change (scale 1.06, yoyo) | 0.06s | 0.18s × 2 | power2.out |
| New content in (unblur, scale .92 → 1) | 0.24s | 0.45s | power3.out |
| Expanded rows stagger (y 12 → 0) | 0.26s | 0.50s, +0.06s each | back.out(1.7) |

- **Press feedback:** the island scales to .96 and buttons to .85, then release with elastic.out(1, 0.45).
- **Shape lead:** the width leads and the height follows, so the morph reads as one fluid blob, not a box resize.

## 14. Controls

The native look is removed (`appearance: none`), and every control is rebuilt from the same tokens as the island.

| Control | Spec |
|---|---|
| Field (text, select, button) | Height = compact island height (36), pill radius 18 |
| Card | Radius = field radius + card padding = 18 + 16 = 34 |
| Segmented | Track 36, thumb inset 4 → radius 14; the accent thumb slides to the selection |
| Checkbox | 24, r8 (= `--sel` / 3: a soft square, still clearly not a radio), 2px stroke; the tick is the `#check` icon used as a mask |
| Radio | 24 circle (`--sel` / 2), 10 dot |
| Switch | Material 3, 48 × 28 outlined track (r14, 2px stroke → inner r12). Thumb 20 at inset 2 → r10, grows to 24 (r12) while pressed. Thumb shows a 14px glyph: cross when off, accent tick when on |
| Range | 4px pill track, accent progress, 20 white thumb |
| Dropdown list | Raised surface, inset 4. Options are 36 pills (r18), so the list is r22. Option text sits on the field's 16px text line (4 inset + 12 padding). Hover = fill; selected = accent 600 with a trailing `#check` on the chevron's line. The chevron flips 180° on open, and the list springs down 8px from the field |

- **Selection controls share one height**, `--sel` = 24 (the compact item box), so checkboxes, radios and switches line up on a row.
- **Optical size:** equal measurements don't look equal. A long pill reads smaller than a square or circle of the same height, so the switch overshoots by `--optical` (4): 28 against 24. Round glyphs overshoot the cap height for the same reason.
- **States:**
  - Selected, on or progress = the **current state accent**, with `--on-accent` ink.
  - Off = white 12% fill.
  - Focus = a 2px accent ring. On fields it sits inside the edge, so the pill shape is kept.

## 15. Strokes

> Every border, outline, focus ring and icon stroke is **2px ≤ rendered width ≤ 5px**, measured **on screen**.

- **One token:** all of them use `--stroke = clamp(--stroke-min, 2px, --stroke-max)`, so it can't be set out of range.
- **Icon strokes are non-scaling.** A 16px icon gets the same 2px line as a 28px one. A scaled 2/24 stroke would render at 1.33px at 16.
- **Masks and data-URI glyphs** are authored at stroke = 2px × 24 / render size. For example, stroke 3 for a 16px tick and stroke 4 for a 12–14px switch glyph.

## 16. Curve clearance

> Text never sits inside a corner curve.

**Shapes vs text:**
- Shapes (pills, circles, tiles) stay on the concentric padding line (rule 3), because their own curve follows the corner.
- Text is a square block, so its cap-top corner must stay at least one padding away from the curve.

**Worst case**, square-shouldered text, from the corner circle (centre R, R):

```
(R − x)² + (R − capTop)² ≤ (R − pad)²

card:        R 34, pad 16, capTop ≈ 19.4  →  x ≥ 23.5  →  24
island end:  R 42, pad 18                 →  24
```

- So square-shouldered text (labels, headings) that touches a rounded corner or pill end is inset to `--pad-l` (**24**), not the container padding.
- Text along a straight edge keeps the normal padding.

### Equal clearance

- Both ends of a row keep the **same minimum ink gap** to the curve: the concentric gap, `--pad-s` (18).
- **Round glyphs** like digits clear the curve the way circles do, so their inset is found by measuring, not from the formula.
- **No stacked labels:** a small label must never sit stacked on a big value at a pill end. Its square corner pokes into the curve (measured 14px against 18). It moves into the meta instead.

### Balance check

Balance is rendered and measured, not eyeballed. A row passes when:

- the minimum ink-to-curve gap is equal (±1px) on both ends, and
- the ink-weighted centroid is within **±4px** of the centre. The centroid is a moment, so it accounts for distance from the centre.

**Don't** balance raw left/right ink totals. Ink far from the centre has more leverage, so equal totals can still tip the row.

**Timer, measured:** gaps 17.9 / 17.8, centroid +0.7px. The raw ink ratio is 1.24, which is fine for the reason above.

## 17. Edge cases

Each case below was reproduced in a render, fixed, and is re-checked by a scripted scenario run through the Chrome DevTools protocol.

### Content length
- **Priority when space runs out:**
  - The **value** (hero, time) never truncates.
  - The meta subtitle truncates first, then the title.
  - Text stays on a single line with an ellipsis and never wraps.
- **Compact width:**
  - The compact island grows to fit its trailing label, **on both sides equally**, so the sensor zone stays centred (rule 4).
  - Each slot grows from `--slot` 52 up to `--slot-max` 80. Past that, the label truncates.
  - Example: "Christopher Montgomery" makes the island 288 wide and shows "Christop…". The label may never cross into the sensor zone.
- **Card rows:** the control column is only as wide as its control (a 24 checkbox doesn't reserve 168). Labels stay on one line and truncate last.
- **Initials:** use the first **grapheme** (`Intl.Segmenter`), so emoji, accents and flags are never split in half.
- **Empty input:** falls back to a word ("Unknown").

### Numbers
- **Durations:** `m:ss` below an hour and `h:mm:ss` from an hour on (never "102:08"). Always `tabular-nums`.
- **Hero size:** steps down one size (36 → 30) at 6+ characters, so `h:mm:ss` still fits with its curve clearance.

### Time
- **Clock, not ticks:** time is read from the clock using anchor timestamps, never counted by ticks. Background tabs throttle timers, so a counted value drifts. Ticks run at 4 Hz, so a second flips within 250ms.
- **Timer completion:** the timer stops at 0, reads "Done", and auto-expands with a bump. Pressing play again restarts it.
- **Media end:** media that reaches its end pauses, and the bars stop instead of animating over silence. Pressing play again restarts it.

### Viewport
- **Width:** the expanded island and cards are `min(372px, 100vw − 32px)`, which keeps a 16px gutter at any width with no horizontal scroll down to 320px.
- **Resize:** every shape is re-derived when the viewport is resized.

### Scrolling
- **The page never scrolls.** Neither does the Shelf as a whole: each column fits the screen, and the host page's scroll is blocked and pinned while the Shelf is open.
- **A block scrolls inside itself, with no scrollbar** (`scrollbar-width: none`). The block body scrolls, never a list inside it, and `overscroll-behavior: contain` keeps the scroll from chaining to the page.
- **"More below" replaces the scrollbar:** while there is content below, the bottom 64px blurs out into the card colour and a bobbing chevron offers the rest. A tap scrolls 80% of the block (cubic-out, 450ms; instant with reduced motion). At the end, both go away. In forced colours the fade is dropped and only the chevron stays.
- **Island panels (R, Q)** are the one exception: their body scrolls with a thin scrollbar (`#ffffff33` thumb, transparent track).
- **No horizontal page scroll.** The only sideways scroll is the Shelf's tab strip (shown when the Shelf is under 900 wide or 600 tall), with its scrollbar hidden.

### Motion & input
- **`prefers-reduced-motion`:**
  - No springs, scale, blur, bump or looping bars (the bars use static heights).
  - Content crossfades in 150ms and the shape snaps.
- **Measured elements never transition.** Elements read synchronously, like the token probe and the label measurer, must not animate, or every read returns the previous value. This was found when reduced motion turned every shape into a 128px circle.
- **Keyboard:**
  - Enter or Space toggles the island, and Esc collapses it.
  - The island has a visible `--stroke` focus ring and `aria-expanded`.
  - When a panel hides with focus inside it, focus returns to the island, never to a hidden node.
- **Interruption:** interrupting a morph mid-flight continues from the current shape. The timeline is killed, not finished.

### Missing features (progressive enhancement)
- **No `round()`:** the scale's computed values are typed out in an `@supports` fallback.
- **No `text-box-trim`:** `line-height: 1` keeps the hero roughly centred.
- **No customizable `<select>`:** the native list is used, with the pill field kept.

### Known gaps (not built yet)
- **Two activities at once** (for example, a call during music). The real Dynamic Island splits into a pill plus a detached bubble.
- **Right-to-left layouts.**

## 18. Magnification

The design works under **page zoom** and under a **larger text-size preference**.

- **Everything is `rem`.** A larger default font size, or Firefox's text-only zoom, scales the *whole* design together, so geometry, radii and the ratios in rules 3 and 16 still hold. Strokes are the only exception: they stay in px, because rule 15 bounds them in screen pixels.
- **Page zoom shrinks the CSS viewport.** 1280px at 400% leaves 320 CSS px.
  - Everything works down to **320 CSS px**, which meets the WCAG 1.4.10 reflow requirement.
  - The island and cards are `min(372, 100vw − 32)`.
  - The compact island is never wider than the expanded one.
  - There is no horizontal scroll.
- **Content steps down by container size, not viewport.** Container queries on the panel and the card decide this:

| Container | At | Change |
|---|---|---|
| Card | ≤ 288 | Label stacks over a full-width control. Checkbox and switch rows stay inline |
| Panel | ≤ 320 | `h:mm:ss` hero 36 → 28, transport gap 16 |
| Panel | ≤ 240 (beyond WCAG, 500%) | Timer meta hides and the hero is 28. For `h:mm:ss` the secondary action also hides. The value and the primary action always survive |

- **Icon grid** reflows to fewer columns (`auto-fill`).
- **Shapes** are re-derived from the tokens on every morph and on resize. Zoom fires a resize.
- **Verified** across zoom 100–500% × 7 states, plus 20px and 24px root sizes (49 scenarios). The check covers page scroll, ink outside the island, the sensor zone and card overflow.

## 19. Word limits

The island is read at a glance, in under a second, so every text slot has a word and character limit.

- **Characters** are graphemes, so an emoji counts as one.
- **Limits are derived** from the slot's width at the default 372px layout:

```
chars = floor(slot width / (0.55 × font size))     0.55em = Google Sans average advance, minus a margin
```

| Slot | Width | Size | Words | Chars |
|---|---|---|---|---|
| Compact trailing label | 66 | 13 | 1 | 8 |
| Call title (name) | 156 | 15 | 2 | 18 |
| Call status | 156 | 13 | 3 | 16 |
| Music title | 220 | 15 | 4 | 25 |
| Music artist | 220 | 13 | 3 | 25 |
| Timer title / status (above and below the time) | 216 | 11 | 3 | 24 |
| Card field label | 160 | 13 | 4 | 22 (40 next to a small control) |
| Button | 132 | 13 | 2 | 12 |
| Segment | 83 | 13 | 1 | 8 |
| Dropdown option | 116 | 13 | 4 | 16 |
| Section header | — | 13 | 2 | 20 |

**Over the limit:**
1. Whole words are dropped first.
2. Then the text is cut, at a word boundary if that keeps at least 60% of it, and an ellipsis is added.
3. The compact label shows the **first word only, with no ellipsis**. It's a given name, not a cut.
4. The full text stays available as the element's `title` (a tooltip and accessible name).
5. CSS ellipsis is only a backstop, for zoom and narrow screens.

**Numbers** aren't limited by words. They use `m:ss` or `h:mm:ss` (rule 17), at most 7 characters.

| Input | Shown |
|---|---|
| "Alexandria Ocasio Cortez-Smith", compact | Alexand… |
| Same name, expanded | Alexandria Ocasio… |
| "Everybody Wants to Rule the World" | Everybody Wants to Rule… |
| "👩‍👩‍👧‍👦 Family Group Chat Call" | 👩‍👩‍👧‍👦 Family…, avatar 👩‍👩‍👧‍👦 |


## 20. Notch

> The notch is the island's **only** "make room" form: 56 × 8, radius 4 (`h / 2`, rule 2), at the same anchor as every other state.

- **Same place, same motion.** The island never moves to another spot on a site. It only changes size, through the normal morph (rule 13).
- **Idle → notch.** With nothing live, the island rests as the notch. Hovering it (with a larger invisible hit area) or focusing it morphs it to the full idle pill, so a click still opens Home.
- **Auto-dodge → notch.** With an activity showing, the island morphs to the notch when:
  - the pointer is within 24px of it, **over an interactive element it covers** (search box, input, button, link), or
  - focus is in a text field it covers.
- **While dodged:** every click passes through to the page, the bubbles step away, and the island drops keyboard focus.
- **Coming back:** it morphs back 350ms after the pointer leaves the area and focus is gone.
- **No false dodges.** Approaching over empty space, or pointing at the island itself, never dodges. Expanded, Home and the Shelf never dodge, because those were opened on purpose.

## 21. What counts as media

> The island shows **media you are listening to**, not every `<video>` that moves.

A page counts as media only when **the site announces it through Media Session**: it has set `navigator.mediaSession.metadata` with a title (what feeds the OS media controls), and it is playing. Playing is the site's `playbackState`; when the site leaves that at `none`, the playing state of its media element.

This excludes, with no heuristics: YouTube hover previews, autoplaying hero / background videos, decorative loops and plain `<video>` / `<audio>` that a site did not label as media.

- **Once shown, it stays.** Pausing, muting it on the site, seeking or moving to the next track keeps the activity and its controls. It leaves when the site clears its Media Session metadata, the tab closes, or it has been paused for 5 minutes.
- **The target is the element you can hear.** When a qualified player is paused and a muted preview plays, the island keeps controlling the real player (scoring: audible > playing > size).

---

## 22. Smart selection

The island suggests one useful thing to do with the text you select. It helps without getting in the way.

- **When it appears:** only after you finish selecting (mouse released, or 0.5s after a keyboard selection). Never for text inside a field you are editing, a lone number or symbol, or our own UI.
- **What it suggests:** the most specific match wins: email › link › colour › phone › duration › unit › maths › paragraph (40+ words) › word › text. Text in another language suggests **Translate** first.
- **Compact first:** a prompt is a page-local toast: a lead icon plus one verb ("Search", "Define", "Summarize"), or the answer itself ("= 84", "3.11 mi"). Tapping the island opens the options. The suggested action is the tinted lead button, and at most two more follow it.
- **Never steals anything:** no focus change, no sound, no bump, and no screen-reader announcement for a prompt. Clicking the island never clears the page selection. Only results (a summary or translation) are announced.
- **Goes away:** after 8s untouched, on Escape, when the selection is cleared, or with a tap on the open suggestion. Dismissed text does not come back until you select something else.
- **Yields:** a real alert (toast) or the Shelf always wins. The suggestion lives in the page that made it, and other tabs never see it.
- **Reading layout (R):** the one layout whose height follows its content: 48 head + 1–8 lines of 13/20 text (it scrolls after that) + pills. It is used only for a summary or a translation.
- **Honest labels:** AI output says "On-device AI". The fallback says "Key sentences". Nothing downloads a model without asking.
- **AI chats (FEATURES 2.12):** a response is a live activity, like a download: the site icon and the elapsed time. It appears after 1.5s, never sooner. "Replied" is an alert only when you were not watching and did not press Stop.
- **Question layout (Q):** like R (its height follows the content): a 48 head, the question (13/20, at most 3 lines), one 48px row per choice (number, title, hint; at most 6), then pills. A choice is answered by its text, never by its position alone.

## 23. Moments and reminders

Keep the island alive when nothing is going on, without it ever becoming a nag.

- **Budget:** Moments are rare by design (Gentle: one per 45 min, Lively: one per 15 min, at random times). Reminders you set come on schedule, outside that budget, but no Moment follows within 10 minutes of one.
- **Only into silence:** an empty island, the user present (not idle), not typing, not fullscreen. Anything real (music, a call, a timer, an alert) always wins.
- **Short and kind:** at most 3 words (2 is the sweet spot), in plain words. No guilt, no streak pressure, and no exclamation marks except to celebrate.
- **Words only, in the normal island:** greetings, Moments and reminders are a text-only pill (no icon, no emoji). It is as wide as the line needs (two lines at most, 56px tall) and never expands by itself. One tap does one thing: dismiss it, open what it is about (to-dos open the Shelf), or show its actions (a reminder's Done / Snooze). The amount is set in Settings (Off / Gentle / Lively).
- **Local:** written into the extension. Nothing about the user is sent anywhere to pick them.
- **Site greetings:** the same rules apply. One short line (at most 30 characters, never clipped). Funny, but never at the user's expense.
- **Block reveals (Shelf):** content starts once its card has landed (0.3s). Rings draw in, numbers count up over 1.1s, bars grow from the baseline staggered by 0.06s, and rows rise in staggered by 0.05s. Transforms and opacity only. Reduced motion shows the final state.

## Token reference

| Group | Tokens |
|---|---|
| Island size | `--w-idle` 128 · `--slot` 52 · `--slot-max` 80 · `--w-expanded` min(372, 100vw − 32) · `--h-compact` 36 · `--h-exp-s` 84 · `--h-exp-l` 184 (derived) · `--r-max` 44 |
| Items | `--box` 24 · `--ctl` 48 · `--art-l` 56 · `--prog-h` 16 · `--ctl-row` 32 |
| Spacing | `--optical` 4 · `--gap-xs` 8 · `--gap` 12 · `--gap-l` 16 · `--pad-l` 24 · `--pad-s` 18 (derived) · `--in-compact` 6 (derived) |
| Radii | `--r-compact` 18 · `--r-exp-s` 42 · `--r-exp-l` 44 · `--ri-compact` 12 · `--ri-exp-s` 24 · `--ri-exp-l` 20 · `--r-field` 18 · `--r-card` 34 · `--r-xs` 8 (= `--sel` / 3) |
| Controls | `--h-field` 36 · `--w-field` 168 · `--seg-in` 4 · `--sel` 24 · `--sw-h` 28 · `--sw-w` 48 · `--sw-in` 2 · `--sw-icon` 14 |
| Type | `--t-base` 13 · `--t-ratio` 1.15 · `--t-micro` 11 · `--t-sub` 13 · `--t-title` 15 · `--t-display` 20 · `--t-hero` 36 · `--cap` 0.7 · `--tracking-tight` −0.02em |
| Icons | `--icon-s` 16 · `--icon-m` 20 · `--icon-l` 24 · `--icon-xl` 28 |
| Strokes | `--stroke-min` 2 · `--stroke` 2 · `--stroke-max` 5 |
| Colour | `--c-surface` #000 · `--c-text` #fff · `--c-sub` #8e8e93 · `--c-card` #1c1c1e · `--c-fill` white 12% · `--c-fill-hi` white 20% · `--c-track` white 18% · `--c-line` white 30% · `--c-music` · `--c-call` · `--c-timer` · `--c-danger` · `--accent` · `--on-accent` |
