# पचनदा · Pachnada region site

A small, static, source-cited page about the Pachnada (Panchnad) confluence in
Uttar Pradesh: the five rivers, the Kartik Purnima fair, the wildlife of the
Chambal valley, and the dialect boundary the site sits on.

## Why it is built this way

Plain HTML and CSS. No framework, no build step, no JavaScript. It is three
files plus an image, so it can be hosted anywhere static and will still work
unchanged in ten years.

## Editorial rule

Every factual claim on the page carries a numbered citation to a named source,
and the source list says exactly which claim each source supports. Where a
source is weak, the page says so in the text rather than hiding it:

- The English Wikipedia article on Pachnada is flagged as needing more
  citations (since September 2014) and carries a single reference. The page
  states this openly.
- The 5,400 sq km figure for the National Chambal Sanctuary is uncited in its
  own article, and the page marks it as an estimate.
- Braj and Bundeli speaker counts come from the 2011 census, which conflates
  some speakers with Hindi. The page carries that caveat.

Claims that could not be verified against a primary source were dropped rather
than softened. Two were removed during writing for exactly this reason: the
district coverage of Kanauji, and an Etawah mother-tongue percentage.

## Files

```
index.html        the page
styles.css        all styling
assets/logo.jpeg  brand mark
.nojekyll         tells GitHub Pages to serve the files as-is
```

## Local preview

```bash
python3 -m http.server 8777
# http://127.0.0.1:8777/
```

## Deploying

Static hosting, no configuration needed.

**GitHub Pages:** push to a repo, then Settings > Pages > Source: deploy from
branch, `main` / root.

**Vercel:** import the repo, framework preset "Other", no build command,
output directory `.`

## Sources

Listed in full, with per-claim attribution, in the page's own स्रोत section.
Wikipedia text is CC BY-SA 4.0.
