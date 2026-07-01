# 32bitcolor.github.io

Personal portfolio site for AJ Funk — served free by GitHub Pages at
**https://32bitcolor.github.io**.

Plain HTML + CSS, no build step. Edit and push; the live site updates in a minute or two.

## Files
- `index.html` — page content (hero, projects, about, contact)
- `style.css` — all styling (dark theme, edit the `:root` variables to recolor)
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Add a project
Copy one of the `<article class="card">` blocks in `index.html`, then change the
title, tag, description, and link.

## Preview locally
Just open `index.html` in a browser, or run a tiny server:

```
python -m http.server
```

Then visit http://localhost:8000
