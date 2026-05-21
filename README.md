# DevBook

A personal cheat sheet hub covering the full MERN + Next.js stack. Built for quick revision before interviews — open it, pick a topic, start reading.

## Stack covered

- HTML
- CSS
- JavaScript
- Node.js
- MongoDB
- React
- Next.js

## Structure

```
devbook.html          ← main navigator (open this)
base-styles.html      ← CSS variable reference (not a page, just a guide)
html-cheatsheet.html
css-cheatsheet.html
js-cheatsheet.html
nodejs-cheatsheet.html
mongodb-cheatsheet.html
react-cheatsheet.html
nextjs-cheatsheet.html
```

## Running locally

No build step, no dependencies. Just open `devbook.html` in a browser.

> Note: some browsers block iframes for local `file://` URLs. If the cheat sheets don't load locally, serve with any static server:
> ```bash
> npx serve .
> # or
> python -m http.server 8080
> ```

## GitHub Pages setup

1. Push all files to a GitHub repo
2. Go to **Settings → Pages**
3. Set source to **Deploy from a branch → main → / (root)**
4. Visit the generated URL — set `devbook.html` as your homepage or bookmark it directly

## Adding a new sheet

1. Create the HTML file and add the base CSS variables from `base-styles.html` before its own styles
2. Add a nav button in `devbook.html`:
```html
<button class="nav-btn" data-file="yourfile.html" data-title="Your Title">
  <span class="icon">X</span> Your Title
</button>
```