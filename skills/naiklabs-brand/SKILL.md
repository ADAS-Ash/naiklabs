---
name: naiklabs-brand
description: Apply the NaikLabs look to a NaikLabs app, website, README or email - colours, fonts, icon, copy, day and night modes - or restyle one that already exists. Not for charity, work or client projects.
---

# NaikLabs brand

Use this to build a new NaikLabs project in the house style, or restyle an existing one. It carries everything needed: starter styles, fonts, finished marks and an icon maker. For choosing a name and adding the footer, topic and easter egg, use the `project-naming` skill.

**Check first that it's a NaikLabs project.** Charity projects never carry this look or a NaikLabs credit. Work and client projects don't either, unless Ash asks. Products with their own identity keep it.

## What's here

| File | Use |
|---|---|
| `assets/naiklabs.css` | Tokens and base styles, day and night. Copy it with `assets/fonts/` |
| `assets/starter.html` | A page using those styles, with the phone bottom bar (`.places`) and two columns (`.columns`) |
| `assets/fonts/` | Familjen Grotesk and Spline Sans Mono, with their licences |
| `assets/marks/` | Finished marks, for claret or dark backgrounds |
| `scripts/make_icons.py` | Turns one silhouette into every icon file |
| `references/restyle.md` | Read this before restyling an existing app |

The illustrated guidelines and full icon files are in the NaikLabs repo, under `brand/`.

## The rules

**Colour.** Claret `#6B1232`, sky `#A9D8F0`, cloud `#F3FAFD`, and lamp yellow `#FFC83D`. Night is `#14161A`, with `#1F2228` cards and `#323842` lines. Every product uses the same colours; none gets its own accent.

- **Colour means tap.** In the work area, claret is only for buttons, links and selected controls. On claret, sky is only for links, the main button, the current tab, focus rings and the mark. Headings, decorative icons and boxes stay neutral. Warnings, errors and chart data are exceptions. So is the claret backdrop.
- The tagline and quiet text on claret are quiet pink `#E0BFCC`; in the night bar they are grey `#A9B1BB`.
- Links inside text are always underlined. Claret is too close to the text colour to stand out alone.
- Field and checkbox edges stand out at least 3:1 from what's behind them: `#8F7A82` by day, `#737C88` at night. Card edges can stay faint.
- One exception: in a dense grid of writing boxes, like Sharpener's week, edges can stay faint until someone points at or types in a box. Every box still needs a visible label or row and column headings.
- Yellow is only ever the lit lid or eye, on claret or night. Never text, buttons, focus rings or badges.
- Never sky text on cloud.
- Websites are claret edge to edge. Apps people work in have a claret bar with the work on cloud.
- At night the page and bar go near-black. Main buttons stay claret with a `#93385A` line, links turn sky, and the main button in the bar is sky.

**Type.** Familjen Grotesk, 700 for names and headings (tight, about -0.03em to -0.045em), 500 for text. Spline Sans Mono for code, dates and labels. Text is 16 px, small print 14 px, headings 24 px, and one big size per page (34 px in the starter). Nothing smaller, nothing in between. Write them in rem.

**Shape and layout.** 8 px corners on buttons and fields, 12 px on cards. Space in steps of 8 px. Taps are at least 44 px tall on phones. One main button per screen.

**Motion.** One touch: the lid lights up, sky to yellow in 0.25 to 0.5 seconds, when something opens, finishes or is hovered over. Nothing else bounces, slides or lifts. With reduced motion it is simply lit.

**Voice.** Cheeky about the problem, kind to the person. Short words, British spelling.

| | Say | Not |
|---|---|---|
| Headline | Where's the receipt? We've got it. | An intelligent household asset register. |
| Button | Add receipt | Submit |
| Nothing yet | Nothing filed yet. The drawer is still winning. | No data available. |
| Error | That photo didn't upload. Check your signal and try again. | Oops! Something went wrong. |

One joke per screen at most. None in errors, money, privacy or bad news.

**Pictures.** Real screenshots with made-up data. Never drawn mock-ups, never real names, receipts, addresses or places from someone's life.

## How it works for people

For phone and web alike:

1. **Answer, next step, evidence**, in that order.
2. **One thing is biggest.** Units print smaller than their number.
3. **Four text sizes:** 14, 16, 24 and one big one, in rem.
4. **Say what's happening:** saving, saved, failed. Show a spinner
   or page outline after 1 second, and progress after 10.
