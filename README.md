# QuantumKoga Portfolio

A static HTML, CSS and JavaScript version of my personal portfolio.

## Run locally

No build step, package manager or framework is required. Open `index.html` in a browser, or start a small local server:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Structure

```text
.
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── images/
├── documents/
└── favicon.*
```

## Deployment

The site can be hosted directly with GitHub Pages. Set the Pages source to the branch and repository root. No build workflow is required.

All image and document paths are root-relative, matching the GitHub Pages deployment at `https://quantumkoga.github.io/`.
