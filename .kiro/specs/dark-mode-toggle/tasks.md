# Implementation Plan: Dark Mode Toggle

## Overview

Complete the dark mode toggle implementation across `index.html`, `style.css`, and `script.js`. The site already has the structural skeleton in place; these tasks make targeted, concrete code edits to satisfy every acceptance criterion.

## Tasks

- [x] 1. Update `index.html` — theme toggle button
  - [x] 1.1. Ensure the `<button id="theme-toggle">` inside `<nav id="navbar">` carries `aria-label="Toggle dark mode"` and has `🌙` as its initial text content
    _Requirements: 2.1, 2.2, 5.1_
  - [x] 1.2. Confirm the element is a native `<button>` (not a `<div>` or `<span>`) so keyboard focus and Enter/Space activation work without extra attributes
    _Requirements: 5.2_

- [x] 2. Update `style.css` — colour tokens and transitions
  - [x] 2.1. Add any missing light-theme tokens to `:root`; the block must define `--bg`, `--surface`, `--text`, `--muted`, `--accent`, `--accent2`, `--border`, `--radius`, and `--nav-h`
    _Requirements: 4.2_
  - [x] 2.2. Add any missing dark overrides to `[data-theme="dark"]`; the block must override `--bg`, `--surface`, `--text`, `--muted`, and `--border` with dark-palette values
    _Requirements: 4.1, 4.2_
  - [x] 2.3. Set `transition: background 0.3s, color 0.3s` on `body` so colour changes animate smoothly
    _Requirements: 3.1_
  - [x] 2.4. Replace any hardcoded colour values in the `#theme-toggle` rule with `var(--border)` and `var(--text)` respectively
    _Requirements: 4.2_

- [x] 3. Update `script.js` — `applyTheme` function
  - [x] 3.1. Retrieve `#theme-toggle` with `document.getElementById('theme-toggle')` at the top of the dark-mode block; add a null guard (`if (!toggle) return`) before any usage
    _Requirements: 2.1_
  - [x] 3.2. Implement `applyTheme(dark)`: set `document.documentElement.setAttribute('data-theme', dark ? 'dark' : 'light')`, update `toggle.textContent` to `'☀️'` when dark and `'🌙'` when light, and call `localStorage.setItem('theme', dark ? 'dark' : 'light')`
    _Requirements: 1.1, 2.2, 2.3_
  - [x] 3.3. Add initialisation immediately after `applyTheme` is defined: read `const saved = localStorage.getItem('theme')` and call `applyTheme(saved ? saved === 'dark' : window.matchMedia('(prefers-color-scheme: dark)').matches)`
    _Requirements: 1.2, 1.3_
  - [x] 3.4. Add click listener: `toggle.addEventListener('click', () => applyTheme(document.documentElement.getAttribute('data-theme') !== 'dark'))`
    _Requirements: 2.4_

- [x] 4. Wrap the dark-mode block in a `/* ── Dark / light mode toggle ─── */` section comment in `script.js` to match the existing comment convention
    _Requirements: 2.1_

## Notes

- All changes are confined to the three existing files — no new files, CDN links, or npm packages.
- The `applyTheme` function must be defined before the initialisation call; keep both in the same script block.
- If `localStorage` throws (e.g. private-browsing mode), the OS-preference fallback still applies and the toggle still works for the current session.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4"] },
    { "id": 2, "tasks": ["3.1", "3.2"] },
    { "id": 3, "tasks": ["3.3", "3.4"] },
    { "id": 4, "tasks": ["4"] }
  ]
}
```
