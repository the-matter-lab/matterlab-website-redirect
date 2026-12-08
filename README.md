# matterlab-redirect

Redirects the old Matter Lab domains to the main site.

- Custom domain: `www.matter.utoronto.ca` (GitHub Pages also redirects the bare `matter.utoronto.ca` here)
- Every page forwards to the same path on `https://matter.toronto.edu`
- `index.html` handles the home page; `404.html` handles every other path

The main site lives in [the-matter-lab/matterlab-site](https://github.com/the-matter-lab/matterlab-site).
To change the destination, edit the URL in both HTML files.
