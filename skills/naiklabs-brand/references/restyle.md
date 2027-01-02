# Restyling an existing app

Change how it looks and reads, not how it works. Where the app breaks a rule in "How it works for people" that needs new behaviour or a new layout (undo, a bottom bar, tables as lists), list it for Ash in the pull request instead of slipping it in. Learned from restyling seven NaikLabs projects in December 2026.

## Before you touch anything

1. Work on a branch. Read the repo's `CLAUDE.md` and `AGENTS.md`.
2. Run the tests, build and lint and note the results. Failures that were already there aren't yours, but say so in the pull request.
3. Find every place that sets a colour or font: variables, hex codes, inline styles, emails, HTML strings in Workers, the web manifest, `theme-color`.
4. See if there's already an open pull request that touches the same screens. If a project has many in flight, leave it and tell Ash.

## The order that works

1. **Tokens.** Replace the values, keep the app's own variable names. Most of the app follows by itself.
2. **Split the accent.** Old apps often use one accent for links, borders and button backgrounds. At night links go sky but buttons stay claret, so give buttons their own `--action`, `--action-hover` and `--action-line`.
   Then take the accent off anything you can't tap: headings, decorative icons, boxes and the tagline.
3. **The bar.** If the header sits inside a narrow column, colour the full width without changing the layout:

   ```css
   header { border-image: conic-gradient(var(--bar) 0 0) fill 0 // 0 100vmax; }
   ```

4. **Fonts**, then sizes. Move everything to 14, 16, 24 and one big size, in rem; nothing goes under 14 px. The brand font at 700 is wider than most system fonts, so check buttons and tabs that were already tight.
5. **Icon and favicons.** Replace emoji logos.
6. **Copy.** `docs/JTBD.md` first, then everything that uses the tagline.
7. **Clear out** hover lifts, gradients, pill buttons, capitals on labels, and yellow donation buttons.

## Things that catch you out

- **Login gates** often block every public file except the favicon. Import the icon in the code so it's bundled. Don't loosen the gate for it.
- **Variables that were never defined**, such as `var(--warning, #ffc107)`, silently show the fallback colour. Define them for day and night.
- **`white` in the code** becomes unreadable when the colour behind it turns sky or pink at night.
- **Offline apps and strict Content-Security-Policies:** serve the fonts from the app, never Google Fonts.
- **Scripts that edit the HTML** may look for an exact line. Search the build scripts before changing markup.
- **Emails** can't use CSS variables. Put the hex codes inline, with Arial as the fallback font.
- **A screen meant to look like something else** (Spectre's dark window) stays as it is. Brand the settings, not the act.
- **Stored names stay:** don't rename browser storage keys, routes or Worker names while restyling.

## Screenshots

- Use a throwaway database and invented names. Check the picture itself for home towns, postcodes and email addresses.
- Take them after the last style change, not before.
- Save as WebP about 1400 px wide, with a plain description as the alt text.

## The pull request

Say what changed, the old and new tagline, how you checked it, what you couldn't check, and any failure that was there before.