5. **Undo beats "Are you sure?"** Ask first only if it can't be undone.
6. **Show less.** First few rows, then a button for the rest.
7. **Plain names.** "Weights", not "WeightTraining".
8. **Nothing by hover or colour alone.** Print the value.
9. **Design every state:** loading, empty, error, out of date, full.
10. **Errors help.** Never show one while someone is still typing. Put
    it beside the field, say how to fix it, keep what they typed, and
    clear it once it's right.
11. **Tell everyone.** Screen readers hear saving, saved and failed
    too (`role="status"`), without the focus moving.
12. **No tour.** Open on the real thing. Give one hint, where and when
    it's first needed.
13. **Easy sign-in.** People can paste passwords and codes, and password
    managers can fill them. Never ask for the same thing twice in a task.
14. **No drag-only.** Anything you can drag also works with taps.
15. **Earn the notification.** Ask only after someone does something
    that needs one. Say what they'll get, and make it as easy to stop.
16. **Say what AI did.** "AI read this total. Check it." beats an "AI"
    badge. Let people correct it. (Our judgement: the evidence is thin.)

**Phone:** design first, one column, clear of the notch and home bar.
Put 3 to 5 main places in a bottom bar. Tables become lists.
**Web:** two columns from 840 px. Lines under 80 characters.
Everything works from the keyboard.
**Figures:** bars, not pies or dials. Say what's estimated, what's
left out and the date of the newest data.
**Pictures:** a full-width picture can lead a website. No glass or glows.
**Check:** 320, 390, 768 and 1280 px, day and night, text at 200%,
an axe scan, and every sentence with a figure against the data.

## The mark

- Every product is one solid sky shape with the ASH cube inside, its lid lit yellow. **The yellow lid means a product.**
- The ASH cube on its own is Ash's signature. It is always one colour and never has a yellow lid.
- Below 48 px use the plain cube with no letters. The favicon files already do.
- Keep it upright, keep the shape solid, and leave half a cube of clear space all round.
- On light backgrounds without a claret tile, use `mark-one-colour.svg`.

### Make a new icon

1. Suggest two or three silhouettes that show what the project does and aren't already in `assets/marks/`. Let Ash pick.
2. Draw the pick as one solid path in a 64 x 64 box, filling most of it.
3. Run the script. `--cx` and `--cy` set the middle of the cube; keep solid sky all round it.

   ```bash
   python3 scripts/make_icons.py --name Trodden --cx 32 --cy 26.5 --out public \
     --path "M32 62 L14.5 42 A23.5 23.5 0 1 1 49.5 42 Z"
   ```

4. Look at `icon-512.png`, `favicon-32.png` and `favicon-16.png` before showing Ash.

It writes `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` (also right for round avatars), `mark-on-dark.svg` and `mark-one-colour.svg`. It needs `rsvg-convert` (`brew install librsvg`) or `cairosvg`.

## Start a new project

1. Copy `assets/naiklabs.css` and `assets/fonts/` in. Style with the tokens that say what a colour does (`--page`, `--card`, `--action`, `--link`), not the palette names. In React, Next.js or Tailwind, copy the token blocks into the global stylesheet and keep the framework's own components.
2. Make the icon and add the favicon links from `assets/starter.html`.
3. Put the tagline in `docs/JTBD.md` first, then use it in the bar, README, page description and app manifest.
4. README: the icon at 96 px above the title, the tagline in bold below it, and the NaikLabs footer last.

## Before you call it done

Open the real thing with made-up data at 320, 390, 768 and 1280 px, by day and by night, and again with text at 200%. Include pop-ups and the loading, empty, error, out of date and full states. Check that:

- nothing scrolls sideways or spills out of its box, and button labels stay on one line
- every button is readable at night, including any with `white` written straight into the code
- nothing is claret in the work area, or sky on claret, unless it can be tapped (or is the mark)
- old accent colours are gone: search for hex codes, not just variable names
- an axe scan finds nothing, and everything works from the keyboard
- every sentence with a figure matches the data
- field edges reach 3:1, and errors and saved messages are read out by a screen reader
- keyboard focus is visible, and the tests, build and lint give the same results as before, or better
- the icon loads when signed out

Send the work as a pull request. Merging, deploying and changing naiklabs.dev are Ash's call.
