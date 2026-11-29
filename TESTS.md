# What was tested and what was not

Date: 2026-11-27/28. Branch `arena/60aae8ed-…` carried rounds 3, 4 and 5; rounds 6 and on
are on `arena/74147083-muhammad-ibrahim-portfolio-liv`, from `daa6b5f`.
Production runs `main` = `daa6b5f` (rounds 1–5, merged) at
`https://muhammad-ibrahim-portfolio-live.vercel.app/`; round 6 below is on this branch only.
Everything below was measured in this sandbox against the files in this repo.
The rig lives in `.verify/` (gitignored): a static server, a real headless Chromium
(`puppeteer-core` + `@sparticuz/chromium`), and the checkers `check.js`, `dom-test.js`,
`premium-test.js`, `contrast.js`, `verify.js`, `rm.js`, plus `extra.js` / `seams.js` for the
section PNGs that were looked at by hand. Round 6 added `round6.js` (the geometry sweep, the
float and the pixel contrast), `dom-rm.js` (markup and motion) and `probe6.js` (links, viewer,
network); the round-5 files were not preserved in the sandbox, so round 6's three cover the
same ground.

## ROUND 7 — one final section, one tidy bar

Two things, nothing else. The end of the page said the same thing twice — the contact band had
the four icon buttons, the phone and the mail address, and the footer below it repeated the idea
with its own headline, the same four icons again and a paragraph about how the page was built.
And on a phone the bar spread its four parts across the whole row, so the two icon buttons
floated in the middle with a wide gap on each side.

| what | before | after, measured |
|---|---|---|
| The end of the page | `06 / CONTACT` band (78/96/128 px padding) + a 60 px-tall footer: headline "Let's build it.", a note about the build, a second row of the same four icons, then the copyright line | ONE night band: the head, one icon row, one phone + mail line, 48 px, a hairline, a 24 px strip with the mark + copyright on the left and "Back to top ↑" on the right |
| Words a visitor does not need | "Reply time varies, so I do not promise one.", "The WhatsApp button opens a chat with the message started. My Fiverr profile keeps its rating and order details on Fiverr's side.", "Built by hand: static HTML, CSS and vanilla JS…" | all three sentences gone; the intro is the one line "One message is enough to start. Based in Abbottabad, Pakistan." |
| Duplicate links | 4 icon buttons in the footer on top of the contact four (14 `.ib` on the page, 9 prefilled WhatsApp links, 33 outbound) | 4 in the section only (10 `.ib`, 8 WhatsApp, 30 outbound); the strip holds exactly one link: Back to top |
| Contact band height | text ended ~200 px above a tall footer, the band 78–128 px of padding at the bottom | `#contact.band{padding:72px 0 48px}` at every width, and 48 px from the last line to the hairline; the document is 8 594 px at 1280, 227 px shorter than round 6 |
| The bar | `.bar-in` was `justify-content:space-between` over four items: logo, links, icons, burger → the icons sat mid-row with 198 px of nothing on either side at 360 | one flex row, two ends: brand on the content edge, then `.nav{margin-left:auto}` and one `.bar-act` cluster (WhatsApp, GitHub, burger) with `gap:10px` |
| The three actions | icons 48 px / radius 14 / fill .1, burger 48 px / radius 12 / border .26 / fill .08, gaps 8 px in the row and 2 px of stray margin | one box for all three: 48×48, radius 14, `1px solid rgba(243,237,225,.22)`, `rgba(243,237,225,.1)`, one hover (gold, ink to night, 1 px lift) and one day flip — measured gaps **10 px and 10 px**, equal |
| Sheet alignment | `.nav-list{padding:8px 14px}` — its links started 2 px left of the page's content edge | `padding:8px var(--pad) 16px`: sheet links 16..304 at 320, 16..344 at 360, 20..370 at 390, 32..736 at 768 — the same edges as the sections |

The arithmetic the layout rests on, so it can be checked instead of admired:

- wrap at 320/360 is `100% − 2×16`, at 390–599 `− 2×20`, at 768 `− 2×32`, at 1280+ `1200 − 2×40`.
  The bar uses the same `.wrap`, so its content edges are the sections' content edges: brand
  left edge and the burger's right edge both measure a 0 px difference from them at all eight
  widths (320, 360, 390, 412, 768, 1024, 1280, 1440).
