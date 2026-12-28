# Portfolio v2 (cinematic rebuild)

A second, separate version of Mohamed's portfolio, built in the style of the reference site he sent
(dark grid background, orange accents, oversized type, scroll reveals, capsule nav).
It does **not** touch the live site at https://mohamednady235.github.io/.

## What is in here

| File | What it is |
| --- | --- |
| `index.html` | English page |
| `ar/index.html` | Arabic page (RTL) |
| `styles.css` | All styling, shared by both pages |
| `script.js` | Intro, rotating role line, scroll reveals, custom cursor, mobile menu |
| `portrait-new.jpg` / `.webp` | The hero photo |

Every number, project, certificate, date and job title on the page is copied from the current live site
and the CV. Nothing is invented: no clients, no years of experience, no template copy.

## Swapping the hero photo

The hero portrait lives in one place: the `<picture>` block inside `.portrait-frame` in `index.html`
and `ar/index.html`.

1. Drop the new file next to `index.html` (say `portrait-2027.jpg`) and point the `<source>` and `<img>`
   tags at it. Keep both pages in sync.
2. Framing is done with CSS, not by editing the picture: `.portrait-frame img` in `styles.css` uses
   `object-position` and `transform: scale()` / `transform-origin` to pick the crop. Adjust those two
   values for a new photo (a face around 50-60% across and 15-25% down works with the current values).

## Removing the photo entirely

Add `class="no-photo"` to the `<body>` tag of the page. The photo is hidden and a gradient `MN`
monogram card takes its place; nothing else moves.

## Notes

- The page carries `<meta name="robots" content="noindex">` on purpose: this is a preview version and
  should not compete with the live site in search results. Remove that line when it goes live.
- Fonts come from Google Fonts (Space Grotesk, Inter, JetBrains Mono, IBM Plex Sans Arabic).
