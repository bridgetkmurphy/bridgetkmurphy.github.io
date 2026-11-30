# Bridget Murphy Jekyll website

This version keeps the existing single-page academic profile and adds a Jekyll-powered blog.

## Install it in your existing repository

1. Download and unzip this package.
2. Upload the **contents** of the unzipped folder to the root of `bridgetkmurphy.github.io` on the `main` branch.
3. Allow GitHub to replace the existing `index.html` with `index.md` (you can delete the old `index.html` after confirming the new files are uploaded).
4. Keep GitHub Pages set to **Deploy from a branch → main → /(root)**.
5. Check the **Actions** tab for the Pages build. The site should redeploy automatically.

Jekyll is supported by GitHub Pages. The `_config.yml`, `_layouts/`, and `_posts/` items are essential; do not rename folders beginning with underscores.

## Add a blog post

Create a new Markdown file inside `_posts/` using this naming pattern:

`YYYY-MM-DD-short-post-title.md`

Paste this at the top, then write your post underneath:

```yaml
---
layout: post
title: "Your post title"
date: 2026-12-01
categories: [research-updates]
excerpt: "A short summary shown on the blog page."
---
```

Available category ideas:
- `research-updates`
- `plant-physiology`
- `academic-life`

You can add an image with Markdown:

`![Description of image](/images/your-photo.jpg)`

To use your own photos, create an `images` folder in the repository and upload them there.

## Personalize the homepage

In `index.md`, replace:
- `YOUR-EMAIL@ubc.ca`
- `YOUR-GOOGLE-SCHOLAR-URL`
- `YOUR-ORCID-URL`
- `YOUR-LINKEDIN-URL`

Upload your CV PDF to the repository root as `cv.pdf`.

## Publishing note

GitHub Pages supports Jekyll directly. Keep the Pages source set to `main` and `/(root)`. GitHub builds and publishes the site when you commit changes.
