# eCook — food.daves.cloud

Recipe site built with [Hugo](https://gohugo.io) and deployed to GitHub Pages.

## Run locally

```sh
hugo server            # http://localhost:1313 (search is only available in a full build, see below)
```

To try search locally:

```sh
hugo --gc --minify && npx -y pagefind --site public && python3 -m http.server -d public 8000
```

## Add a recipe

Each recipe is a folder under `content/post/` holding the text and its photos:

```
content/post/shakshuka/
  index.en.md      # English version
  index.he.md      # Hebrew version (optional, same folder = linked translation)
  cover.jpg        # any photos used by the post
  step1.jpg
```

Front matter:

```yaml
---
title: "Shakshuka"
date: 2026-12-20
cover: cover.jpg     # card image on the home page (optional, defaults to the first photo)
---
```

Body is regular Markdown, plus these shortcodes:

| Shortcode | What it does |
|---|---|
| `{{</* gallery "a.jpg b.jpg" */>}}` | Photo grid (one photo = full width) |
| `{{</* figure src="a.jpg" */>}}` | Single photo |
| `{{</* video "clip.mp4" */>}}` | Video file stored in the folder |
| `{{</* embed "https://…" */>}}` | Embedded page (e.g. a Google Sheet) |

Photos can be straight off the phone: Hugo resizes and converts them to WebP at build time.

A Hebrew-only post: name the photos `name.he.jpg` so they belong to the Hebrew page.

Push to `main` and GitHub Actions publishes the site in about a minute.

## Notes

- Post URLs are pinned with `url:` in front matter to match the old Wix URLs (`/post/<slug>/`). New posts don't need it.
- The old Wix category pages `/home/categories/english` and `/home/categories/hebrew` redirect to `/` and `/he/`.
