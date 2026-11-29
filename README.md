# Flipbook: From Locker-Room Isolation to Midfield Brotherhood

Static, self hosted flipbook (no third party service). Page turns use StPageFlip (page-flip, MIT licence, see vendor/page-flip-LICENSE.txt).

Preview locally:

    git clone https://github.com/Emmanuel-Okpiaifo/midfield-brotherhood
    cd midfield-brotherhood
    python3 -m http.server 8080
    # open http://localhost:8080

Live on GitHub Pages: https://emmanuel-okpiaifo.github.io/midfield-brotherhood/

The full study can be downloaded as a PDF from the flipbook page.

To refresh after a new PDF: render pages with
    pdftoppm -r 150 -jpeg -jpegopt quality=82,progressive=y NEW.pdf pages/p
and replace the PDF file (keep the same name, or update the link in index.html and the page count N).
