# Bestgate Engineering website: holiday version

The full website with the light/dark button and a holiday theme. Everything is plain files. There is no build step and nothing to install.

## What the holiday theme adds

- On Home, a Christmas tree with lights and presents replaces the gyroscope on the first slide, and Santa and eight reindeer fly around it. In `index.html`, search for `the holidays` to find each part.
- The two engineers and the blue gull on Home have Santa hats.
- A string of lights hangs across the top of all four pages: `.lights` in the styles and in the header.
- Three still pictures on Home are different: `home-gyroscope.webp` (now the tree), `home-engineers.webp` and `home-gulls.webp`.

To take the theme down, go back to the light and dark version. It is the same site without these parts.

## See it on your machine

Run this in the folder, then open http://localhost:8000:

```
python3 -m http.server
```

You can also open `index.html` directly, but some browsers, Safari among them, may not load the typeface that way.

## What is here

| File | What it is |
| --- | --- |
| `index.html`, `capabilities.html`, `company.html`, `careers.html` | The four pages. Each holds its own styles and script. |
| `404.html` | Shown for an address that doesn't exist. |
| `about-us.html`, `services.html`, `contact-us.html` | Forward the old site's addresses to the new pages. |
| `img/` | Still pictures for visitors who have motion turned off, and `share-*.jpg`, the picture a link shows when someone shares it. |
| `fonts/` | The Public Sans typeface (SIL Open Font License, see `fonts/OFL.txt`). |
| `CNAME`, `.nojekyll` | For GitHub Pages. `CNAME` ties the site to www.bestgateeng.com. Leave it out while you try the site at a github.io address, or GitHub sends visitors to www.bestgateeng.com. |

## Changing the text

- The words are in the HTML, right after `<body>`. Search for the sentence you want to change.
- The menu and the footer are repeated on all four pages, so change them on each one.
- The leadership bios are in the `<dialog>` in `company.html`.
- The `share-*.jpg` pictures show each page's headline. If a headline changes, that picture has to be made again.

## How the pages work

- `Field` draws the tiles with WebGL 2. The browser needs nothing else, and no other servers are contacted.
- `Page` handles scrolling, the menu and the slides, and tells `Field` which shape comes next.
- `Push` reads the mouse wheel and the trackpad, so that one flick moves one section, however hard it is. Phones, keys and the scrollbar don't need it.
- If WebGL 2 is missing or motion is turned off, the same pages show the still pictures instead.

## How light and dark work

- The button is the half-dark diamond in the menu. The choice is kept in the browser's local storage as `bestgate-look`, and a first visit starts in light mode.
- `<html class="night">` means dark. Page colors are CSS variables, with day values under `:root, .day` and night values under `.night`.
- The tiles take their colors from `hues()` and the light and the floor from `light()`, both in the shaders.
- The last script on each page runs the button and the wave that turns the tiles over.

## Before it goes live

- The still pictures have no dark version yet. For visitors with motion turned off, the page stays light and the button is hidden.
