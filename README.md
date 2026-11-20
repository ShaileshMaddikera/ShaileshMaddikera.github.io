# shaileshmaddikera.github.io

My personal site, live at **https://shaileshmaddikera.github.io**.

Hand-built: plain HTML, CSS and JavaScript, no frameworks and no build step. GitHub Pages serves this folder as-is.

- `index.html`: the page
- `assets/style.css`: design tokens (light and dark), layout and animations. The tokens at the top are the design system: two typefaces (Geist, Instrument Serif italic), seven type sizes (`--t-*`), one 4px-based spacing scale (`--s-*`), two corner radii (`--r-*`) and one accent colour (`--accent`, the intro's crimson). The whole site uses the intro's look: black, drifting smoke, cold silver light, scanlines (`--face`, `--edge`, `--halo`, `--scan`). Dark is the default; the light theme is the same design in negative. Use the tokens instead of raw values.
- `404.html`: the not-found page; it shares `assets/style.css`
- `assets/main.js`: the 3D title-card intro (the word "Shailesh" forged in one wave under one continuous camera move, then a glide into the hero), the hero smoke, scroll reveals and the ⌘K quick menu
- `?nointro` skips the intro (handy for screenshots). Links to a section, like `/#work`, skip it too.

Run it locally with `python3 -m http.server`, then open http://localhost:8000.
