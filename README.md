# Ian Williams / RunnerStone Consultancy website

Plain HTML and CSS. No build step. Hosted on GitHub Pages.

## Files
- `index.html`: the page and all the copy
- `styles.css`: colours, fonts and layout (colours are at the top)
- `config.js`: brand name, email and LinkedIn link
- `ian-williams.jpg`: portrait

## Common changes
- **Rename the consultancy / add the email:** edit `config.js` only. Also update the name in the `<title>` line of `index.html` so it's right for search engines before the script runs.
- **Edit wording or career history:** `index.html`. Career rows are in the `rows` list near the bottom.

## After editing styles.css or config.js
Bump the `?v=2` number on its line in `index.html` (to `?v=3` and so on). Otherwise browsers can keep the old copy for a while and the page looks broken.

## Publish on GitHub Pages
1. Create a new repository  and upload these files to the root.
2. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. The site goes live at `https://<username>.github.io/ian-williams/` within a minute or two.
4. When Ian picks a domain: Settings > Pages > Custom domain, then add the DNS records GitHub shows.
