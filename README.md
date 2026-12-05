# International Tax World – website

Static one-page website (HTML + CSS + JavaScript, no build step, no dependencies).

## Run it
- Open `index.html` in a browser, or in Cursor run `npx serve .` (or the Live Server extension).

## Files
- `index.html` – all page content (nav, hero, logos, figures, About, testimonials, services, FAQ, contact footer)
- `styles.css` – all styling. Colors are CSS variables at the top (`:root`): `--bg` petrol `#1F4E5F`, `--ink` warm white `#e7e0d0`. Sage sections use `#e6e5dc`.
- `script.js` – logo and testimonial scrolling, FAQ accordion, English/Deutsch switch
- `assets/` – logos (white PNGs, transparent), hero portrait, testimonial avatars

## Fonts
Cormorant Garamond Bold (headings) and Lato (body, 600 for small labels), loaded from Google Fonts in `index.html`.

## Language switch (English / Deutsch)
The English text lives in `index.html`. The German text is the `DE` dictionary in `script.js`: each English sentence is a key, the German sentence is its value. If you change an English text in `index.html`, change the matching key in `script.js` too, otherwise that text stays English in German mode.

## Before going live
- The testimonials (quotes, "Client name", portraits) are placeholders. Replace them with real client feedback and photos, or remove the section.
- Check the figures (20+ years, 98%, 3.2x, 4.8/5) and the hero rating line "Trusted by 80+ teams".
- Top menu links "Case studies" and the hero button "Book a strategy call" have no target yet (`href="#"`).
- Have a native speaker proofread the German text.
