# Personal website

A minimal static website: `index.html` (profile and bio), `style.css`, and a publication list
built from `_data/publications.json` by `_includes/publications.html`. GitHub Pages runs
[Jekyll](https://jekyllrb.com/) on every push, which turns the list into plain HTML.

## Adding a publication

Add an entry to `_data/publications.json`. Entries are grouped by `year` (newest first); within a year,
they appear in the order they are listed in the file.

```json
{
  "title": "Paper Title",
  "authors": ["Jane Doe", "Hennes Rave", "John Smith"],
  "inProceedings": false,
  "venue": "IEEE Transactions on Visualization and Computer Graphics",
  "details": "vol. 1, no. 2, pp. 3–4",
  "year": 2027,
  "notes": ["Best Paper Award", "Any extra remark"],
  "links": { "PDF": "papers/paper.pdf", "DOI": "https://doi.org/...", "Code": "https://github.com/..." }
}
```

Only `title`, `authors`, `venue`, and `year` are required.

- `inProceedings`: set to `true` for papers in conference proceedings; the venue is then prefixed with "in".
- `notes`: shown on a separate line in parentheses, separated by commas.
- `links`: each entry is shown as a link with its key as the label.
- Append `*` to author names to mark equal contribution.

The highlighted author name is set by `highlight_author` in `_config.yml`.

## Previewing locally

The publication list is only built by Jekyll, so opening `index.html` directly shows the raw
template. The simplest check is to push and look at the live site a minute later. For a local preview,
install [Jekyll](https://jekyllrb.com/docs/installation/), then run the following in this folder and
open http://localhost:4000:

```
jekyll serve
```

## Publishing on GitHub Pages

1. Create a repository named `<username>.github.io` and push these files to its `main` branch.
2. The site is served at `https://<username>.github.io` (Settings → Pages, deploy from branch `main`).
