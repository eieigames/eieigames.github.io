# Eiei Games website

Static GitHub Pages website for [eieigames.com](https://eieigames.com/).

## Sepsis 2 privacy policy

Edit `sepsis2/privacy/index.html` to update the policy. The page uses the shared
`styles.css` and is linked from `sepsis-2.html`.

After publishing through GitHub Pages, its URL is
`https://eieigames.com/sepsis2/privacy/`. The domain is configured in `CNAME`;
using another domain also requires configuring that domain in DNS and GitHub Pages.

## Search setup

The repository includes:

- `robots.txt`, which allows crawling and points crawlers to the sitemap.
- `sitemap.xml`, which lists the canonical public pages.
- Unique page titles and meta descriptions.
- Canonical URLs for the preferred `https://eieigames.com` domain.
- Crawlable internal navigation between all public pages.
- `WebSite` structured data on the home page to identify the site name.