- the narrowest row: logo 48 + three 48 boxes + three 10 px gaps = **222 px of a 288 px row**,
  one line, 66 px to spare. So nothing is dropped at 320: your "if they do not fit" condition
  does not fire, and GitHub stays visible (it is also in the contact row, the hero and the sheet).
  At 768, with the name back, the row needs 452 of 704.
- bar height: 61 px below 768 and 65 px above = `--bar-h` 60 / 64 plus its 1 px hairline, and it
  does not change when the sheet opens (measured at all five widths that have a burger).
- the strip: 24 + max(38, 48) + 24 = 97 px on tablet and desktop; on a phone the two lines
  stack centred and it is 145 px, both on one centre line (160/160 at 320, 180/180 at 360).
- the contact icon row is one flex line at every width: 4 × 60 px + 3 × 10 at 320 (270 of 288),
  4 × 64 + 3 × 14 from 360 up. Below 360 the phone number and the mail address become two lines
  of one block, both starting at x16, so the 48 px link box never hangs below its own line.

| Measured this round | Result |
|---|---|
| `check.js` | **0 fail / 101 pass** — the strip (one link, no icons, hairline, 24 px, 48 px back-to-top), the band's 72/48, the bar's one-cluster rules, the three actions' identical box, the sheet on `--pad`, and that the deleted headline/note/second icon row are absent from **both** files. Five of its round-6 assertions described the two-column contact band that round 7 replaced; they were rewritten to the new layout rather than deleted, and 24 new checks were added (82 → 101) |
| `r7.js` (new) | **0 fail** at 320 / 360 / 390 / 412 / 768 / 1024 / 1280 / 1440 — every gap in the cluster (10, 10), both content edges (Δ0), one line at every width, sizes and radii identical, the burger's X, `aria-expanded` ⇄, Esc returning focus, the sheet's 6 links ≥ 48 px, the strip's geometry, "exactly one WhatsApp / Email / Fiverr / GitHub in the final section", the 48 px mail target, horizontal scroll 0, tap targets, and the ink of every new line against the ground it is painted on |
| `round6.js` | **0 fail** — the round-6 work still holds: every head fills ≥93.8 % of its row at 1024–1920 with a 32–40 px gutter, About's columns end 23 px apart, the tiles and steps are level, no clipped text but the browser-bar mock, the float behaves, clicks leave the page where it is, and a reload at 2 600 px stays in the same section with `hash:""` |
| `dom-rm.js` | **0 fail / 13 pass** — names, landmarks, one `<h1>`, skip link, `lang="en"`, every `#anchor` resolving, the scroll lock, and motion: `prefers-reduced-motion` → 0 animations, `lite` → nothing looping, no layout-property transition |
| `probe6.js` | **0 fail / 23 pass** — 30 outbound links (bar 1 WA + 1 GH, hero, services ×5, contact) all `target=_blank` + `rel=noopener`, 8 prefilled WhatsApp messages, no Upwork / LinkedIn / socials, no price wording, no Hindi/Urdu, 27 `<img>`s decoded, the viewer still opens without moving the page, 0 console messages, 0 failed requests |
| contrast | `.foot-legal` 6.64:1 (62 % ivory at 12 px on `#0B1220`), `.foot-top` 11.97:1, `.contact-nums` 11.98:1, the mail link 16.06:1, the bar's icon ink 11.64:1 on its own fill. The strip's copyright line is the quietest run on the page and it is above 4.5:1 |
| behaviour | the strip's Back to top: 2 200 → 0 px in 720 ms, `hash:""`, and the floating arrow is off when it arrives; the scroll-spy still highlights **Contact** at the bottom of the page; a reload at 2 600 px came back at 2 600 px |
| weights | `index.html` 52 997 B (was 54 626), `style.css` 46 687 B (< 60 KB), `script.js` 14 672 B (< 25 KB), 26 WebP + fonts → **636.4 KB** (< 750 KB) |
| PNGs looked at | the bar closed at 320 / 360 / 390 / 412 / 768 / 1280 / 1440, the bar with the sheet open at 320 / 360 / 390 / 412 / 768, the hover state of the first action, and the whole end of the page (band + strip) at all eight widths — `.verify/shots/r7-*.png` |

One fix the PNGs and the sweep found, not in the brief: with Back to top moved into a strip that
sits only ~97 px above the bottom of the page, the floating arrow and the strip's own arrow
overlapped in the corner at 360 and 1280. `paint()` used to wait until the footer link was 96 px
from the bottom edge; it now watches `.foot` itself and steps out as soon as any of the strip is
on screen (measured: `vis:"hidden"` at the foot at both widths).

