# xoxo121.github.io

Personal academic website of Rahul Vimalkanth — [https://xoxo121.github.io/](https://xoxo121.github.io/)

## Structure

```
index.html            page content (bio, news, research, experience)
stylesheet.css        base typography and link colors
css/home.css          layout, theming, badges, news, footer
images/headshots/     profile photo
images/research/      paper thumbnails
images/experience/    organization logos
images/favicon/       favicons
```

## Editing

- **Adding a paper:** copy one of the `<article class="paper-entry">` blocks inside `<div id="research-list">` in `index.html`, then drop a thumbnail into `images/research/`. Use `.paper-figure-btn--bleed` for edge-to-edge renders and `.paper-figure-btn` for white-background figures/diagrams. Venue badges are the `.badge-*` classes in `css/home.css`; add a new one there if your venue isn't covered.
- **Adding news:** add a `<div class="news-item">` at the top of `.news-list` with a `<time class="news-date" datetime="YYYY-MM">`.
- **Adding experience:** copy an `<article class="exp-entry">` block from the Experience section. Logos live in `images/experience/` and sit inside `.logo-frame` (padded white plate for transparent/light-ground marks) or `.logo-frame.logo-frame--bleed` (edge-to-edge square icons).

## Credits

Template adapted from [Chris Agia](https://github.com/agiachris/agiachris.github.io), which builds on [Jon Barron](https://github.com/jonbarron/jonbarron_website).
