<img src="kit/naiklabs/icon.svg" width="96" height="96" alt="">

# NaikLabs brand guidelines

**Small tools for daily annoyances.** This is how they look and sound, so every one of them is recognisably from the same place.

- **See it:** [the logo](boards/logo.png) and [putting it to work](boards/in-use.png)
- **Use it:** [finished files](kit/) for the logo and every product
- **Build with it:** [the `naiklabs-brand` skill](../skills/naiklabs-brand/), with starter styles, fonts and an icon maker

## The logo

Ash's cube, standing in Naik's doorway: a lowercase n, with a cube whose three faces are the letters A, S and H.

| <img src="kit/naiklabs/icon.svg" width="88" alt="NaikLabs"> | <img src="kit/products/trodden/icon.svg" width="88" alt="Trodden"> | <img src="kit/products/ownery/icon.svg" width="88" alt="Ownery"> | <img src="kit/products/tracer/icon.svg" width="88" alt="Tracer"> | <img src="kit/products/greengrocer/icon.svg" width="88" alt="Greengrocer"> | <img src="kit/products/gridword/icon.svg" width="88" alt="Gridword"> |
|:-:|:-:|:-:|:-:|:-:|:-:|
| NaikLabs | Trodden | Ownery | Tracer | Greengrocer | Gridword |
| <img src="kit/products/referee/icon.svg" width="88" alt="Referee"> | <img src="kit/products/spectre/icon.svg" width="88" alt="Spectre"> | <img src="kit/products/ha-harbour/icon.svg" width="88" alt="HA-Harbour"> | <img src="kit/products/parkrun-pioneer/icon.svg" width="88" alt="Parkrun-Pioneer"> | <img src="kit/products/yorke/icon.svg" width="88" alt="Yorke"> | <img src="kit/products/acorn/icon.svg" width="88" alt="Acorn"> |
| Referee | Spectre | HA-Harbour | Parkrun-Pioneer | Yorke | Acorn |

1. **The yellow lid means a product.** Each product is one solid sky shape with the lit cube inside.
2. **The ASH cube on its own has no yellow lid.** It is Ash's signature, always in one colour.
3. **Below 48 px, use the plain cube** with no letters. The favicon files already do.
4. **Leave half a cube of clear space** all round.
5. **Don't** recolour the lid, tilt the mark or swap the solid shape for an outline.

### Five ways to use it

Mix them freely. Pick by where it's going.

| Version | Good for |
|---|---|
| Shape with cube (the default) | app icons, avatars, browser tabs, project pages |
| ASH cube alone, one colour | footers, about page, photo credits |
| Cube with new sides: letter left, symbol right | product sets and series |
| Cube plus symbol | README banners, page headers, slides |
| Shape with a yellow eye | loading, empty pages, good news, easter eggs |

### Which file

| For | File |
|---|---|
| Website | `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` |
| Installable web app | `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` |
| GitHub or social avatar | `icon-maskable-512.png`, safe inside a circle |
| On claret or dark | `mark-on-dark.svg` |
| On light, with no tile | `mark-one-colour.svg` |
| Logo with the name | `kit/naiklabs/logo-on-dark.svg`, `kit/naiklabs/logo-one-colour.svg` |

## Colour

The same colours on every product. None gets its own accent.

| Name | Hex | Use |
|---|---|---|
| Claret | `#6B1232` | website pages, app bars, main buttons and links on light |
| Claret card, line | `#7D1B40`, `#93385A` | cards and lines on claret |
| Sky | `#A9D8F0` | icon shapes; links and main buttons on claret |
| Quiet pink | `#E0BFCC`, `#A9B1BB` at night | taglines and quiet text on claret |
| Lamp | `#FFC83D` | the lit lid or eye, on claret or night, and nothing else |
| Field edge | `#8F7A82`, `#737C88` at night | borders of fields and checkboxes |
| Cloud | `#F3FAFD` | app pages, text on claret |
| Night, card, line | `#14161A`, `#1F2228`, `#323842` | dark mode |
| Warning | `#8A4600`, `#F0A35E` at night | |
| Error | `#B3261E`, `#FF9B94` at night | |

