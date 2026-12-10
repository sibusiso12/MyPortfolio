# Design Document

## Overview

The dark mode toggle is a client-side feature implemented entirely in the three existing files (`index.html`, `style.css`, `script.js`). No new files, build steps, or dependencies are introduced.

The site already contains all structural pieces: the `#theme-toggle` button, `[data-theme="dark"]` CSS overrides, and the core `applyTheme` function. This design confirms those pieces are correct and complete, identifies any gaps, and specifies the exact implementation so tasks can close every requirement.

## Key Decisions

| Decision | Choice | Reason |
|---|---|---|
| Theme attribute target | `<html>` element (`document.documentElement`) | CSS custom-property cascade reaches every element including `<body>` and `<nav>` |
| Persistence storage | `localStorage` key `"theme"` | Already in use; avoids flash of wrong theme on reload |
| Fallback | `prefers-color-scheme` media query | Respects OS preference for first-time visitors |
| Icon representation | Unicode emoji (`🌙` / `☀️`) | No external asset dependency; visible in all modern browsers |
| Transition scope | `body` CSS transition on `background` and `color` | Covers text and background uniformly; cards/surfaces inherit via custom properties |

## Architecture

```mermaid
flowchart TD
    A[Page Load] --> B{localStorage\n'theme' set?}
    B -- yes --> C[Apply stored theme]
    B -- no --> D{OS prefers dark?}
    D -- yes --> E[Apply dark theme]
    D -- no --> F[Apply light theme]
    C & E & F --> G[Set data-theme on html]
    G --> H[Update toggle icon]
    G --> I[Write to localStorage]

    J[User clicks toggle] --> K{Current theme\nis dark?}
    K -- yes --> L[Switch to light]
    K -- no --> M[Switch to dark]
    L & M --> G
```

## Components and Interfaces

### HTML (`index.html`)

- `<button id="theme-toggle" aria-label="Toggle dark mode">🌙</button>` inside `<nav id="navbar">`.
- No other HTML changes are needed; all sections already use CSS custom properties via `var(--bg)`, `var(--text)`, etc.

### CSS (`style.css`)

**`:root` block** — light theme token set:
```
--bg, --surface, --text, --muted, --accent, --accent2, --border, --radius, --nav-h
```

**`[data-theme="dark"]` block** — dark overrides for the five colour tokens:
```
--bg, --surface, --text, --muted, --border
```
`--accent`, `--accent2`, `--radius`, and `--nav-h` are intentionally unchanged in dark mode.

**`body` transition** — `transition: background 0.3s, color 0.3s` ensures a smooth visual switch (Requirement 3.1).

**`#theme-toggle` styles** — border, padding, cursor, and hover state; no hardcoded colours (uses `var(--border)` and `var(--text)`).

### JavaScript (`script.js`)

```
applyTheme(dark: boolean) → void
  - Sets data-theme attribute on document.documentElement
  - Updates toggle.textContent to '☀️' (dark) or '🌙' (light)
  - Writes 'dark' or 'light' to localStorage key 'theme'

Initialisation (runs immediately on script parse):
  - Read localStorage.getItem('theme')
  - If set: call applyTheme(saved === 'dark')
  - Else: call applyTheme(window.matchMedia('(prefers-color-scheme: dark)').matches)

Event listener:
  - toggle.addEventListener('click', () =>
      applyTheme(document.documentElement.getAttribute('data-theme') !== 'dark'))
```

## Data Models

No server-side or structured data. The only persisted value is:

| Key | Storage | Values | Description |
|---|---|---|---|
| `theme` | `localStorage` | `"dark"` \| `"light"` | User's last explicit theme choice |

## Error Handling

- If `localStorage` is unavailable (private browsing in some browsers), `getItem` returns `null` and `setItem` throws silently — the OS preference fallback applies and the toggle still works for the session.
- If `#theme-toggle` is missing from the DOM, the script references a `null` element. A guard (`if (!toggle) return`) prevents a runtime error.

## Testing Strategy

This feature is UI rendering and state-toggle behaviour — correctness properties from property-based testing are not a natural fit. The appropriate strategy is:

- **Example tests (manual or automated with a browser tool):**
  - Toggle switches theme and icon correctly.
  - Reload preserves the last-set theme.
  - First visit with no stored preference uses the OS default.
  - Keyboard Tab reaches the button and Enter/Space activates it.
  - All colour values on cards, nav, form, and footer update when theme changes.
- **Accessibility check:** Run an automated accessibility audit (e.g., axe DevTools) to confirm `aria-label` is present and the button role is correct.

## Correctness Properties

### Property 1: Theme Toggle Idempotence

Applying `applyTheme(dark)` twice with the same boolean argument produces the same `data-theme` attribute value and `localStorage` entry as applying it once — the operation is idempotent.

**Validates: Requirements 2.4, 1.1**
