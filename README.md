# Wellnaq website

A static (no build step) website: 4 pages, shared CSS/JS, no framework.

## Files
- `index.html`, `what-we-do.html`, `our-vision.html`, `contact.html` — the four pages
- `assets/css/style.css` — all styling (colors, type, layout are defined once at the top as CSS variables)
- `assets/js/main.js` — mobile nav, contact modal, phone animation, scroll reveals, form submission
- `assets/js/ecosystem.js` — draws the "wellness universe, connected" diagram
- `robots.txt`, `sitemap.xml` — SEO basics

## Before you go live
1. **Connect the contact form.** Every form on the site posts to `https://formspree.io/f/YOUR_FORM_ID`.
   Create a free account at formspree.io, create a form, and replace `YOUR_FORM_ID` in:
   - `index.html` (1 form)
   - `what-we-do.html` (1 form)
   - `our-vision.html` (1 form)
   - `contact.html` (2 forms)
   Set the Formspree recipient email in your Formspree dashboard — that address stays private; it's never in this code.

2. **Swap in real photography.** Every photo is a labelled placeholder — a soft green/white gradient card with a caption like `[PLACEHOLDER — TRAVELLER PRACTISING YOGA...]`. Search `class="ph"` in the HTML files to find each spot, and replace the `<div class="ph ...">` with an `<img>` tag once you have real photos, keeping the same aspect-ratio class (`tall`, `wide`, `classic`, `card`, `cinema`).

3. **Update the domain** in the `<link rel="canonical">` and `<meta property="og:*">` tags once you know your live URL.

## Local preview
No installation needed. Just open `index.html` in a browser, or, if you have Python installed, run:
```
python3 -m http.server 8000
```
and visit http://localhost:8000
