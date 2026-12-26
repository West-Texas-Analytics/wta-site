# westtexasanalytics.com

The West Texas Analytics website, served by GitHub Pages.

- `index.html` — the whole site: animated sunrise over the Twin Buttes (first screen), an About overview below it (what WTA does, how we work, contact), menu (Home · About · Tools · Contact), contact footer.
- `taglines.json` — the home page taglines. One shows in the dawn sky on each visit (arriving word by word as the sun clears the buttes, then holding still); each browser sees every line before any repeats. Add a line to the list to add a tagline. Public-safe and limited reveal: no platform, vendor or hardware names, no product specifics.
- `CNAME` — custom domain for GitHub Pages.
- Visit counting: a small script at the end of `index.html` sends each page view (and the About section being read, clicks on Tools, email or phone, and, as the page is hidden or closed, its time on screen and how far it was scrolled) to `https://tools.westtexasanalytics.com/hit`, where the WTA shell stores them for **Admin → Traffic** (wta-shell `traffic.py`). No cookies, no stored IP addresses, Do Not Track / Global Privacy Control respected. A reload says so (`rl`) and isn't counted as a new page view. Open the site once with `?notrack` to stop counting your own browser (`?track` undoes it).
- Icons (`favicon-32.png`, `apple-touch-icon.png`, `icon-512.png`) and the link-preview image (`og.jpg`).

Tools are served by the WTA shell ([`West-Texas-Analytics/wta-shell`](https://github.com/West-Texas-Analytics/wta-shell), `webtools/`) → https://tools.westtexasanalytics.com

Design source (artwork generators, concepts, notes) is in the private `kerrymcclain/wta-website` repo.

## DNS (GoDaddy)

| Record | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | kerrymcclain.github.io |
| CNAME | tools | kerrymcclain.github.io |

Email (MX, SPF and related records) stays as-is at GoDaddy.
