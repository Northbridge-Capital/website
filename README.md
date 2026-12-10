# Northbridge Capital Website

Website for Northbridge Capital, built with [Eleventy](https://www.11ty.dev/) (a static site generator) and published on GitHub Pages.

Live site: https://northbridge-capital.com/

## For agents

- **Provides:** Northbridge Capital's public website (northbridge-capital.com): an Eleventy
  static site published to GitHub Pages on every push to `main`, including the `llms.txt` file
  for AI assistants.
- **Concepts:** pages and partials, the content files in `src/_data/`, sections, offers and
  cases, the numbered style files, the coming-soon page.
- **Entry points:** `src/_data/` (the content), `src/index.njk` (the home page),
  `eleventy.config.js` (the build) and the editing guide below.

## Setup

You need [Node.js](https://nodejs.org/) (version 20 or newer).

```bash
npm install     # once, to download Eleventy
npm start       # builds the site and opens a local preview that refreshes when you save
npm run build   # builds the finished site into _site/
```

## Agent skills

This repository is public, so it commits no agent skills: Northbridge's shared skills
(`northbridge-skills`) are private. Agents start from the For agents section above and
`CONTRIBUTING.md`.

## How it works

You edit the files in `src/`. A build step (`npm run build`) turns them into the finished site in `_site/`, and that is what gets published. The header, footer and the cards are written once and reused on every page.

## Project structure

```
src/
  index.njk                 the home page
  detail.njk                the one template for every inner page ("What we do" and "How we work")
  404.njk                   the "page not found" page
  llms.txt.njk, sitemap.njk, robots.njk   the files for AI assistants and search engines
  _data/                    the content: site.json, sections.json (section names and folders),
                            offers.json, cases.json, links.json (the inner pages are built from offers and cases in eleventy.config.js)
  _includes/
    layouts/base.njk        the shared page frame (head tags, skip link, scripts)
    partials/               header.njk and footer.njk
    icons/                  the four animated card icons and the footer's social logos
  css/                      the styles, split by purpose (see below)
  assets/                   fonts/, img/, media/ (the videos and their stills) and js/site.js, copied as they are
eleventy.config.js          build settings
.github/workflows/static.yml  builds and publishes the site when you push to main
```

### The styles (`src/css/`)

The numbered files are joined in order into one file, `/assets/css/styles.css`, so the order matters.
`00-fonts`, `01-base` (colours, spacing, layout grid, type, section tones), `02-buttons`, `03-header`, `04-hero`, `05-media` (photo and video placeholders), `06-offers` (flip cards and icons), `07-about`, `08-cases`, `09-contact` (form), `10-footer`, `11-pages` (inner pages), `12-motion` (all animations), `13-responsive` (small screens), `14-reduced-motion` (visitors who prefer less motion), `15-transitions` (the cross-fade between pages).

## Editing guide

- **Change text on a card or an inner page:** edit the JSON files in `src/_data/` (`offers.json` and `cases.json` hold each page's `desc`, `intro`, `detail` and three `points`; offers also have a card `back`, and cases have the `more` text for the card's glass panel and two glass `notes` shown over the feature video). The home page and the inner pages update together.
- **Add a "What we do" or "How we work" page:** add an entry to `src/_data/offers.json` or `cases.json` (the `slug` becomes the address). The page, its link, its "next" link and its place in the sitemap are created automatically. A new "What we do" entry also needs an icon name that matches a file in `src/_includes/icons/`.
- **Rename a section or change its folder:** edit `src/_data/sections.json`. The header, headings, breadcrumbs and page addresses follow. The keys (`what`, `who`, `how`) are also the `id` of each section on the home page, so keep them in step.
- **Change the header or footer:** edit `src/_includes/partials/`. It changes everywhere.
- **Footer links** (GitHub, PyPI, YouTube) are in `src/_data/links.json`; add or remove an entry there to change them. Their small logos are in `src/_includes/icons/social-*.svg`. The logos are the official brand marks (taken from the Simple Icons set); check each company's brand guidelines before launch.
- **The frame around "What we do"** is an illustration, not a border: topographic contour lines (`src/assets/img/contours.svg`, drawn from a made-up height map) curve in from two opposite corners behind the content (`.s-contour` in `01-base.css`). Add the class to another section to frame it the same way. The same section's heading types itself out with a blinking cursor when it scrolls into view (the `data-type` attribute, typed by `site.js`).
- **Overall size:** the whole page is drawn at 85% (`--scale` in `01-base.css`, applied with CSS `zoom` on the page). One number makes everything smaller or larger, type and spacing together; the hero height divides by it so the hero still fills the screen (WebKit, which every iPhone browser and Safari use, does not shrink screen-height units with the zoom, so a small script at the top of `<body>` in `base.njk` checks which kind of browser it is and adds `vh-unscaled` where the division must be skipped). Sizes that must hold in real screen pixels are divided by the scale too: the 2px keyboard focus ring (`01-base.css`) and the 44px touch targets of the header links (`13-responsive.css`). Widths in media queries stay in real screen pixels, so the layout behaves as if the window were wider than it is. Text on phones is scaled too; if it ever feels too small there, apply the scale only on larger screens.
- **Change colours, spacing or the corner radius:** edit the values at the top of `src/css/01-base.css`. Each section is one of five tones (`--tone-light`, `-dark`, `-grey`, `-night`, `-stone`).
- **How we work cards:** each card links to its page, and its glass panel opens upward on hover to show the `more` text (`08-cases.css`).
- **Page transitions:** moving between pages cross-fades, using the browser's own View Transitions feature (`15-transitions.css`, no script). Chrome, Edge and Safari 18.2+ do it; Firefox does not yet and simply loads the page. The header is deliberately not given its own transition name: it is absolutely positioned and scrolls away, so a named header would fly in from above when you navigate from far down the page.
- **Section drift:** the content of every section except "What we do" eases up about 70 px and fades in as the section scrolls in (`12-motion.css`, with `.arrived` added to the section by `site.js`). It is timed, not tied to the scroll wheel, so it stays smooth. It is off for visitors who prefer less motion.
- **The hero and "What we do":** the home hero is pinned (`position:sticky`) and fills the screen, and "What we do" slides up over it. The section's content also lifts as it arrives. This follows the scroll wheel (scroll-linked animation), so scrolling back up reverses it. It is the only section that does this. Firefox cannot do the scroll-linked lift yet and shows the content at once.
- **If the script fails:** the scroll-in effects hide content only while the page has the `.js` class (set in the page head). If `site.js` fails to load, throws an error, or has not finished within 4 seconds (it sets `window.siteReady` at its end), the head script removes the class again, so the whole page simply shows.
- **Home logo:** on the home page it glides back to the top instead of reloading the page (`site.js`).
- **Search and AI assistants:** every indexable page carries schema.org structured data (`partials/structured-data.njk`: the firm as an `Organization` that knows about the four offers, the website, and a breadcrumb on inner pages), built from the data files so it cannot drift from the text. The firm is deliberately not marked as a `FinancialService`, because it trades only its own capital. `sameAs` fills itself from `links.json` once the footer links have real addresses. `/llms.txt` is a plain summary for AI assistants, also generated from the data, and `/sitemap.xml` lists every page (inner pages need `addAllPagesToCollections` in `detail.njk`, or only the first would appear). The 404 page is marked `noindex` and has no structured data.
- **Cache:** the build adds a short fingerprint to the stylesheet, script and every video and poster address (the `media` filter), so browsers always fetch the newest copy, including after you replace a video file with the same name.
- **Videos** (all in `src/assets/media/`, silent loops, each with a `-poster.jpg` still):
  - `hero.mp4`: the home hero (29 s montage of hard cuts: a quick opening burst, then about 2 seconds a shot). It has the shared black-and-white grade with each clip's brightness matched, and no grain; the poster is its exact first frame. Stored as greyscale H.264 with light noise reduction (`hqdn3d=3:3:8:8,format=gray`, `-crf 30`, about 5 MB).
  - `hero-portrait.mp4`: the middle 608×1080 strip of the hero film, for phones (they only ever show that strip of it; same settings, `-crf 28`, about 2.6 MB). If you replace `hero.mp4`, cut this again from it. A small inline script right after the hero `<video>` in `index.njk` picks this file for tall, narrow screens (aspect ratio 5:8 or narrower) and `hero.mp4` for everything else; it is a script and not `<source media>` because WebKit ignores that attribute. It sets no video at all for visitors who prefer less motion, so they download none.
  - `cards/card1…card4.mp4`: the back of each "What we do" card, in the order of `src/_data/offers.json` (square). They start when the card is flipped.
  - `cards/card1…card4-wide.mp4`: the same four clips in widescreen, used as the page header of each "What we do" page on the `detail-pages` branch (unused on the single-page site) (`offers.json` names the clip with `video`). The three "How we work" cases have their own clips (named after the case, portrait for the card and `-wide` for the page header, set by `video` in `cases.json`); a case without a `video` shows a placeholder. The wide feature video lower down a page is `feature` in the same file (21:9, `cards/<name>.mp4`; without it there is a placeholder).
  - `who-we-are.mp4`: the wide feature video in "Who we are" (graded like the hero).
  How the clips were prepared (not in the repo): cut to length, cropped to the box (portrait for cards, 21:9 for feature videos, 16:9 for the rest), converted to black and white with `eq=gamma=1.05` and `curves=all='0/0 0.22/0.17 0.5/0.5 0.8/0.86 1/1'` in ffmpeg (the hero adds a gamma per source clip so they share one brightness), and encoded as H.264 (`-crf 26` to `32`, 24 fps, no audio). Clips meant to loop end in a one-second cross-fade back into their start.
  Only the hero loads straight away. The others load shortly before they are needed, and the hero and the "Who we are" video pause while off screen. Visitors who prefer less motion see the still posters.
- **Placeholders:** the other photos and videos are placeholders (`.slot`, `.slot-photo`, `.slot-video`; the label says what goes there). The card backs and inner pages hold a first draft of real copy to be checked for truth. Replace a slot with an `<img>` or a muted, looping `<video>` when the media is chosen.
- The contact form sends to Formspree (the address is in `src/_data/site.json`).
- The share image and icons are in `src/assets/img/`.
- The site targets current browsers (the last two years of Chrome, Edge, Firefox and Safari), so there are no fallbacks for older ones. The one exception is scroll-linked animation (the hero's parallax and the lift of "What we do"), which Firefox does not support yet: it simply does not move there.

## Deployment

Pushing to `main` runs `.github/workflows/static.yml`, which installs the dependencies, builds the site and publishes the `_site` folder to GitHub Pages. The first time, check in the repository's Settings → Pages that the source is set to **GitHub Actions**.

### Going back to the coming-soon page, and forward again

Two tags mark the two versions: `coming-soon` (the placeholder page) and `redesign-live` (the full site). A switch makes a new commit whose files are exactly those of a tag, so it works however the history looks, and nothing is lost:

```bash
git checkout main
git read-tree -u --reset coming-soon   # or redesign-live, to switch forward again
git commit -m "Back to the coming-soon page"
git push origin main
```

After a later change to the full site, move the tag to the new state (`git tag -f redesign-live`, then `git push -f origin redesign-live`) so that switching forward brings back the latest version.

### The team section

The team cards (names, roles, bios and portraits) are not on the site yet. They are kept on the `people-section` branch (draft pull request #5, with `src/_data/people.json`, the markup in `src/index.njk`, the styles and the card script). To bring them back, merge that branch or copy those pieces over.
