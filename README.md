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

Welcome choice: on each new visit a small dialog offers "Read with music" (recommended, best with headphones) or "Read in silence". The choice is saved in the browser (localStorage) and the music can be switched on or off at any time from the music card in the bottom left corner.

Background music plays the artists' official uploads through the YouTube IFrame Player API (youtube-nocookie.com). No audio is downloaded or hosted in this repository. YouTube's rules require the player to stay visible and at least 200 by 200 pixels while it plays, so the music card shows the video while music is on and folds away when it is paused.

| Song | Artist | Official source (YouTube, label distributed) | Spotify |
|---|---|---|---|
| Up There | Reggie Dartey & OBED | https://www.youtube.com/watch?v=KyHM10YgMqU (Reggie Dartey Topic, provided to YouTube by Universal Music Group, Minstrel Records) | https://open.spotify.com/track/7GCFklemYQConlzYjkv15J |
| Over | Bridge Music | https://www.youtube.com/watch?v=46R6_CVLz58 (Bridge Music Topic, provided to YouTube by Minstrel Records) | https://open.spotify.com/track/5vrl5DchHxFCkXWNRTZeRF |
| Vulnerable | Bridge Music feat. Reggie Dartey & AP | https://www.youtube.com/watch?v=CEpqWflUnMk (Bridge Music Topic, provided to YouTube by Minstrel Records) | https://open.spotify.com/track/0ePEyXlPEvDA93MiF9wRjx |

If YouTube cannot load, the card falls back to the official Spotify embed (full songs for signed in Spotify users, 30 second previews otherwise).

Page turn sound: audio/page-flip.mp3 (about 5 KB) was generated from filtered noise for this edition (script: tools/audio/make_flip.py in the study workspace) and is released under CC0 1.0 (public domain dedication). It plays on every page turn and can be switched off with the book button on the music card.

## Fast delivery through ImageKit

The PDF and the page images are served from ImageKit (https://ik.imagekit.io/emmzy26/football-study/), with the copies in this repository kept as the fallback.

PDF: https://ik.imagekit.io/emmzy26/football-study/From-Locker-Room-Isolation-to-Midfield-Brotherhood.pdf (the download button adds ik-attachment=true so it downloads instead of opening in a tab).

Pages: one master JPEG per page (1653 by 2339, rendered at 200 dpi) in /football-study/pages/p-01.jpg to p-36.jpg. Each page image carries a srcset of ImageKit transformations at 600, 828, 1080, 1240 and 1654 pixels wide, for example https://ik.imagekit.io/emmzy26/football-study/pages/p-01.jpg?tr=w-1080,f-auto,q-auto. f-auto sends WebP (or AVIF when that is switched on for the account) to browsers that accept it, and q-auto tunes the quality. The sizes attribute follows the real page width, so the browser fetches the width that matches the screen and pixel density. The current page, the one before it and the next four are loaded ahead of time.

Background: /football-study/bg/stadium-1920.webp and stadium-900.webp through ImageKit with f-auto,q-auto.

Fallback: a tiny probe image is requested from ImageKit on load. If it fails (or takes more than 8 seconds), the page switches the images, the background and the PDF link to the copies in this repository (pages/w828, w1240, w1654 WebP, then pages/p-NN.jpg). A single page that fails on ImageKit also falls back on its own.

To refresh after a new PDF, upload the new page JPEGs and PDF to the same ImageKit paths (overwrite), then update the repository copies as described above.
