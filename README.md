# Around The Glass: Spirits Calendar and Distillery Map data

Data files behind two features on [aroundtheglass.com](https://www.aroundtheglass.com):

- [Spirits Calendar](https://www.aroundtheglass.com/spirits-calendar): `events.json`
- [World Distillery Map](https://www.aroundtheglass.com/distillery-map): `distilleries.json`
- Homepage teaser: reads `events.json`

The site loads these files through jsDelivr:

- `https://cdn.jsdelivr.net/gh/kaanbuyukkopru/atg-spirits-calendar@main/events.json`
- `https://cdn.jsdelivr.net/gh/kaanbuyukkopru/atg-spirits-calendar@main/distilleries.json`

Each Squarespace code block also carries its own copy of the data, so the page still works if this file cannot be reached.

## events.json

`{"updated": "YYYY-MM-DD", "events": [...]}`. Each event has `id`, `name`, `city`, `country`, `cats` (any of `whisky`, `gin`, `rum`, `agave`, `brandy`, `vodka`, `asian`, `cocktail`, `spirits`, `trade`, `day`; `rum` covers cachaça, `agave` tequila and mezcal, `brandy` cognac, armagnac, pisco and grappa, `asian` baijiu, shochu and awamori, and `spirits` a show for many spirits), `note` (130 characters at most) and one way of dating it:

- `start` and `end` (`YYYY-MM-DD`) when the organiser has confirmed the dates
- `tba`: `[month or null, "Usually ..."]` while dates are not announced
- `rule` for days that repeat every year: `{"t": "fixed", "m": 1, "d": 25}`, `{"t": "nth", "m": 5, "n": 3, "w": 6}` (third Saturday of May; `w` 0 = Sunday) or `{"t": "month", "m": 9}`

Optional: `venue`, `url` (official site only), `guide` (a page on aroundtheglass.com), `trade` (true for trade-only days), `label`.

## distilleries.json

`{"updated": "YYYY-MM-DD", "d": [...], "labels": [...]}`. Each distillery has `id`, `n` (name), `r` (region), `c` (country), `k` (style: `scotch`, `irish`, `japanese`, `american`, `world`, `gin`, `rum`, `agave`, `brandy`, `vodka`, `asian` or `other`), `y` (founded), `la`/`lo` (coordinates), `t` (short note), `b` (`new`, `revived` or null) and optional `w` (official website).

## Monthly update

A scheduled task runs on the 1st of each month: it checks organisers' announcements, fills in confirmed dates, moves past events to next year's edition when announced, keeps every link official, validates the JSON and commits here.

`squarespace/` holds the code blocks as installed on the site, for reference.
