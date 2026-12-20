# Flipbook: From Locker-Room Isolation to Midfield Brotherhood

Static, self hosted flipbook (no third party service). Page turns use StPageFlip (page-flip, MIT licence, see vendor/page-flip-LICENSE.txt).

Preview locally:

    git clone https://github.com/Emmanuel-Okpiaifo/midfield-brotherhood
    cd midfield-brotherhood
    python3 -m http.server 8080
    # open http://localhost:8080

Live on GitHub Pages: https://emmanuel-okpiaifo.github.io/midfield-brotherhood/

The full study can be downloaded as a PDF from the flipbook page.

Page images: pages/w828, pages/w1240 and pages/w1654 hold WebP versions of each page. The viewer picks the size that matches the screen and loads pages near the current one only. pages/p-NN.jpg are JPG fallbacks.

Device support: works on iPhone and iPad (Safari and every iOS browser), Android phones and tablets, and desktop Chrome, Edge, Firefox and Safari. Narrow portrait screens show one page at a time. If the page flip script fails to load, the viewer falls back to a plain scrollable list of pages.

To refresh after a new PDF: render pages at 200 dpi (pdftoppm -r 200 -png NEW.pdf /tmp/p), save WebP copies at 828, 1240 and 1654 px wide into the three folders, render the JPG fallbacks with
    pdftoppm -r 150 -jpeg -jpegopt quality=82,progressive=y NEW.pdf pages/p
and replace the PDF file (keep the same name, or update the link in index.html and the page count N).

## Music, sound and reading experience

Welcome choice: on each new visit a full screen welcome offers "Read with music" (recommended, best with headphones) or "Read in silence". The choice is saved in the browser (localStorage) and the music can be switched on or off at any time from the music player in the bottom right corner (bottom centre on phones).

Background music plays the artists' official uploads through the YouTube IFrame Player API (youtube-nocookie.com). No audio is downloaded or hosted in this repository. The player is modelled on the one on Take Over My Legs: a pill with a round play and pause button, a "Now playing" label with the song name and a small equaliser, plus a video card (200 by 113 pixels) with mute and next buttons. Tapping the song name shows or hides the card, and the card tucks itself away after the first few page turns while the music keeps playing, as it does on Take Over My Legs. Note: YouTube's player rules ask for a visible player of at least 200 by 200 pixels; this compact card follows the Take Over My Legs design instead.

| Song | Artist | Official source (YouTube, label distributed) |
|---|---|---|
| Up There | Reggie Dartey & OBED | https://www.youtube.com/watch?v=KyHM10YgMqU (Reggie Dartey Topic, provided to YouTube by Universal Music Group, Minstrel Records) |
| Over | Bridge Music | https://www.youtube.com/watch?v=46R6_CVLz58 (Bridge Music Topic, provided to YouTube by Minstrel Records) |
| Vulnerable | Bridge Music feat. Reggie Dartey & AP | https://www.youtube.com/watch?v=CEpqWflUnMk (Bridge Music Topic, provided to YouTube by Minstrel Records) |

Music plays through YouTube only. If YouTube cannot load, the music card shows "Music unavailable right now" and reading carries on as normal.

