# Notes for Claude

- This repo is the source of www.datacentricse.com (Hugo, GitHub Pages). README.md describes where each kind of content lives and how to add news, publications and members; follow it.
- Content language of the site is English, even when the request is in Hungarian.
- Build check before committing: `hugo --gc --minify -d /tmp/site-out` must finish without ERROR/WARN, and all internal links/anchors must resolve.
- Pushing to `main` publishes the live site. Commit to a branch and open a PR unless the user explicitly asked to publish directly.
- Never invent facts (dates, positions, publication details). Take publication metadata from the DOI/publisher page; ask the user when unsure.