## ROUND 6 — the columns face each other, and the arrow floats

Three things, nothing else. On a PC screen the section headers, the *About* facts and the
*Services* rows were written into the left of their row with the whole right side left empty;
the back-to-top control lived in the footer, where it only appears after you have already
reached the bottom; and the DailyMB row carried two drawings where its own real screens should
have been. The wording, the colours, the type scale, the hero, the frames and the mobile
layout are as they were.

| what | before | after, measured at 1280 (a 1200 px wrap) |
|---|---|---|
| Section head | title 442 px wide, 798 px of blank to its right | the head is a grid: title 818 px on the left, its note 326 px on the right, both ending 40 px from the row's edge — the page gutter, not dead space |
| About / *what I am not* | the two columns ended 260 px apart, and the fact labels and values had no columns at all | each fact row is a real `112px minmax(0,1fr)` grid; the text column is 624×236 and the facts 532×259, bottoms 23 px apart, the first line of prose 1 px from the first label |
| Services rows | title top-aligned, the note under it, ~400 px of empty right | `align-items:center` at 900 and up, so icon, index, title, note and the *Ask on WhatsApp* link share one centre line (row 94 px, link x1080 of 1200) |
| Contact | a 374 px note with 866 px empty beside it | the header and the contact block are one band that fills 93.8 % of the row, its two blocks level (bottoms 0 px apart) |
| Back to top | a text link inside the footer | a 56 px round arrow fixed bottom-right: hidden at the top, in from 380 px of scroll, out again at the footer, hidden while the menu sheet or the screenshot viewer is open |
| DailyMB | one real screen, two coded drawings | three real screens from the phone, padded to one height |

The document went from 9 941 px to 8 821 px at 1280: less empty space, not less content.

The arithmetic, so it can be checked instead of admired:

- wrap = `min(1200, 100% − 2×40)`; at 1280 that is 1200 px, and `.shead` is now that wide
  (`max-width:none` at ≥1024 instead of the old `46ch` cap on the whole block).
- head grid ≥1024: `minmax(0,1fr) minmax(0,30ch)` + 40 px gap, `34ch` at ≥1280. With the note
  at 46 px its column is 288 px (1024) / 326 px (1280), so the title keeps 632 px / 818 px and
  wraps to two lines. `align-items:end` puts both on one baseline; `.num` spans both columns.
- facts: 532 px column − 112 px label − 26 px gap = 394 px for the value, which is why the value
  column can now be aligned to the text column's right edge (inner 708 → 1240 measured).
- the DailyMB row's three frames are one `1fr 1fr 1fr` grid, so the 8 % middle emphasis and the
  level captions came from the media system that was already there — no new rule per project.

