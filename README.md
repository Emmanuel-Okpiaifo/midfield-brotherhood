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
