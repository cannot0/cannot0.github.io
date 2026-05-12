# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development

```bash
# Install Ruby dependencies
bundle install

# Start local dev server (with live reload)
bundle exec jekyll serve

# Build for production (outputs to _site/)
bundle exec jekyll build
```

## Architecture

This is a **Jekyll static blog** using the **Minima theme** (v2.5), configured for zh-CN locale and Asia/Shanghai timezone. Local `_layouts/`, `_includes/`, and `_sass/` override theme defaults.

```
├── _config.yml         # Site config (title, URL, theme, plugins)
├── _posts/             # Blog posts: YYYY-MM-DD-title.md
├── _layouts/           # HTML templates (default, post, page, home)
├── _includes/          # Reusable partials (head, header, footer)
├── _sass/minima/       # SCSS overrides (_custom-variables, _custom-styles)
├── assets/             # Static assets (images, CSS, JS)
├── index.md            # Homepage (layout: home)
├── about.md            # About page (layout: page, permalink: /about/)
├── Gemfile             # Ruby dependencies
└── _site/              # Generated output (gitignored)
```

**Plugins:** jekyll-feed, jekyll-sitemap

**Minima skin:** Configured via `minima.skin` in `_config.yml` (classic, dark, solarized, auto). Custom SCSS goes in `_sass/minima/_custom-variables.scss` and `_sass/minima/_custom-styles.scss`.

**Post front matter format:**
```yaml
---
layout: post
title: "Post Title"
date: YYYY-MM-DD HH:MM:SS +0800
categories: category1 category2
---
```