| Measured this round | Result |
|---|---|
| `check.js` | **0 fail / 82 pass** — the three fixes asserted (head grid, `#contact` band, `112px 1fr` facts, centred services, the float), plus the standing rules: no green in the UI, no Hindi/Urdu, no `#top`, no `scrollRestoration`, no price wording, `data-cap` on every shot link, tag balance, and the size caps. Two of its five initial fails were real leftovers and are fixed: dead `.nav-wa` / `.tiles-3` rules, and the whole `.illo` + `.diagram` block, dead once DailyMB had real screenshots |
| `round6.js` | **0 fail** at 360 / 768 / 1024 / 1280 / 1440 / 1920: horizontal scroll 0 everywhere; every head ≥88 % of its row with ≤64 px of blank right; no `.step-card` and no tile differing in height at any width; per-stage frames equal with the middle 8 % bigger; captions level (≤1 px); tap targets ≥48 px; the only clipped text is the browser-bar mock, trimmed on purpose; the float shows at 1 400 px, hides at the top / footer / open viewer, gets a `:focus-visible` ring, and its click from 2 400 px returns to 0 px with `hash:""`. A reload at 2 600 px stayed at 2 600 px in the same section |
| `dom-rm.js` | **0 fail / 13 pass** — every control named (a link holding an `<img alt>` counts), `aria-expanded` ⇄ and label ⇄ on the burger, the sheet's 6 links with its scroll lock and focus handed back on Esc, `lang="en"`, 1 `<h1>`, a skip link, `#anchor`s all resolving, and motion: `prefers-reduced-motion` leaves **0** animations, `lite` leaves 4 one-shot entrances with the hero glow and the marquee off and nothing looping, and no `transition` anywhere touches a layout property |
| `probe6.js` | **0 fail / 23 pass** — 33 outbound links all `target=_blank` + `rel=noopener`, no Upwork / LinkedIn / socials, 9 WhatsApp buttons with the same English first message, no price wording, 27 `<img>`s decoded (the three DailyMB at 460×969), the viewer opening on a real file without moving the page and hiding the arrow, 0 console messages, 0 failed or 4xx requests |
| contrast, from painted pixels | the ink is the element's own declared colour, the ground the colour actually behind it: `#services h2` 15.42:1, `#services .sintro` 7.86:1, `#process .how h3` 16.37:1, `#about .facts b` 15.42:1, `#about .facts .mono` **5.11:1** (the tightest run a visitor is asked to read), `#contact .contact-nums` 16.06:1, `#contact .contact-note` 8.47:1, the arrow 12.97:1 against its own circle. Sampling 11 px letters as pixels reads lower (4.25:1 at 1280) because a glyph that size is half anti-aliasing; the score quoted is the colour pair, and the pixel figure is printed beside it |
| the two screenshots | `git show` of `0338821:images/dailymb-1.webp` and `5e8f241:images/dailymb-3.webp`, then padded — not cropped — to 460×969 with the app's own `#09120F` (417 px and 209 px of it, taken from the corner pixels of each file): 8.9 KB and 13.2 KB. Compared against the drawings in one PNG before deciding |
| weights | `index.html` 54 626 B, `style.css` 45 548 B (< 60 KB), `script.js` 14 580 B (< 25 KB), 26 WebP 476 440 B (the 24 of round 5 plus the two DailyMB screens that came back), fonts 69 032 B → **636.8 KB** with every image and font (< 750 KB) |
| eyes on PNGs | `#work`, `#services`, `#process`, `#about`, `#contact` and the DailyMB tile at 360 and 1280, services and contact at 768, the float over the mid page and over the open sheet — level columns, no clipped text, the arrow where it should be and gone where it should not |

## ROUND 5 — the monogram, the icons, the frames

Nine fixes, nothing else touched: the MI mark redrawn, words replaced by brand icons, a real
burger, device frames chosen by project type, four equal cards in *More work*, one media system
for Fitness Pro / Chat Bridge / DailyMB, five services instead of six, a back-to-top that
scrolls instead of changing the URL, and equal heights where the boxes were drifting apart.
Ivory and night, the type scale, the hero, the scroll reveal, the prefilled WhatsApp messages,
the wording and the absence of prices are all as they were.

