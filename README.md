# Larry-of-cosmotim.github.io

GitHub Pages **user site** for the `Larry-of-cosmotim` account. Served at
<https://larry-of-cosmotim.github.io/>.

## How it works

Plain static HTML — no Jekyll, no build step, no dependencies. Every page is a
self-contained file with inline CSS and JS. Push to the default branch and
GitHub Pages serves it directly, usually within a minute.

Because the repo is named `<user>.github.io`, Pages publishes from the default
branch root automatically; no workflow file and no Pages configuration are
required.

## Layout

```
index.html              landing page, links to each plan
travel/japan/index.html             Japan 2026 public trip outline and major to-do list
travel/louisiana/index.html         Dec 26–30, 2026 Hot Springs + Louisiana road trip outline
travel/louisiana/<town>/index.html  Town guides with dated events (generated)
travel/japan/tomorrow/index.html     Interactive, browser-local Tokyo day planner
travel/japan/tokyo-stay/index.html  General Tokyo neighborhood planning
travel/japan/karaoke/index.html     General karaoke research
```

Add a new page as `<topic>/index.html` so it gets a clean URL
(`/topic/`), then link it from `index.html`.

## Editing notes for agents

- Keep pages self-contained. No external CSS/JS/CDN references, no analytics,
  no third-party fonts — these pages should work offline when opened directly.
- Do not add trackers or anything that phones home. Interactive state (such as
  checklist checkboxes) stays in `localStorage` and is never uploaded.
- `index.html` carries `noindex, nofollow`. Keep that meta tag on any page you
  do not want surfaced in search results.
- **This site is public.** Anyone with the URL can read it, and GitHub Pages
  cannot be made private on a free plan. Do not commit addresses, booking or
  confirmation numbers, flight numbers, passport or payment details, phone
  numbers, or anything else that should not be world-readable. Keep content at
  the level of "which city on which day".
- The Japan dashboard originated in `~/projects/cosmotim.github.io/travel/japan/index.html`
  and was copied here. That professional site is a separate repo under a
  different GitHub account; changes made here do not propagate there, and the
  trip page was deliberately not added to that site's navigation.

## Publishing

```bash
cd ~/projects/larry-of-cosmotim.github.io
git add -A && git commit -m "Describe the change" && git push
```

Verify the result at the live URL rather than assuming the build succeeded.
