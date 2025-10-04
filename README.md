# Home Design — Frontend Demo

A small static frontend project showcasing a simple "home design" landing page built with HTML, CSS and JavaScript.

## What this is

This repository contains a single-page static demo that demonstrates a layout and simple interactions for a home design / decor presentation. It's intended as a lightweight example you can open locally or extend.

## Files in this project

- `homedesign.html` — Main HTML page (entry point).
- `homedesign.css` — Styles for the page.
- `homedesign.js` — Any page behavior / interactivity.
- `bg.jpg`, `OIP.jpg` — Images used by the page (background/illustrations).

## Quick preview

Open `homedesign.html` in a modern browser (Chrome, Edge, Firefox) to view the page. For best results, open from a local web server (see below).

## How to run locally

Option 1 — Open directly
- Double-click `homedesign.html` or open it in your browser. This works for purely static content but may restrict some JS features that require a server.

Option 2 — Serve with Python (recommended)
- If you have Python installed, run this in PowerShell from the project directory:

```powershell
python -m http.server 8000
# then open http://localhost:8000/homedesign.html in your browser
```

Option 3 — Use VS Code Live Server
- Install the Live Server extension in VS Code and click "Go Live" while `homedesign.html` is open.

## Development notes

- Files are static — no build step required.
- If you add new images, reference them with relative paths in the HTML/CSS.
- Use the browser developer tools to debug layout and scripts.

## Contributing

Small improvements and fixes are welcome. If you share changes, include what you changed and why.

## License

This project has no explicit license. If you want to reuse or share it publicly, consider adding a license file (e.g., MIT).

---

If you'd like, I can also:
- Add a small favicon and meta tags to `homedesign.html`.
- Create a polished README screenshot image and include it inline.
- Add a minimal `package.json` and a tiny dev server script.

Tell me which of those you'd like next.