| Fix | What it became, and how it was measured |
|---|---|
| MI monogram | One `<symbol id="mi-tile">` used by the bar (24 px), the hero card (48 px), the footer line (24 px) and `assets/favicon.svg` (993 B). Rounded square, a soft vertical gradient, one inner highlight, one drop shadow — the mirrored reflection under the hero mark is gone with its CSS. Rendered at 24, 48 and 120 px on ivory and on night, and the favicon at 16, 32 and 64, in one PNG, and looked at: `.verify/shots/mi-sizes.png` |
| Icons instead of words | WhatsApp, GitHub and Fiverr are the official paths from Simple Icons 16.38.1 (CC0), inlined as four `<symbol>`s; the email mark is a drawn line envelope. No official green anywhere — the marks inherit ivory or gold. 14 icon buttons: bar 48 px, hero 56 (WhatsApp, gold) + 52, contact 64 ×4, footer 48. *(round 7: ten, and the bar's are one cluster — see `## ROUND 7`.)* Measured: **0 under 48 px, 0 carrying words, 14 with `aria-label` and 14 with a `title`**, focus ring on the bar's WhatsApp button = `2px solid rgb(214, 164, 92)`. Every link is still a real link and every WhatsApp link still opens a prefilled English message |
| The bar | The text pill is gone; the two icon buttons sit at the end of `.bar-in` (not inside `nav`, so they do not inherit the link styling). Measured 838 px of content in the row, so one row only starts at **920**, and the burger + sheet cover everything below it. Bar height 65 px at 1280/920/768 and 61 px at 360/600/700 — at 768 it used to wrap to 105 px |
| Burger | Three 20×2 px lines that fold into an X while the sheet is open (measured `matrix(.707,.707,-.707,.707,0,6)` / `matrix(.4,0,0,1,0,0)` / the mirror of the first), `aria-expanded` true ⇄ false, label "Open menu" ⇄ "Close menu", sheet 323 px with the same 6 links at ≥ 48 px, Esc and an outside click close it, focus goes back to the button, `matchMedia` in the JS listens on the same 920 |
| Device frames | Phone frames (8 px bezel, camera pill, two side buttons, one light edge, `cover` + top) for Mental Maths Practice and Street Food Empire; browser windows (three dots in ivory/gold/navy, a rounded pill with the deployed domain) for ReviewNudge, My English Practice and Blue Peak Store — their captures are portrait, so the windows are narrow "responsive view" ones. 26 slots: 9 phone, 13 browser, 3 extension, 1 wide panel. Measured: the two sides identical at 360/600/700/1280, the middle exactly 8 % larger on both axes (a `scale(1.08)` on its bottom edge, so its base and its shape stay with its neighbours), no tilt anywhere |
| Four equal cards | `align-items:stretch` + `grid-auto-rows:1fr`, the media box a fixed `16/10` at the top, the description clamped to 3 lines, the buttons `margin-top:auto`. Heights 669.9 / 669.9 / 669.9 / 669.9 px at 1280 (media 546×341), 733.6 ×4 at 768 (662×414), 563.1 ×4 at 360 (302×227), and no leftover gap under the button row. The Fitness Pro caption that mentioned prices is gone |
| One media system for the three | Fitness Pro: three `1.25` browser windows, `cover`, cropped from the left so a headline is never cut mid-word. Chat Bridge: a drawn toolbar strip with the extension icon, the three real popups hanging under it, `contain`, equal slots. DailyMB: the one screenshot that shows the app in the middle, and two coded SVG drawings of real README features (the five answers in Short mode, the 30-day history) in the same phone frame and the same box — each labelled "Illustration, not a screenshot", `role="img"` with the drawing described. DaemonCut keeps its "Concept artwork" label. Every frame in every row: same size, `cover` + `object-position:top`, one label under it on a shared line |
| Five services | The "AI-assisted building" row deleted, the remaining five renumbered 01–05, each with its own prefilled message (5 unique of 5 measured). Heading "Five jobs people actually ask for", the hero counter reads 5, `check.js` and this file follow it |
| Back to top | "Back to top" with an up arrow that bobs *(round 6 added the floating one, round 7 moved the footer's into a slim strip at the bottom of the contact band)*: `animation:bob 1.6s ease-in-out infinite`, transform-only keyframes, stopped by both `html.lite` and `prefers-reduced-motion`. Click: 5200 → 0 px with the URL still `…/index.html` (no `#top`); a reload at 3990 px stayed at 3990 px with `hash:""`; `history.scrollRestoration` is never mentioned in the JS, asserted |
| Equal height | How-I-work steps 166 / 166 / 166 / 166 at 1280 (174 ×4 at 360), About facts 82.6 ×6 (68.6 ×6 at 360), contact icon buttons 64 ×4 (the Fiverr wordmark is 31 px against the line icons' 28 so the four read the same size), the four tiles and all ten stage rows as above |

| Harness work | Result |
|---|---|
| `check.js` | 67 → **108 assertions, 0 fail**. Added: the media system counted from the file (26 slots / 24 preview links / 9 phone + 13 browser + 3 extension + 1 panel / 5 middle slots / 8 three-up rows), "first shot centred" for the trios that have a middle, icon-button label + title + no-words + 48 px box + focus ring, the burger's classes and its 920 threshold, the X transform, five services numbered with five unique prefills, the four tiles' stretch + `margin-top:auto`, back-to-top (label, 1.6 s, transform-only, lite and reduced-motion both stop it, `preventDefault` + `scrollTo`, no `scrollRestoration`), drawings labelled, the old frame classes absent, no tilt, no prices anywhere, tag balance kept, and that every one of the 30 off-site links carries `target="_blank" rel="noopener"` |
| `premium-test.js` | 24 → **28 checks, 0 fail**. The image test was rewritten for the new system (a screenshot must *cover* its frame and be top- or left-anchored; an uncropped one must keep its own ratio; nothing may spill) and a new test compares the label lines inside every row. The clipped-text test now only looks at boxes that actually clip, and the brand tile is asserted as a 48 px target on a small phone |
| `verify.js` | selectors moved to `.dev` / `.slot` / the label as a sibling: `h-scroll=0`, `small taps: []`, `narrow cols: []`, every stage `minPad≥1`, `cap:ok` on all ten labelled rows, lightbox `{open:true, imgW:420, focus:"lb-box"}`, hover spread live at 40/40 px, all at 360/768/1280 |
| `polish.js` (new) | the round-5 rig: the monogram page, then per width the bar, every icon button's box/icon/label/title, the ten stage rows with each frame's size, ratio, `object-fit`, `object-position`, URL text and label line, the four tiles, the how/steps/facts/services heights, the illustrations, back-to-top, the sheet open and closed, scroll position through a click and a reload, the lightbox, the focus ring — and a PNG per block |
| `shots2.js` / `probe-bar.js` / `probe-cap.js` / `probe-slot.js` (new) | the widths in between (600, 700, 920…) where the row and the sheet change hands, and the measurements behind the two breakpoint fixes |
| `probe-clicks.js` (new) | every button clicked, with the smooth scroll allowed to stop before each measurement: `.svc-go`, the footer icons, the hero icons and text link, the four contact icons, a work button, a *More work* button, a device frame, the footer "Back to top", the brand, the burger. **Nothing moved the page but the two links whose whole job is to scroll** — "See my work" `3976→716` onto `#work`, and Back to top / brand `5200→0` with the URL unchanged. A frame opens the lightbox with the page frozen under it (`moved 0`, `lock=true`); the burger opens the sheet at 5678 px without shifting it; a reload at 2600 px came back at 2600 px with `hash:""`; the main frame never left the page |
| Re-run in full | `check.js` 0/108 · `dom-test.js` 0/32 · `premium-test.js` 0/28 · `verify.js` clean at 360/768/1280 · `contrast.js` 536 still runs + 146 hover runs, **0 under par, worst 5.11:1** · `rm.js` reduced-motion / lite / full at 360 and 1280 all clean · `node --check script.js` clean |
| Weights | `index.html` 58 191 B, `style.css` 43 667 B (< 60 KB), `script.js` 14 085 B (< 25 KB), 24 WebP 453 812 B, 3 WOFF2 69 032 B → ≈ **623.8 KB** (< 750 KB). `images/dailymb-1.webp` and `dailymb-3.webp` were deleted (the green-accented screen and the settings screen); no file in `images/` is unused |
| PNGs looked at | the monogram sheet, the bar at 360/768/1280, the hero at 360/1280, the sheet open at 360, all six Selected-work stages at 1280 and the first two at 360, all four More-work tiles at 1280 and three of them at 360, the services at 1280, contact and footer at 360/1280, the tiles at 768 |

One real defect came out of `probe-clicks.js` and was fixed in the same round: the five
service buttons were the only off-site links on the page without `target="_blank"
rel="noopener"`, so tapping one navigated the portfolio itself away to wa.me. They now open in
their own tab like the other 25 links; the hrefs and the prefilled messages are untouched.


## ROUND 4 — colour revert + the Honest note removed

Two changes only: the page went back to `main`'s colour layout (ivory bands, `band-2`
one shade deeper, night kept for the hero / the tool strip / contact / footer, dark stages
kept inside them), and the `Honest note` panel in *How I work* was deleted along with its CSS.
Everything above was re-run against the new files, and `contrast.js` was rewritten to sample
the real painted pixels instead of reading `background-color` (a dark stage sitting on an
ivory band is invisible to a background-colour guess).

| Re-run after the revert | Result |
|---|---|
| `check.js` | 0 fail / 67 pass (added: band classes, `.band` before `.band-2`, page ground, no `.honest` left, tag balance for `div`/`section`/`ul`/`li`/`a`/`figure`, and "no ivory literal paints on a light band") |
| `dom-test.js` | 0 fail / 32 pass — `#work`/`#services`/`#about` measured as `rgb(246,241,231)`, `#more`/`#process` as `rgb(239,232,217)`, hero/contact/marquee/footer as `rgb(11,18,32)`, each `.stage` still its own dark gradient, no stray node in a trio, lightbox + focus trap + Esc, nothing under 44 px |
| `premium-test.js` | 0 fail / 24 pass — type ramp steps up (16 → 19 → 24 → 34 → 54.4 → 120.3 px at 1280), no clipped line, no layout property transitioned, hover feedback ≤ 400 ms, media and text never collide, bands flush with a hairline between |
| `contrast.js` | 591 still runs at 360/768/1280 (188 / 200 / 203) + 171 hover runs: **0 under par, worst 5.11:1**. 21 runs skipped because a clip box or a masked band cuts them, 2 too tall for one strip, 98 runs inside `aria-hidden` decoration excluded (the mirrored MI reflection and the marquee's echo — listed under Known warnings) |
| `verify.js` | h-scroll 0 px at all three widths; every preview `fill100%/92-94%`, `minPad≥1`, `noteGap≥8`; all ratios 0.996–1.004; `small taps=[]`, `narrow cols=[]`; name slack 0 / clip 0 at 43.9, 72.2, 120.3 px; lightbox `{open:true, imgW:420, focus:"lb-box", body:"hidden"}`; hover spread 25/25 |
| `rm.js` | reduced-motion / lite / full × 360 and 1280: all clean, no item left faded or shifted (the walker now waits for the reveals, which is how the two "faded work-item" lines were shown to be a test artefact, not a page bug) |
| Weights | `index.html` 43 827 B, `style.css` 41 074 B (< 60 KB), `script.js` 13 494 B (< 25 KB), 26 WebP 472 006 B, 3 WOFF2 64 936 B → ≈ 620.4 KB (< 750 KB) |
| Eyes on PNGs | hero, both work rows, the tool strip joining two ivory bands, "More work" tiles, services, "How I work", about, contact, footer at 360 and 1280, plus tiles at 768 — the dark stages, the light-glass sticky bar over ivory, the dark ink tags and the gold-button ink were each checked in the picture, not only in numbers |
| One real bug the revert exposed | over an ivory band the sticky bar turns light, and `.bar.is-day .nav a` also recoloured the gold WhatsApp pill to translucent navy — 3.93:1. The pill now keeps solid `--night` ink in both states (`style.css`): re-measured at 8.31:1 over ivory, 9.70:1 on its hover gold, and the hover pass then ran clean at every width. |

## TESTED (measured, tool named)

| Check | Result | How |
|---|---|---|
| Static rules: no prices, no reviews/awards, no green in the CSS, no `cursor:none`, honest wording kept, no leftover placeholders | 0 fail / 67 pass | `node .verify/check.js` |
| Weights | `index.html` 44 257 B, `style.css` 40 998 B (budget 60 KB), `script.js` 13 494 B (budget 25 KB), 26 WebP 472 006 B, 3 WOFF2 64 936 B → page ≈ 621 KB (budget 750 KB) | `check.js` + `du -cb` |
| Layout in a real browser at 360 / 768 / 1280 | no horizontal scroll at any width (0 px); every phone, window frame and concept panel inside its stage (smallest padding left 1 px, usually 5–18 px); the note line never touches a picture (smallest gap 8 px); `small taps=[]`, `narrow cols=[]` | `verify.js` |
| No stretched screenshot | every `img` content box within 0.5% of its own file ratio (`R` column, e.g. 1.002), `width`/`height` attributes equal to the real pixels of the file on disk | `verify.js` + `identify` in `check.js` |
| Phone frames | 6 trios of 3 upright frames; the project's first screenshot is the middle one, the 2nd sits left, the 3rd right (asserted on the markup, re-read in the DOM) | `check.js` |
| Real screenshots added | Fitness Pro: 3 shots in browser-window frames; Chat Bridge: 3 popup shots in extension frames (never a phone frame); DailyMB: 3 real phone shots; DaemonCut: generated panel, labelled "Concept artwork I drew for this page. The real console is still being built." | markup + `check.js` + the PNGs |
| No prices inside a screenshot | the third Fitness Pro shot turned out to be the club's price panel — replaced with the gallery shot; `alt`, `data-cap` and the on-page note now match what the picture really shows | looked at the decoded WebP by hand |
| Hover on a mouse | the two side phones open up 25 px each (symmetric), one sheen crosses the middle phone, service rows slide 8 px and their arrow moves; transform/opacity only | `verify.js` + `getComputedStyle` |
| Lightbox | opens from any preview, caption taken from `data-cap`, focus moves into the box, `Esc` closes, page scroll locks, `body=hidden` | `verify.js` |
| Sticky bar | goes light only over a light band (measured from each band's own background), so it now inverts over "How I work" and "About" and stays dark over the night bands | `verify.js` + a DOM probe |
| Menu sheet on a phone | button visible below 768, sheet 323 px tall, 6 links, fully opaque `rgb(11,18,32)` | `verify.js` |
| `prefers-reduced-motion`, lite, full | 3 modes × 360 and 1280: no item left faded or shifted, no transform on the hero words, no running animation except the marquee and the aurora drift (both stopped in lite) | `rm.js` |
| Contrast | see round 4: the current harness samples the painted pixel under every text run, still and under hover | `contrast.js` |
| Body size, heading size | body 16 px everywhere; `h2` 32 px (360) / 33.8 px (768) / 54.4 px (1280); hero name 43.9 / 72.2 / 120.3 px, one whole word per line, `slack=0 clip=0` (never cut) | `verify.js` |
| WhatsApp links | 10 links, each carrying a prefilled English message (`?text=`), the big contact one ending in "Here is what I need:" | `check.js` |
| Image hygiene | every `img` file exists, none over 100 KB, no unused file in `images/`, no loose text node inside a media box (that stray text was a bug, now asserted against) | `check.js` |
| JS syntax | `node --check script.js` clean | node |
| Screenshots actually looked at | hero, work rows, "More work" tiles, services, "How I work", contact, footer at 360 and 1280 | `extra.js` → PNGs in `.verify/shots` |

## KNOWN WARNINGS

- `backdrop-filter` is used on the sticky bar and the hero card. Off in lite mode, and there
  is a `@supports` fallback for browsers without it.
- The BluePeak Terminal preview is the project's own social card, because the live app sits
  behind a sign-in. The page says so instead of pretending otherwise.
- Real app screenshots contain the app's own colours (a green button inside ReviewNudge,
  green and red candles inside the trading card). The site's own palette has no green; no
  screenshot was recoloured to make that look tidier.
- Round 7 deleted the sentence that explained the WhatsApp and Fiverr buttons ("The WhatsApp
  button opens a chat with the message started. My Fiverr profile keeps its rating and order
  details on Fiverr's side.") as builder/meta talk a visitor does not need. The Fiverr button
  itself still carries `title="My Fiverr profile"`.
- The Fiverr row says "My Fiverr profile" and points at the link from the original brief
  (`fiverr.com/paid_promotions?public_mode=true`). If that is not the profile address, the
  label should change or the link should be dropped. Not verified either way.
- `check.js` counts `<img>`s that carry `width`/`height`; the lightbox `img` is sized by hand
  in the CSS because its source is set by JS.
- `contrast.js` does not score text inside `aria-hidden="true"` decoration: the marquee's echo
  row of gold separators, and the drawn shapes inside the two DailyMB illustrations. Both are
  hidden from a screen reader. Every run a visitor is asked to read is scored.
- Round 5 replaced the DailyMB row with two coded drawings; round 6 put the real screens back
  (see `## ROUND 6`). Those two files are app captures that are shorter than the middle one, so
  they are padded with the app's own background to reach one height rather than cropped or
  stretched: the Streak and Settings pictures show the real screen and, under it, that screen's
  own empty space. The stage note says so. The "Illustration, not a screenshot" labels and the
  `.illo` / `.diagram` CSS went with the drawings; DaemonCut still carries "Concept artwork I
  drew for this page".
- Two of the recovered screens still show the app's own teal switches. Green inside a real
  screenshot is what the app looks like; the rule is that nothing the page itself draws is green.
- At 768 the head stays one column: the title runs the full 704 px and the note keeps its 46ch
  reading measure, which leaves 206 px to the right of that paragraph. Two heads side by side
  would give the note 174 px at that width. The facing grid starts at 1024, where there is room
  for both columns to be readable. Mobile is unchanged from round 5.
- The top bar shows its links in one row from 920 px up and folds them into the sheet below that.
  920 is measured (the row needs 838 px), not a device width; at 768 and 820 the bar therefore
  carries the burger, which is what keeps it one line tall there.
- The brand mark in the bar is a 24 px tile inside a 48 px target on a phone (`check.js` asserts
  both), because below 480 the name next to it is hidden.

## NOT TESTED (cannot be done from this sandbox)

- No real Android device. Touch behaviour was measured through an emulated coarse pointer only.
- No Lighthouse score and no frame-rate trace: not available here. Motion was verified by
  checking that only `transform`/`opacity` animate and by reading the computed styles.
- Public response headers (cache-control, content-type) cannot be read over HTTPS from here.
- Every number above was measured against these files served from this sandbox. The branch does get a
  Vercel preview build (see the PR), but that URL sits behind a Vercel sign-in here, so the
  deployed copy was not re-measured.
- The five linked live apps were checked by reading their repos and URLs, not by signing in.
