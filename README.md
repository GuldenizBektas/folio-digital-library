# Folio — a reading library

A 3D reading-goal library, built from the Claude Design mockup in
`Digital library 3D mockups-project.zip` (Library.dc.html, "Catalogue card" variant).

## Run

    npm install
    npm run dev      # http://localhost:5173

## Structure

- `src/scene.js` — three.js hall: shelves, lights, light shafts, dust, camera, book animations
- `src/main.js` — page UI: goal intro, HUD, catalogue card, Open Library search
- `src/books.js` — Open Library lookup (title, author, pages, cover, genre guess)
- `src/styles/classical.css` — the Classical design system (copied from the export)
- `src/styles/app.css` — page styles

Data lives in the browser's localStorage (`folio-library-v1`).
