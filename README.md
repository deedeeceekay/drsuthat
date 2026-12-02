# Dr. Suthat

Static site. Plain HTML and CSS, no build step. The Services and FAQ lists open and close without JavaScript; the Portfolio slider uses a few lines of JavaScript.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and go to http://localhost:8000.

## Deploy
Hosted on Cloudflare (Workers & Pages, imported from this repository). Leave the build command empty and set the output folder to `/`. Every push to `main` goes live.

## Still to do
- FAQ answers: most answers still say "[Answer from live site]" and need the real text.
- Contact form: the Send button isn't wired up yet.
