# UgHelp (working name)
Static site. No build step. Folder layout:
- index.html            home page
- guides/               one HTML file per guide
- assets/style.css      shared styles
- robots.txt, _headers  crawling and caching rules

Cloudflare Pages settings: Framework preset = None, Build command = (empty), Output directory = /
Rule: no guide goes live until its facts are checked and the Last verified date is filled in.
