# BharatYadav007.github.io

Redirects this GitHub Pages site to <https://bharat.is-a.dev/>.

`index.html` redirects the home page, and `404.html` redirects old paths.
JavaScript preserves the path, query string, and fragment and replaces the
current browser history entry. An immediate HTML refresh and a visible link
provide fallbacks to the destination home page when JavaScript is disabled.

GitHub Pages serves these static files; this is a browser redirect, not an HTTP
301/308 response. A canonical URL identifies the new home page for search engines.
The `.nojekyll` file keeps GitHub Pages from processing the files with Jekyll.

Publish by pushing these files to `main` and selecting that branch and the
repository root in **Settings → Pages**.
