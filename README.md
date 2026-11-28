# Xinyuan Dang · Academic website

This Hugo site uses [Pascal Michaillat’s academic website template](https://github.com/pmichaillat/hugo-website) and PaperMod. The production URL is https://xinyuandang.github.io/.

## Edit and preview

With Hugo Extended 0.170.1 installed, run `hugo server` and open the address it prints. To build the production files, run `hugo --minify --panicOnWarning`.

- **Biography:** Edit `content/_index.md` (English) and `content/_index.zh.md` (Chinese).
- **Appointments, education, affiliations, projects, and other CV entries:** Edit `data/cv.yaml` (English) and `data/cv_zh.yaml` (Chinese). Keep section IDs aligned so language switching preserves the current section.
- **Publications:** Add records to `data/publications.yaml`. Use full author names in byline order and append `*` for corresponding authors and `†` for equal contribution. Supply a DOI or an external `url`, the venue, and citation details when available. Keep entries in the desired display order within each group.
- **Full text:** Add a `pdf` URL for an authorised copy or repository item. Use a stable URL and retain the DOI as the main publication link.
- **Headshot and profile links:** Update `static/portrait.jpg` and `hugo.yaml`.
- **Typography:** The site uses local PingFang SC faces, including the names used by the linked PingFang distribution. Browsers without PingFang use system font fallbacks.

## Publishing to GitHub Pages

Edit this branch (`hugo-source`) and build with Hugo Extended 0.170.1:

```sh
hugo --minify --panicOnWarning --destination public
```

The repository publishes static files from the root of `master`. Publish the contents of the freshly built `public/` directory to `master`, retaining its empty `.nojekyll` file. Check the English homepage and the Chinese homepage at `/zh/` after GitHub Pages deploys the commit.
