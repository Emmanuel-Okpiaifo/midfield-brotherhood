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

| Song | Artist | Official source (YouTube, label distributed) | Spotify |
|---|---|---|---|
| Up There | Reggie Dartey & OBED | https://www.youtube.com/watch?v=KyHM10YgMqU (Reggie Dartey Topic, provided to YouTube by Universal Music Group, Minstrel Records) | https://open.spotify.com/track/7GCFklemYQConlzYjkv15J |
| Over | Bridge Music | https://www.youtube.com/watch?v=46R6_CVLz58 (Bridge Music Topic, provided to YouTube by Minstrel Records) | https://open.spotify.com/track/5vrl5DchHxFCkXWNRTZeRF |
| Vulnerable | Bridge Music feat. Reggie Dartey & AP | https://www.youtube.com/watch?v=CEpqWflUnMk (Bridge Music Topic, provided to YouTube by Minstrel Records) | https://open.spotify.com/track/0ePEyXlPEvDA93MiF9wRjx |

If YouTube cannot load, the card falls back to the official Spotify embed (full songs for signed in Spotify users, 30 second previews otherwise).

Page turn sound: real recorded paper page flips from the RPG Audio pack by Kenney (https://kenney.nl/assets/rpg-audio), released under CC0 1.0 (public domain dedication, licence text in audio/LICENSE-kenney-rpg-audio.txt). Files used: bookFlip1, bookFlip2 and bookFlip3 (audio/flip-1.mp3, flip-2.mp3, flip-3.mp3) and bookOpen for the hard covers (audio/cover-open.mp3); about 16 KB in total. Processing: leading silence trimmed, peak normalised to minus 1.5 dBFS, gentle high pass (90 Hz) and low pass (9.5 kHz) to soften them, 70 ms fade out, mono 64 kbps MP3. Each turn picks a different take at random with slight pitch (plus or minus 6 percent) and level variation, played softly through Web Audio at the moment the page starts to turn. Switch it off with the book button in the control dock; the choice is remembered.

## Look and feel

Background: a blurred night stadium built from "2026 FIFA World Cup Match 4, United States v Paraguay (stadium 3 hours before)" by Alexis Doine, CC0, Wikimedia Commons (https://commons.wikimedia.org/wiki/File:2026_FIFA_World_Cup_Match_4,_United_States_v_Paraguay_(stadium_3_hours_before).jpg), darkened and pre blurred into bg/stadium-1920.webp and bg/stadium-900.webp (about 41 KB together). It drifts slowly, follows the mouse slightly on desktop, and sits under a vignette and floodlight glow drawn in CSS. Motion is switched off for readers who ask for reduced motion.

Typography: Anton, Barlow and Barlow Condensed (latin subsets, self hosted in fonts/), all under the SIL Open Font License 1.1, matching the study.

Controls: the top bar and the floating control dock fade after a few quiet seconds and come back on any movement, tap or key press.
