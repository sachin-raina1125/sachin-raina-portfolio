# Architecture and design

## Application

- A single-page portfolio implemented with React and TypeScript, bundled by Vite.
- The application is a static frontend; managed configuration keeps the server and database disabled.
- The home page uses in-page section links. Resume, profile photo, and brand mark are static files in `client/public/`.
- The contact form uses a `mailto:` link to prepare an email draft in the visitor’s mail application; no form data is stored or sent by a backend.
- Styling is maintained in the shared `client/src/index.css` stylesheet, with responsive layouts for desktop, tablet, and mobile.

## Visual direction

Continue the existing technology-editorial design: a graphite/dark surface, cyan and lime accents, compact technical labels, code-inspired motifs, and strong typography. Use clear cards and restrained decoration to organize skills, engineering projects, achievements, and education. Keep the profile oriented toward engineering and technology, while showing digital marketing only as a supplementary resume-listed skill.
