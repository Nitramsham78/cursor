# Nimbus landing page

A single-page marketing site built with plain HTML, CSS, and JavaScript. There is
no build step, bundler, or dependency to install.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Page markup: header, hero, features, steps, pricing, CTA, footer |
| `styles.css` | All styling, including the responsive and reduced-motion rules |
| `main.js` | Mobile nav toggle, sticky-header state, scroll reveals, email form validation |

## Running it

Open `index.html` directly in a browser, or serve the folder to get a local URL:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Customizing

- Product name, copy, and links live in `index.html`.
- Colors, spacing, and radii are defined as custom properties in the `:root` block
  of `styles.css`.
- The signup form is client-side only; point it at a real endpoint by replacing the
  submit handler in `main.js`.