- **Colour means tap.** In the work area, claret is only for buttons, links and selected controls. On claret, sky is only for links, the main button, the current tab, focus rings and the mark. Headings, decorative icons and boxes stay neutral. Warnings, errors and chart data are exceptions. So is the claret backdrop.
- Links inside text are always underlined. Claret is too close to the text colour to stand out alone.
- Field and checkbox edges stand out at least 3:1 from what's behind them: `#8F7A82` by day, `#737C88` at night. Card edges can stay faint.
- One exception: in a dense grid of writing boxes, like Sharpener's week, edges can stay faint until someone points at or types in a box. Every box still needs a visible label or row and column headings.
- Websites go claret edge to edge. Apps people work in keep a claret bar and put the work on cloud, so long lists stay easy to read.
- At night, pages go near-black. Main buttons stay claret and links turn sky.
- Never set text in yellow, or in sky on cloud.

## Type

- **Familjen Grotesk:** bold and tight for names and headings, medium for everything you read.
- **Spline Sans Mono:** code, dates and labels.
- Four sizes, set in rem so they grow with the reader's settings: 14 px for small print, 16 px for text, 24 px for headings, and one big one per page. Nothing smaller, nothing in between.

Both are free under the SIL Open Font License, and the files are in [`assets/fonts`](../skills/naiklabs-brand/assets/fonts/).

## Shape, layout and motion

- Softly rounded: 8 px on buttons and fields, 12 px on cards and pictures.
- Balanced screens: enough to work with, never a wall. Space things in steps of 8 px.
- One main button per screen. Anything you tap is at least 44 px tall on a phone.
- One small touch of motion: the lid lights up, sky to yellow, when something opens, finishes or is hovered over. Nothing else bounces, slides or spins. If someone has asked for less motion, it is simply lit.

## How it works for people

For phone and web alike:

1. **Answer, next step, evidence**, in that order.
2. **One thing is biggest.** Units print smaller than their number.
3. **Say what's happening:** saving, saved, failed. Show a spinner or page outline after 1 second, and progress after 10.
4. **Undo beats "Are you sure?"** Ask first only if it can't be undone.
5. **Show less.** First few rows, then a button for the rest.
6. **Plain names.** "Weights", not "WeightTraining".
7. **Nothing by hover or colour alone.** Print the value.
8. **Design every state:** loading, empty, error, out of date, full.
9. **Errors help.** Never show one while someone is still typing. Put it beside the field, say how to fix it, keep what they typed, and clear it once it's right.
10. **Tell everyone.** Screen readers hear saving, saved and failed too (`role="status"`), without the focus moving.
11. **No tour.** Open on the real thing. Give one hint, where and when it's first needed.
12. **Easy sign-in.** People can paste passwords and codes, and password managers can fill them. Never ask for the same thing twice in a task.
13. **No drag-only.** Anything you can drag also works with taps.
14. **Earn the notification.** Ask only after someone does something that needs one. Say what they'll get, and make it as easy to stop.
15. **Say what AI did.** "AI read this total. Check it." beats an "AI" badge. Let people correct it. (Our judgement: the evidence is thin.)

- **Phone:** designed first. One column, clear of the notch and home bar, 3 to 5 main places in a bottom bar, and tables become lists.
- **Web:** two columns from 840 px, lines under 80 characters, and everything works from the keyboard.
- **Figures:** bars, not pies or dials. Say what's estimated, what's left out and the date of the newest data.
- **Check:** 320, 390, 768 and 1280 px, day and night, text at 200%, an accessibility scan, and every sentence with a figure against the data.

## Voice

Cheeky about the problem, kind to the person.

| | Say this | Not this |
|---|---|---|
| Headline | Where's the receipt? We've got it. | An intelligent household asset register. |
| Button | Add receipt | Submit |
| Nothing yet | Nothing filed yet. The drawer is still winning. | No data available. |
| Error | That photo didn't upload. Check your signal and try again. | Oops! Something went wrong. |

Short words, British spelling, thank people by name. One joke per screen at most, and none in errors, money, privacy or bad news: say what happened and what to do next.

## Pictures

Real screenshots with made-up data. A full-width picture can lead a website; no glass or glows. Never drawn mock-ups, and never real names, receipts, addresses or places from someone's life.

## Where it goes

- **NaikLabs products:** everything here, plus the "A NaikLabs project" footer.
- **Charity projects:** never. They stay completely separate.
- **Work and client projects:** no credit, unless Ash decides otherwise.
- **Products with their own identity** keep it.

---

A NaikLabs project · [naiklabs.dev](https://naiklabs.dev)
