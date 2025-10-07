# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

Jekyll blog "Tech Tips & Tricks" by Hudson Thomas (Junior IT Admin). Hosted on GitHub Pages at https://hudson-thomas.github.io. Focus: Linux/Windows tips, workflows, development tools, system administration solutions.

## Development Commands

**Local development:**
```bash
bundle exec jekyll serve --future
# View at http://localhost:4000
# Use --future flag to show posts with future dates
```

**Install dependencies:**
```bash
bundle install
```

## Architecture

Static Jekyll site using:
- **Theme:** minima (included via github-pages gem)
- **Plugins:** jekyll-feed, jekyll-seo-tag
- **Deployment:** GitHub Pages (automatic on push to main)

**Structure:**
- `_posts/` - Blog posts (MUST use YYYY-MM-DD-title.md format)
- `_config.yml` - Site configuration (requires Jekyll restart after changes)
- Root `.md` files - Static pages (auto-appear in navigation)

## Blog Post Requirements

**Critical filename format:**
```
_posts/YYYY-MM-DD-title.md
```

**Required front matter:**
```yaml
---
layout: post
title: "Post Title"
date: 2025-10-07
categories: linux tips
tags: [bash, productivity]
---
```

**Standard categories:** linux, windows, git, bash, powershell, networking, ssh, development, productivity, troubleshooting, sysadmin

## Static Pages

Create `pagename.md` in root:
```yaml
---
layout: page
title: Page Title
permalink: /pagename/
---
```

## Configuration Notes

- Changes to `_config.yml` require Jekyll restart
- Changes to posts/pages auto-rebuild (just refresh browser)
- Default author set to "Hudson" in config
- `show_excerpts: true` displays post previews on homepage
