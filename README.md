# signal-group-redirect

A tiny static page that redirects visitors to a Signal group invite link.

Hosted with GitHub Pages. Once Pages finishes building, the site URL will forward
anyone who opens it straight to the Signal group.

## How it works

`index.html` uses three layers of redirect so it works everywhere:

1. `<meta http-equiv="refresh">` — instant redirect in the browser.
2. `window.location.replace(...)` — JavaScript fallback that preserves the URL fragment.
3. A visible **Join the Signal group** button — manual fallback if both are blocked.

## Updating the target

Change the Signal URL in `index.html` (it appears in the `<meta>` tag, the
`<a href>`, and the `location.replace()` call), then commit and push.
