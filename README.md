# पचनदा · Pachnada region page

A single static page about the Pachnada region: the confluence of five rivers on the
Jalaun / Etawah / Auraiya border in Uttar Pradesh.

Plain HTML and CSS, one small inline script for the theme toggle. No framework,
no build step, no dependencies.

```
index.html      the page
styles.css      the design system, tokens inherited from Pachnada Poetry
assets/         brand logo
.nojekyll       so GitHub Pages serves the files as-is
```

## Editorial rule

Every factual claim on the page carries a numbered citation to a source listed in
स्रोत. Where a source is weak, the page says so out loud rather than hiding it:

- The Pachnada Wikipedia article has been tagged "needs additional citations"
  since September 2014 and carries a single reference.
- The sanctuary's 5,400 sq km area is uncited in its own article, so the page
  marks it an estimate.
- The 2011 census speaker counts for Braj and Bundeli are flagged, because both
  articles warn that speakers are often counted as Hindi.

Two claims were dropped during research because they could not be verified
against a source actually read: Kanauji's district coverage, and an Etawah
mother-tongue percentage. Nothing replaced them. A gap is better than a guess.

## Design

Direction comes from `pachnada-poetry/DESIGN.md`. The palette, type and rhythm are
inherited, not invented here: laid paper `#f7f1e4`, iron-gall ink `#211a12`,
madder `#8e2420`, aged gold, hairline tan. The masthead and footer stay dark in
both themes on purpose, reading as the spine of a printed anthology.

Design read: a regional essay for Hindi readers, in Pachnada Poetry's
printed-anthology language. Dials **ENERGY 2 / RHYTHM 3 / MOTION 1**.

Identity motif: the critical-edition margin. Every section carries a Devanagari
numeral in a left margin column, the way a printed Hindi edition numbers its parts.

Section composition follows what each section actually contains, rather than one
template repeated seven times:

| § | content | composition |
|---|---|---|
| १ | the opening | essay, lead set in the display face |
| २ | the five rivers | a numbered ribbon of names, diagram reclaiming the margin |
| ३ | seasons | a two-part split, because the content is a contrast |
| ४ | the fair | a dated record, because the content is dates |
| ५ | wildlife | a species register with status in the right column |
| ६ | the dialect boundary | two sides facing across a rule |
| ७ | sources | bibliography, hanging indent |

One accent only: madder. Gold is confined to the masthead so the body has a
single accent rather than two competing ones.

No drop cap: a floated `::first-letter` clips the shirorekha in Devanagari, so the
opening is marked by typeface and scale instead.

## Accessibility

Measured, not assumed. Every text pair meets WCAG AA in both themes: body 15.28:1
light and 14.29:1 dark, madder headings 7.70:1 and 6.00:1, muted 5.22:1 and
6.74:1. Gold (3.36:1) and the aged-gold accent (2.01:1) fail on paper and are
therefore restricted to rules, borders and list markers, never text.

Skip link first in tab order, visible focus ring on every control, 44px tap
targets, `scroll-margin-top` so an anchored heading never lands under the sticky
contents bar, and `prefers-reduced-motion` honoured.

## Local preview

```sh
python3 -m http.server 8777
```

Then open <http://127.0.0.1:8777/>.
