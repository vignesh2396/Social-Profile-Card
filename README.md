# Social Profile Card

A static single-page "social profile card" site. It shows a personal
profile (avatar, name and role) plus cards for the social links
(LinkedIn, YouTube, Instagram) and the Udemy courses, built with plain
HTML, CSS and JavaScript.

## Files

- `index.html` - page markup: header, social profile cards, Udemy courses and footer.
- `style.css` - page styling: dark theme, card grid, hover effects and responsive tweaks.
- `script.js` - small behaviour: sets the footer year to the current year.
- `images/` - avatar image used in the header.

## Tech stack

- HTML, CSS and JavaScript (vanilla)
- Bootstrap 5.3 (CSS and JS bundle)
- Font Awesome 6.5
- Google Fonts (Inter)

## How to run

The site is static, so no build step is required.

Option 1: open `index.html` directly in a browser.

Option 2: serve the folder with any static file server, for example:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

The page loads Bootstrap, Font Awesome and the Inter font from a
CDN, so an internet connection is needed unless those libraries are
vendored locally.
