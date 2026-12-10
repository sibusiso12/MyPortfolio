# Tech Stack

**Type:** Static website — no build system, no package manager, no bundler.

| Layer      | Technology                              |
|------------|-----------------------------------------|
| Markup     | HTML5 (semantic elements)               |
| Styling    | Vanilla CSS with custom properties      |
| Behaviour  | Vanilla JavaScript (ES6+, no frameworks)|
| Persistence| `localStorage` (theme preference only)  |
| Browser APIs | `IntersectionObserver`, `matchMedia`, `addEventListener` |

No `node_modules`, `package.json`, or compilation step exists. Files are served directly by opening `index.html` in a browser or via any static file server.

## Common Commands

```powershell
# Open the site locally (no install needed)
start portfolio\index.html

# Or serve with Python's built-in server
python -m http.server 8080 --directory portfolio
```
