# SciPy Hypothesis Testing Live Lab

This package contains the deployable assets for the course page:

- Course: `Data Science for Decision Making`
- Instructor: `Prof. Udit Bhatia`
- Institution: `Indian Institute of Technology Gandhinagar`

## Package contents

- `index.html`
  - Main web page for the live lab.
- `iitgn_logo.png`
  - Logo used in the page header.
- `README.md`
  - Deployment notes for web staff.

## What this page does

This is a static web page that:

- generates fresh sample data in the browser
- runs real Python with SciPy in the browser using Pyodide
- updates the plots, code, inference, and teaching narrative live

No server-side Python is required.

## Deployment type

This package is intended for standard static website deployment.

The page depends on the public Pyodide CDN at:

- `https://cdn.jsdelivr.net/pyodide/v0.29.3/full/pyodide.js`

Pyodide then loads its related runtime files and Python packages from the same CDN.

## Required conditions

For the page to work correctly:

- serve the files over `https://` or `http://`
- do not open the page via `file://`
- keep `index.html` and `iitgn_logo.png` in the same directory
- allow browser access to `cdn.jsdelivr.net`
- use a modern browser with JavaScript and WebAssembly enabled

## Recommended deployment structure

```text
scipy-hypothesis-testing-live-lab/
  index.html
  iitgn_logo.png
  README.md
```

## Basic deployment steps

1. Upload `index.html` and `iitgn_logo.png` to the same web directory.
2. Publish the page through the institution website as a normal static page.
3. Open the deployed URL in a browser.
4. Wait for the status panel to change from loading to ready.
5. Click `Generate new sample` and confirm that the plots and output update.

## Dependencies

This package has:

- no Node.js dependency
- no backend dependency
- no database dependency
- one external browser dependency: Pyodide from jsDelivr

## If your site uses a firewall or CSP

If the website uses strict network rules or Content Security Policy, the deployed page must be allowed to fetch Pyodide assets from:

- `https://cdn.jsdelivr.net`

If requests to that CDN are blocked, the page will load but the Python engine will not initialize.

## Local smoke test before publishing

From the package folder, a quick test can be done with:

```bash
python3 -m http.server 8000
```

Then open:

- `http://localhost:8000`

Expected behavior:

- the IITGN logo appears in the header
- the status box first shows loading
- after a short delay it shows that Pyodide and SciPy are ready
- clicking the buttons updates the sample, plot, code, and interpretation

## Troubleshooting

If the page opens but does not run:

- check browser console errors
- confirm internet access from the browser
- confirm that `cdn.jsdelivr.net` is not blocked
- confirm the page is served over `http` or `https`
- confirm `iitgn_logo.png` is in the same folder as `index.html`

If the page branding appears but the Python engine never becomes ready, the problem is almost certainly the external Pyodide dependency being blocked or filtered.

## Optional future hardening

If you need a fully self-contained institutional deployment with no public CDN dependency, the page can be repackaged later with a locally hosted Pyodide distribution. That is not included in this zip.
