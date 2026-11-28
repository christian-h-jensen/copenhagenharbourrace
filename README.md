# copenhagenharbourrace.dk

Static site for Copenhagen Harbour Race, hosted on GitHub Pages. Plain HTML/CSS, with no build step. Instructions for AI coding agents are in [AGENTS.md](AGENTS.md).

```
index.html      picks /da/ or /en/ from the browser language (or the language last picked with the switch)
da/*.html       Danish pages
en/*.html       English pages (same file names as da/)
css/style.css   all styling
js/site.js      phone "More" sheet, race date and countdown, remembers the DA/EN choice, registers sw.js
js/handicap.js  handicap calculator on handicap.html, with the table of H-factors
sw.js           offline copy of the pages (network first, cache as fallback)
manifest.webmanifest  makes the site installable ("Add to Home Screen")
img/            map, photos, logos, app icons (icon.svg is the source)
.nojekyll       tells GitHub Pages not to run Jekyll
```

## Preview locally

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Editing

- Edit the text directly in `da/<page>.html` and the matching `en/<page>.html`.
- If you add or rename a page or image, update the `PRECACHE` list in `sw.js` and bump `VERSION`.
- The header, menu, bottom tab bar and footer are copied into all 18 pages. To change them, use find-and-replace across the `da/` and `en/` folders.

## Yearly update checklist

Use find-and-replace across all files:

- [ ] Race date: nothing to do. `js/site.js` fills in the Saturday of week 41 in every element marked `data-race-date` (header, front page, party button), moving on to next year the day after the race. The date written in the HTML is only seen without JavaScript. When adding the date to new text, wrap it in e.g. `<span data-race-date="{d}. {month} {year}">16. oktober 2027</span>`.
- [ ] Results link: `r=chr2026` → `r=chr<new year>`
- [ ] Front page (`index.html`): welcome text and programme
- [ ] Party page (`party.html`): Billetto link, menu, prices. The ticket deadline fills itself in (`data-ticket-deadline`, the Monday before the race).
- [ ] New course map? Replace `img/course-map.jpg` (and update `width`/`height` in `course.html` if the size changes)
