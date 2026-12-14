# Hydrurga

## A Hugo Theme

**Based on the [hugo-primer](https://github.com/qqhann/hugo-primer) theme.**

## Installation
Clone to your theme directory:
```terminal
$ git clone https://github.com/jachin/hydrurga.git themes/hydrurga

$ hugo server --theme=hydrurga
```

## Usage

### config.toml
You can configure Hydrurga behavior with these params in your blog's `config.toml`. Shown are defaults and most recommended configs.

That being said, below is all recommended configurations.
```config.toml
# config.toml

baseURL = "https://your_web_site"
title = "Your Blog"
theme = "hydrurga"
summaryLength = 70
# Code pen
pygmentsCodeFences = true
pygmentsUseClasses = true
googleAnalytics = "<Your Tracking Code>"

[frontmatter]
# update sitemap.xml's lastmod datetime by file change time, instead of git.
lastmod = ["lastmod", ":fileModTime", ":default"]

[params]
description = "Describe what your web page is about"
twitter = "your_twitter_id"
# You can use favicon by adding them manually.
useIcon = true
useTwitterCard = true

shareTo = ["Twitter", "Hatena", "Facebook", "Pocket"]
```

#### Some config variables you could set.

`dateFormat`

This sets the format for how the dates appear.

```toml
[params]
  dateFormat = "Jan 2 2006"
```

The footer uses the site's top-level `copyright` setting. On individual pages, set `showDate: false` to hide the post date, or set `keywords` to a list to populate the keywords meta tag.

## Galleries

Use `{{< gallery "highlights" >}}` to display the entries in `data/highlights.json` in a single column. Use `content_type: "gallery"` with a `title` and an `images` list to group entries in a collapsible section (closed by default). Images and videos can appear directly in the top-level list or inside a group's `images` list. The group header shows a stack of up to three photos, using their `thumbnail_filename` when available.

- Image entries use `content_type: "image"` and a `file_name` served under `/images/`.
- Video entries use `content_type: "video"`. Their `file_name` is relative to `/videos/`, so use `../images/` for videos stored alongside photos under `/images/`. An optional `thumbnail_filename` under `/images/` sets the video poster.
- Both media types accept `title`, `description`, and `datetime` for captions.

## Custom CSS

For site-specific styles, create `assets/custom_style.css` in your site (not in the theme). Hydrurga loads it after the theme styles if it exists.

## Ruby annotations

Use the `ruby` shortcode to display pronunciation above text. Set `rb` to the base text and `rt` to the annotation:

```md
{{< ruby rb="漢字" rt="かんじ" >}}
```

## Favicons

Put your favicons in your site's `static/favicon` directory and name appropriately.

- favicon/favicon.ico
- favicon/favicon-032.png
- favicon/favicon-057.png
- favicon/favicon-072.png
- favicon/favicon-120.png
- favicon/favicon-128.png
- favicon/favicon-144.png
- favicon/favicon-152.png
- favicon/favicon-195.png
- favicon/favicon-228.png

Yes, the world of favicons seems more complicated than it needs to be, but lets try and be accommodating.

## Contributing
Issues and PRs are welcome. See [the upstream review](UPSTREAM.md) for changes considered from Hugo-Primer.

## License
MIT
