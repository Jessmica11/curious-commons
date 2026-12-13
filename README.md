# The Curiosity Commons

The companion site for [twitch.tv/curiosity_commons](https://www.twitch.tv/curiosity_commons), a Twitch documentary club. It's hosted on Netlify at curious-commons.netlify.app.

Plain HTML, CSS and JavaScript, with no framework and no build step. Upload a changed file to GitHub and Netlify publishes it.

## Pages

Each page is three files with the same name: the markup (`.html`, at the top level so addresses like `/screening.html` stay the same), its styles (`assets/css/`) and its behaviour (`assets/js/`).

```
index.html, screening.html, overlay.html, board.html   the pages
assets/css/      styles, one file per page plus commons.css
assets/js/       behaviour, one file per page plus commons.js
assets/images/   the portrait and the link-preview picture
assets/icons/    favicons and the home-screen icon
netlify/functions/   the server code (see below)
_redirects       sends the old image addresses to their new home in assets/
```

| Page | What it is |
| --- | --- |
| `index` | The Gallery Wall: Now on View, Opening Soon, Future exhibitions and From the Archive. |
| `screening` | A film's own page: the watch-party clock, where to watch, pinned links, notes, and the Host Desk (add `?host` to the address; it docks to the bottom of the window so the clock buttons and the pin form are always in reach). Film addresses use the title with dashes, e.g. `screening.html?show=fahrenheit-11-9`; older `%20` links still open the right film. On screening day the film goes on view by itself at 2:45 PM Eastern (change `DOORS` at the top of `assets/js/commons.js` to move it). |
| `overlay` | OBS Browser Source: the watch-party clock. Options are listed at the top of `overlay.html`. |
| `board` | OBS Browser Source: Where To Watch and the latest pinned links. Options are listed at the top of `board.html`. |

## Shared files

- `assets/css/commons.css`: the colours, fonts, cards, buttons, frames and checkout slip used on every page. Colours are named at the top (`--gold`, `--leather`, `--burgundy` and so on).
- `assets/css/modern.css`: the 2026 gallery refresh (slim gilt frames, wall labels, the Now on View feature, glass cards, motion). It loads last on the Gallery Wall and film pages and only restyles; delete its `<link>` line in `index.html` and `screening.html` to go back to the classic look. The OBS overlays do not use it.
- `assets/js/commons.js`: shared code. It reads the schedule from the Google Sheet, reads the live clock, film and pins from Netlify, and provides small helpers. Each page imports only the parts it uses, for example `import { $, el, S } from './commons.js';`. The Sheet ID and Twitch channel name are set at the top.

## Netlify functions (`netlify/functions/`)

- `live.mjs`: stores the watch-party clock, the film on view, pinned links, and the weeks the host has cancelled or moved to the archive early (Host Desk, under This week). The Host Desk changes them with the `HOST_PASSWORD` set in Netlify. It also answers the chat commands (`?say=clock`, `?say=now`).
- `film.js`: looks up a film's poster, description and where to watch on TMDB, plus its Rotten Tomatoes critics score and IMDb audience rating from OMDb. It needs `TMDB_TOKEN` and `OMDB_TOKEN` set in Netlify. Never put either key in the code: this repository is public.

To set a score by hand, add a column headed **Rotten Tomatoes** (or **RT score**) to the Sheet and type the number, e.g. `91`. A typed score wins over the looked-up one.

## Images and icons

In `assets/images/`: `profile.webp` (the portrait, with `profile.png` as the original) and `og-image.jpg` (the picture shown when the link is shared). In `assets/icons/`: `favicon.svg`, `favicon-32.png` and `apple-touch-icon.png`. `robots.txt` and `sitemap.xml` stay at the top level, where search engines look for them.

## Accessibility

Text meets WCAG AA contrast, every control is at least 44px tall, focus is always visible, and motion stops for anyone who has reduced motion turned on. Please keep it that way when changing colours or sizes.
