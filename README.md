# RSS Foundry

Turn a website into an RSS feed. Enter a page URL, a publisher
name, and an email, and RSS Foundry finds the article links on
the page and generates a ready-to-publish RSS feed as XML,
with copy and download options.

## How to run it

Clone the repo:

    git clone https://github.com/jeremythomaspeters/rss-generator.git
    cd rss-generator

Serve the folder:

    python3 -m http.server 8000

Then open http://localhost:8000 in your browser.

## Built with

Plain HTML, CSS, and JavaScript — no build step, no dependencies.
