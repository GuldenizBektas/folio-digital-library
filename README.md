<h1 align="center">Folio</h1>
<p align="center"><em>a reading library</em></p>

<p align="center">
  A 3D library you walk into in the browser. Set a reading goal, and Folio clears that many
  places on the shelf. Each book you read gets its own spine, with a real cover from Open Library.
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="Folio: a candlelit 3D library hall with the reading goal panel" width="100%">
</p>

<p align="center">
  <img alt="three.js" src="https://img.shields.io/badge/three.js-0.160-black?logo=three.js">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white">
  <img alt="No backend" src="https://img.shields.io/badge/backend-none-8a6d3b">
  <img alt="No API key" src="https://img.shields.io/badge/API%20key-not%20needed-2f6b4f">
</p>

---

## What it does

<p align="center">
  <img src="docs/demo.gif" alt="Pulling a book off the shelf, opening its catalogue card and filing it back" width="100%">
</p>

- **Reserve your shelf.** Tell Folio how many books you want to read this year (1–120).
  The camera flies down to your section and sets out blank, numbered volumes.
- **Pick a book off the shelf.** Click a volume and it slides out and opens as a
  library catalogue card: title, author, dates, pages read, status, genre, rating and a line you underlined.
- **Search real books.** Start typing a title and Folio looks it up on
  [Open Library](https://openlibrary.org). It works in any language, so *Kürk Mantolu Madonna*,
  *Il nome della rosa* and *Crime and Punishment* all come back with their covers.
- **Watch the shelf fill up.** Saved books become real spines in the colour of their cover,
  and the goal counter in the corner keeps score.
- **Look around.** Switch to wide view, drag to look across the hall, and flip between
  evening lamplight and daylight pouring through the windows.

- **English or Turkish.** Switch the whole interface with the EN / TR buttons in the bottom right.
  Folio starts in your browser's language and remembers your choice.

<table>
  <tr>
    <td width="50%"><img src="docs/shelf.jpg" alt="Your shelf with one book filed and eleven reserved places"></td>
    <td width="50%"><img src="docs/search.jpg" alt="Catalogue card searching Open Library"></td>
  </tr>
  <tr>
    <td align="center"><sub>Your shelf: one book filed, eleven to go</sub></td>
    <td align="center"><sub>The catalogue card, searching Open Library</sub></td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/wide.jpg" alt="Wide view of the hall in daylight with light shafts"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Wide view in daylight</sub></td>
  </tr>
</table>

## Run it locally

You need [Node.js](https://nodejs.org) 20 or newer.

```bash
npm install
npm run dev        # http://localhost:5173
```

To build for production:

```bash
npm run build      # outputs to dist/
npm run preview    # serves the build locally
```

Folio is a static site, so `dist/` can go on any static host (Vercel, Netlify, GitHub Pages).
Vercel recognises it as a Vite project with no extra settings.

## How it's built

| File | What's inside |
| --- | --- |
| `src/scene.js` | The three.js hall: shelves, wood and marble textures, lamps, light shafts, dust, camera moves and book animations |
| `src/main.js` | Everything on top of the scene: the goal intro, the HUD, the catalogue card and the search box |
| `src/books.js` | Open Library search, turning raw results into title, author, pages, cover and a genre guess |
| `src/i18n.js` | Interface text in English and Turkish, and the language switch behind the EN / TR buttons |
| `src/styles/classical.css` | The *Classical* design system (Cormorant Garamond + Lora) |
| `src/styles/app.css` | Page layout, panels and the catalogue card |

A few details:

- **The textures are drawn in code.** Wood grain, plaster, marble, spines and cover art are painted on
  canvases at load time, so the repo has no image assets beyond the screenshots.
- **Thousands of decorative books are cheap.** They use instanced meshes, so the hall stays smooth.
- **Spine colours come from the cover.** Folio averages each cover's colours to pick the spine colour.
- **Translated titles and readable author names.** Search prefers the edition in your browser's language,
  and when an author's name is in another script it picks the most common Latin spelling.

## Your data

There are no accounts and no server. Your goal and your books are saved in your browser's
`localStorage` (under `folio-library-v1`), so they stay on your device. Clearing site data
starts a fresh library, and a different browser or device starts with an empty shelf.

## Credits

- Book data and covers: [Open Library](https://openlibrary.org), a project of the Internet Archive.
  Free to use, no key required. Please use it kindly.
- Fonts: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) and
  [Lora](https://fonts.google.com/specimen/Lora) via Google Fonts.
- 3D: [three.js](https://threejs.org).
- Designed in Claude Design and built with Claude Code.

## License

[MIT](LICENSE). Use it, change it, build your own library. Just keep the copyright notice.
