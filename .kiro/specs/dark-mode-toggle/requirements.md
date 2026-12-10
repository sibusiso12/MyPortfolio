# Requirements Document

## Introduction

The portfolio website for Sibusiso Maluleke ("C-BOO") needs a dark mode toggle that lets visitors switch between light and dark colour schemes. The site already contains a `#theme-toggle` button in the navbar, a `[data-theme="dark"]` CSS block with custom-property overrides, and partial JavaScript logic. This feature formalises and completes that implementation so the toggle is reliable, accessible, and persistent across page loads and browser sessions.

## Glossary

| Term | Definition |
|---|---|
| **Site** | The single-page portfolio at `portfolio/index.html` |
| **Theme Toggle** | The `<button id="theme-toggle">` element in the navbar |
| **Dark Theme** | The colour scheme applied when `data-theme="dark"` is set on `<html>` |
| **Light Theme** | The default colour scheme applied when `data-theme` is absent or set to `"light"` |
| **OS Preference** | The colour scheme preferred by the user's operating system, detected via `prefers-color-scheme` media query |
| **Stored Preference** | The theme value saved to `localStorage` under the key `"theme"` |
| **Active Theme** | The theme currently visible to the visitor |

## Requirements

### Requirement 1: Theme Persistence

**User Story:** As a returning visitor, I want my theme choice to be remembered so that I do not have to toggle every time I open the site.

#### Acceptance Criteria

1.1 WHEN the visitor toggles the theme, THE Site SHALL write the new theme value (`"dark"` or `"light"`) to `localStorage` under the key `"theme"`.

1.2 WHEN the page loads and a Stored Preference exists, THE Site SHALL apply the Stored Preference as the Active Theme before the first paint.

1.3 WHEN the page loads and no Stored Preference exists, THE Site SHALL apply the OS Preference as the Active Theme.

---

### Requirement 2: Toggle Button Behaviour

**User Story:** As a visitor, I want a clearly labelled toggle button in the navbar so I can switch themes at any time.

#### Acceptance Criteria

2.1 THE Site SHALL render the Theme Toggle button inside the navbar at all times.

2.2 WHEN the Active Theme is Light Theme, THE Site SHALL display a moon icon (`🌙`) on the Theme Toggle to indicate that clicking will switch to Dark Theme.

2.3 WHEN the Active Theme is Dark Theme, THE Site SHALL display a sun icon (`☀️`) on the Theme Toggle to indicate that clicking will switch to Light Theme.

2.4 WHEN the visitor clicks the Theme Toggle, THE Site SHALL switch the Active Theme to the opposite theme.

---

### Requirement 3: Visual Transition

**User Story:** As a visitor, I want the theme switch to feel smooth rather than jarring.

#### Acceptance Criteria

3.1 WHEN the Active Theme changes, THE Site SHALL transition the `background` and `color` properties over 0.3 seconds using CSS transitions on `body`.

---

### Requirement 4: Colour Scheme Coverage

**User Story:** As a visitor viewing the site in dark mode, I want all visible areas — nav, hero, cards, skills, form, and footer — to use the dark colour palette.

#### Acceptance Criteria

4.1 WHILE the Active Theme is Dark Theme, THE Site SHALL apply the dark-palette CSS custom properties (`--bg`, `--surface`, `--text`, `--muted`, `--border`) defined under `[data-theme="dark"]` to every section.

4.2 THE Site SHALL define all colour values exclusively as CSS custom properties on `:root` and `[data-theme="dark"]`; no colour values SHALL be hardcoded outside those two blocks.

---

### Requirement 5: Accessibility

**User Story:** As a keyboard or screen-reader user, I want the toggle button to be operable and descriptive so I know what it does.

#### Acceptance Criteria

5.1 THE Site SHALL provide an `aria-label` attribute on the Theme Toggle whose value describes the button's action (e.g., `"Toggle dark mode"`).

5.2 THE Theme Toggle SHALL be reachable and activatable via keyboard navigation.
