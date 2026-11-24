# MoSk project page

Source of the project page for **MoSk: A Unified Motion-Skeleton Foundation Model for Human Motion Understanding and Generation**
(Yun Chen, Munchurl Kim, Jeonghyeok Do; KAIST; arXiv preprint, 2026).

- Live page: https://kaist-viclab.github.io/MoSk_site/
- Code repository: https://github.com/KAIST-VICLab/MoSk

The page is plain HTML, CSS and JavaScript with no build step and no dependencies other than Google Fonts.
GitHub Pages serves it from the repository root (`.nojekyll` turns off Jekyll processing).

## Preview locally

Serve the folder over HTTP rather than opening `index.html` from disk, so that every path resolves as it does on GitHub Pages:

```bash
cd MoSk_site
python3 -m http.server 8000
# then open localhost:8000 in a browser
```

## Layout

```
index.html                the page (results first: motivation figure and training corpus, paper figures,
                          quantitative results, then a compact method overview)
static/css/family.css     styles shared with the other KAIST-VICLab family pages (the same file on every page)
static/js/family.js       scripts shared with those pages: navigation, abstract toggle, pending links, BibTeX copy,
                          image lightbox, tabs, table scroll cues
static/css/style.css      MoSk brand colours (top of the file), the headline layout, the figure strip and the table variants
static/js/main.js         paper-figure carousel (thumbnail strip with previous / next), strip edge fades, thumbnail loading,
                          links into tabbed content
static/images/            figures (web sizes + *_full.jpg for the lightbox, *_thumb.jpg for the strip), og.jpg (social preview)
                          and the logo files
```

## Logo

The MoSk logo is included: `static/images/logo.svg` is the hero lockup (the figure, half motion body and half skeleton,
next to the "MoSk" wordmark), `icon.svg` is the mark used in the navigation bar and the footer, and `favicon-32.png`,
`favicon-64.png` and `apple-touch-icon.png` are the browser and home-screen icons made from the same mark. The page
title and headings use Outfit (loaded from Google Fonts). The title takes the logo's two colours, orange `#E8641B` for
"Motion" and blue `#3A6FD0` for "Skeleton"; the page accent is the pink of the paper's figures (`#FF428E`).

## Links

- Paper: not linked yet. The Paper button and the navigation bar's Paper link carry a `data-soon` attribute: they are
  shown as pending (with a "soon" badge) and do not navigate, with or without JavaScript. To publish the link, put the
  PDF at `static/paper/MoSk.pdf`, set it as their `href` and remove `data-soon` in `index.html`.
- arXiv: https://arxiv.org/abs/XXXX.XXXXX (hero button, footer and BibTeX). A link whose arXiv ID is not assigned yet is shown as
  pending in the same way as a `data-soon` link, and becomes a normal link once the ID is filled in.
- Code: https://github.com/KAIST-VICLab/MoSk
