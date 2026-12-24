# 32bitcolor.github.io

Personal portfolio site for AJ Funk — served free by GitHub Pages at
**https://32bitcolor.github.io**.

Plain HTML + CSS, no build step. Edit and push; the live site updates in a minute or two.

## Files
- `index.html` — page content (hero, selected work, about, contact)
- `style.css` — all styling (dark theme, edit the `:root` variables to recolor)
- `img/` — project screenshots (WebP, ~1200px wide) + `og.jpg` social preview
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Add a project
- Copy an `<article class="feature">` block under **Selected work** (alternate with
  `feature feature-flip` to swap sides), drop a screenshot in `img/`
  (`cwebp -q 80 shot.png -o img/name.webp`), and update the title, chips,
  description and links.

## Preview locally
Just open `index.html` in a browser, or run a tiny server:

```
python -m http.server
```

Then visit http://localhost:8000
