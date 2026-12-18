# Naik Labs

The hub for Naik Labs: the portfolio site (`index.html`), the deployment playbook (`DEPLOY.md`) and
the standards every Naik Labs project follows. `Naik Labs Site.html` is a bundled design export;
edit `index.html`, not the bundle.

## Rule: every project documents its job to be done

On every Naik Labs project and every repo, write down the **job to be done** (JTBD) as an executive
summary before writing the copy, and keep it current. It is the core of the marketing, not an
afterthought.

- **Every project:** `docs/JTBD.md` in the project's own repo (or the repo's existing docs
  location), from [`docs/templates/JTBD.md`](docs/templates/JTBD.md). Its executive summary and
  marketing kit are the single source for the README intro, the portfolio card, the project page,
  the OG description, the launch video's opening beat and the ad keywords.
- **Bigger projects:** also a working-backwards PR/FAQ, `docs/PRFAQ.md`, from
  [`docs/templates/PRFAQ.md`](docs/templates/PRFAQ.md). "Bigger" means any of: a multi-phase
  roadmap, users beyond the household, a public launch or monetisation, or roughly 5,000+ lines of
  code.
- **Each repo's `CLAUDE.md`** carries a short "Job to be done" section pointing at its JTBD, so work
  in that repo keeps it current.
- **This repo** keeps the registry, [`docs/jtbd/README.md`](docs/jtbd/README.md): one line per
  public project. It is a public repo, so list only projects that are already public (on the
  portfolio or in a public repo). Private projects keep their JTBD in their own repo.

When the job changes (who it's for, what it replaces, what it promises), update the JTBD first,
then the marketing kit, then every place the copy appears: the README, the portfolio card and
detail page in `index.html`, and the project page and OG tags.

## Writing JTBD and PR/FAQ

- The job statement is in the customer's words: "When …, I want to …, so I can …". No product
  names, features or technology in it.
- Ground every claim in the repo: what the code does today, not what the roadmap hopes. Mark
  roadmap items as planned.
- PR/FAQ customer quotes are illustrative composites; label them so. Never invent a quote from a
  real person other than Ash.
- Keep private data out: no personal health, location, financial or counterparty detail, even in a
  private repo's JTBD.

## Site conventions

See `DEPLOY.md` → "Design rules": system font stacks only, no webfonts, no external CSS,
self-contained single file. Preview with `python3 -m http.server 8765` (see `.claude/launch.json`).
