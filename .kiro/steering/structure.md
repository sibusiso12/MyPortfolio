# Project Structure

```
MyProjects/
├── .kiro/
│   └── steering/          # Kiro AI steering documents
└── portfolio/             # Entire website lives here (flat, no subdirectories)
    ├── index.html         # Single HTML page; all sections are in this file
    ├── style.css          # All styles; uses CSS custom properties for theming
    └── script.js          # All JavaScript; no modules or external dependencies
```

## Conventions

- **Single-page layout.** All content (nav, hero, about, projects, skills, contact, footer) is in `index.html`. Do not split into multiple HTML files.
- **Flat asset structure.** CSS and JS live directly in `portfolio/`; no `src/`, `assets/`, or `dist/` subdirectories.
- **No external dependencies.** Do not introduce CDN links, npm packages, or frameworks. Keep everything in the three existing files.
- **CSS custom properties for theming.** All colours are defined as variables on `:root` and overridden under `[data-theme="dark"]`. Never hardcode colour values outside of these two blocks.
- **Section comments.** Both `style.css` and `script.js` use `/* ── Section name ─── */` comment banners to separate concerns. Follow this pattern when adding new sections.
- **Accessibility.** Interactive elements should carry appropriate `aria-label` attributes (see `#theme-toggle`).
