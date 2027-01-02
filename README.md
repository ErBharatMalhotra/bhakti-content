# भक्ति धारा — Content

Source content for `bhakti-engine`. Cloudflare Pages builds the site from this repository and the public engine repository.

- `articles.json` contains original editorial seeds and approved generated articles.
- `sources.json` controls feeds. Enable a source only after checking its terms, host and permitted use. The initial PIB feed is general news and is filtered for devotional and cultural topics.
- `books.json` contains edition-level rights evidence. The included 1900 Edwin Arnold translation is sourced from Project Gutenberg ebook 2388. Its full downloaded text retains the Gutenberg license. Check rights for every additional edition and jurisdiction.
- `videos.json` accepts objects with `id` (11-character YouTube video ID) and `title`. Add only videos you have permission to embed.
- Historical generated `site/` snapshots remain available in Git history. Production builds use the current engine and source files, with output in `engine/dist`.
- Cloudflare watches source changes on `main`. The optional GitHub Actions workflow runs a manual build and secret audit.

Do not commit API keys, private drafts or personal information.
