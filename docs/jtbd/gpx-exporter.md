# GPX Exporter — Job to be done

> **Executive summary.** Cyclists, runners and hikers plan and record routes in Strava, Komoot and
> Garmin, then need the plain GPX file to share the route or load it into another app or device.
> Those services bury the export several menus deep or put it behind a paid tier. GPX Exporter
> takes a route URL from any of them and hands back a downloadable GPX file. One URL in, one file
> out.

This JTBD lives in the hub because the `gpx-exporter` repo is empty; move it to that repo's
`docs/JTBD.md` once the source is committed there. Written from the portfolio description.

| | |
|---|---|
| **Status** | Shipped, live at gpxexporter.naiklabs.dev |
| **Last reviewed** | 2026-12-18 |
| **PR/FAQ** | Not needed: small project |

## The job

**When** I want to share a route or load it into another app or device, **I want to** get the
plain route file from the link I already have, **so I can** use my route anywhere without digging
through menus or paying for a premium tier.

## Who hires it

- **Primary:** cyclists, runners and hikers who plan in one app and ride, run or navigate with
  another (a bike computer, a watch, a mapping app).
- **Also:** anyone sent a route link by a friend or club who wants the file.
- **Not for:** bulk exports of a whole activity history.

## What they do today

| Today they… | Why it falls short |
|---|---|
| Hunt for the export in the app | Three menus deep, different in every app, and missing on mobile |
| Pay for the premium tier | A subscription for something that should be a download |
| Use browser extensions or scripts | Fiddly, and they break when the site changes |

## What "done" looks like

- **Functional:** paste a link, get a GPX file.
- **Emotional:** "That took ten seconds."
- **Signal:** links converted; repeat visitors.

## Marketing kit

| | |
|---|---|
| **Tagline** | One URL in, one GPX out |
| **One-liner** | Paste a Strava, Komoot or Garmin route link and download it as a plain GPX file. |
| **Elevator pitch** | Strava, Komoot and Garmin make it surprisingly hard to get a plain GPX file out. Paste the route's link into GPX Exporter and download the GPX: no menus, no premium tier, ready for any app or device. |
| **Problem line** | "Your route is right there. Why is the GPX three menus deep?" |
| **Search keywords** | Strava GPX download, Komoot GPX export, export route to GPX, download GPX from link |
