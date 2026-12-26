# Cron Almanac

Turn a cron schedule into a printed-almanac year: every run marked on a calendar, in words, with the clashes called out.

**Live site:** https://vadym-rogynskyi.github.io/cron-almanac/

![Screenshot of Cron Almanac](cover.jpg)

## What it does

- Year calendar showing every day a job runs
- Plain-English translation and next ten runs
- Builder with tap-to-pick minutes, hours, days and months
- Compare two jobs and find overlaps
- Time zone aware preview

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
