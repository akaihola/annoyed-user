# Annoyed User

Product problems, workarounds, and fixes.

## Edit a report

The site is plain HTML and CSS.
Reports live in [docs/reports/](docs/reports/).
To add a report, copy an existing page into a new folder and add a listing in [the home page](docs/index.html).
Keep each sentence on a separate source line so changes are easy to proofread.

Draft updates in a local checkout or a private repository.
Give the site owner an editable draft to proofread before pushing to the public repository.
Check the files and commit metadata for personal or sensitive details before pushing.

## GitHub Pages

Set the publishing source in **Settings → Pages → Deploy from a branch**.
Select `main` and `/docs`.
The site serves the HTML directly using `docs/.nojekyll`.

See the [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) for details.