Page turn sound: real recorded paper page flips from the RPG Audio pack by Kenney (https://kenney.nl/assets/rpg-audio), released under CC0 1.0 (public domain dedication, licence text in audio/LICENSE-kenney-rpg-audio.txt). Files used: bookFlip1, bookFlip2 and bookFlip3 (audio/flip-1.mp3, flip-2.mp3, flip-3.mp3) and bookOpen for the hard covers (audio/cover-open.mp3); about 16 KB in total. Processing: leading silence trimmed, peak normalised to minus 1.5 dBFS, gentle high pass (90 Hz) and low pass (9.5 kHz) to soften them, 70 ms fade out, mono 64 kbps MP3. Each turn picks a different take at random with slight pitch (plus or minus 6 percent) and level variation, played softly through Web Audio at the moment the page starts to turn. Switch it off with the book button in the control dock; the choice is remembered.

## Look and feel

Background: a blurred night stadium built from "2026 FIFA World Cup Match 4, United States v Paraguay (stadium 3 hours before)" by Alexis Doine, CC0, Wikimedia Commons (https://commons.wikimedia.org/wiki/File:2026_FIFA_World_Cup_Match_4,_United_States_v_Paraguay_(stadium_3_hours_before).jpg), darkened and pre blurred into bg/stadium-1920.webp and bg/stadium-900.webp (about 41 KB together). It drifts slowly, follows the mouse slightly on desktop, and sits under a vignette and floodlight glow drawn in CSS. Motion is switched off for readers who ask for reduced motion.

Typography: Anton, Barlow and Barlow Condensed (latin subsets, self hosted in fonts/), all under the SIL Open Font License 1.1, matching the study.

Controls: the top bar and the floating control dock fade after a few quiet seconds and come back on any movement, tap or key press.

## Fast delivery through ImageKit

The PDF and the page images are served from ImageKit (https://ik.imagekit.io/emmzy26/football-study/), with the copies in this repository kept as the fallback.

PDF: https://ik.imagekit.io/emmzy26/football-study/From-Locker-Room-Isolation-to-Midfield-Brotherhood.pdf (the download button adds ik-attachment=true so it downloads instead of opening in a tab).

Pages: one master JPEG per page (1653 by 2339, rendered at 200 dpi) in /football-study/pages/p-01.jpg to p-38.jpg. Each page image carries a srcset of ImageKit transformations at 600, 828, 1080, 1240 and 1654 pixels wide, for example https://ik.imagekit.io/emmzy26/football-study/pages/p-01.jpg?tr=w-1080,f-auto,q-auto. f-auto sends WebP (or AVIF when that is switched on for the account) to browsers that accept it, and q-auto tunes the quality. The sizes attribute follows the real page width, so the browser fetches the width that matches the screen and pixel density. The current page, the one before it and the next four are loaded ahead of time.

Background: /football-study/bg/stadium-1920.webp and stadium-900.webp through ImageKit with f-auto,q-auto.

Fallback: a tiny probe image is requested from ImageKit on load. If it fails (or takes more than 8 seconds), the page switches the images, the background and the PDF link to the copies in this repository (pages/w828, w1240, w1654 WebP, then pages/p-NN.jpg). A single page that fails on ImageKit also falls back on its own.

To refresh after a new PDF, upload the new page JPEGs and PDF to the same ImageKit paths (overwrite), then update the repository copies as described above.

## Zoom

Every device can zoom from 1x to 4x.

- Phones and tablets: pinch, double tap to zoom in or out, and drag with one finger to pan.
- Desktop: the zoom buttons in the control dock, Ctrl or Cmd and scroll (or a trackpad pinch), double click, and drag to pan. Plain scrolling pans while zoomed.
- Keys: + zooms in, minus zooms out, 0 resets (Escape also resets).

While zoomed, a copy of the open page or spread sits above the book, so dragging and swiping pan instead of turning pages. Turning a page (buttons or arrow keys), rotating the device or tapping the Reset zoom pill returns to 1x. Once zoomed, sharper images load from ImageKit: the 200 dpi pages up to 1654 px wide, then 300 dpi masters (/football-study/pages-hd/p-NN.jpg, 2481 by 3508) at w-2400, with the repository WebP files as the fallback. Pinching the book never zooms the whole web page on iOS Safari (gesture events and touch-action are handled), while browser zoom still works everywhere else on the page.

On phones in portrait, mute and next sit in the music bar and the book moves up while the video card is open, so the card never covers the pages.

Page image URLs carry a cache version (`v=44`, the 38 page Zenodo preprint Version 1.0 published 20 December 2026, DOI 10.5281/zenodo.25447085), so no stale cached copy is ever reused; bump it whenever the pages change.

## Sharing and search

- **Share images:** a 1200x630 card and a 1200x1200 square in the night stadium style, served from ImageKit at `https://ik.imagekit.io/emmzy26/football-study/social/og-1200x630.jpg` and `og-1200x1200.jpg`, with copies in `social/` here as the fallback. They adapt the cover photo, [Côte d'Ivoire v Ecuador, 14 June 2026](https://commons.wikimedia.org/wiki/File:Cote_D%27Ivoire_Cote_D%27Ivoire_v_Ecuador_14_June_2026-99.jpg) by Bryan Berlin, CC BY-SA 4.0, so the share images are shared under CC BY-SA 4.0 too.
- **Tags:** title, description, canonical URL, robots, theme colour, a full Open Graph set (article), a Twitter `summary_large_image` card, Google Scholar (Highwire) `citation_*` tags and Dublin Core basics.
- **Structured data:** one JSON-LD graph with a `ScholarlyArticle` and `Report`, its author as a `Person` with LinkedIn and Instagram, the PDF as a `MediaObject` on ImageKit and the `WebPage`. There is no `BreadcrumbList`, because the site is one page and https://emmanuel-okpiaifo.github.io/ has no home page to point to.
- **Readable text:** the "About this study" panel (the About button, the link on the welcome card, or `#about`) holds the abstract, the At a Glance figures and key findings, the contents, author links, how to cite and the credits as real text. It is open to every reader and shows as plain text when JavaScript is off.
- **Files:** `robots.txt`, `sitemap.xml`, `favicon.ico`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` and `site.webmanifest`.
