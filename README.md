# Boyuan's Personal Blog & Gallery

Personal website and blog built with [Jekyll](https://jekyllrb.com/) and hosted on **GitHub Pages**:  
👉 **[https://wangby511.github.io](https://wangby511.github.io)**

---

## Site Structure

| Tab | Page File | Content Directory | Description |
| :--- | :--- | :--- | :--- |
| **Home** | `index.html` | — | Automatically redirects to `About myself` (`/about/`) |
| **Blogs** | `blogs.html` | `_posts/` | Complete list of all published blog posts (newest to oldest) |
| **Timeline** | `timeline.html` | `_timeline/`, `images/timeline/` | Personal diary, notes, and moments along a vertical year/month timeline |
| **Lolita** | `lolita.html` | `images/lolita/` | 3-per-row responsive uncropped photo gallery with full-image lightbox |
| **汉服Hanfu** | `hanfu.html` | `images/hanfu/` | Hanfu photography gallery |
| **USC** | `usc.html` | `images/usc/` | USC graduation photography gallery |
| **Fashion Portrait** | `fashion-portrait.html` | `images/fashion-portrait/` | Portrait photography gallery |
| **Watercolor** | `watercolor.html` | `images/watercolor/` | Watercolor paintings (auto-groups horizontal works first, vertical works in final row) |
| **Handcraft个人手工** | `handcraft.html` | `images/handcraft/` | Handcraft works gallery |
| **About myself** | `about.html` | — | Experience, education, and profile links |
| **Categories** | `tags.html` | `_posts/` | Blog posts organized by category tags |

### Additional Image Directories
- `images/background/` — Top hero banner background images (`post-bg-*`, `tag-bg.jpg`, `404-bg.jpg`)
- `images/system design/` — Diagrams used in System Design blog posts

---

## Content Management Guide

### 1. Writing a New Blog Post
Create a Markdown file in `_posts/` named `YYYY-MM-DD-your-title.md`:

```markdown
---
layout:     post
title:      "Your Post Title"
subtitle:   "Optional Subtitle"
date:       2026-11-29
author:     wangby511
header-img: "images/background/post-bg-desk.jpg"
catalog:    true
tags:
    - System Design
---

Write your Markdown content here...
```

### 2. Adding a Timeline Entry (Diary / Essay / Photos)
Create a Markdown file in `_timeline/` named `YYYY-MM-DD-note.md`:

```markdown
---
date: 2026-11-29
# Optional heading inside the card:
# heading: "Note Title"
# Optional photo grid (put photos in images/timeline/):
# images:
#   - /images/timeline/photo1.jpg
#   - /images/timeline/photo2.jpg
---

Write your daily note or essay here. You can also embed photos directly with standard Markdown:
![](/images/timeline/photo1.jpg)
```

### 3. Adding Photos to Galleries
Simply drop `.jpg`, `.jpeg`, `.png`, `.webp`, or `.gif` files (use ASCII/English filenames) into the corresponding folder under `images/`:
- `images/lolita/`
- `images/hanfu/`
- `images/usc/`
- `images/fashion-portrait/`
- `images/watercolor/`
- `images/handcraft/`

All gallery pages automatically scan their respective folder and render photos in a 3-per-row responsive layout with click-to-zoom original image preview.

#### Optional Gallery Page Front-Matter Settings
In any gallery `.html` file (`lolita.html`, `hanfu.html`, `usc.html`, etc.):
- `header-img: "images/background/post-bg-xxx.jpg"` — Custom top banner image
- `header_bg_position: "center 35%"` — Adjust vertical crop position of the top banner (`0%` = top, `50%` = center, `100%` = bottom)
- `description: "Subtitle text"` — Optional subtitle under the page title
- `subheading_bold: true` — Make the subtitle bold
- `portrait_last: true` — Automatically place horizontal images first and group vertical images into the bottom row(s)

---

## Local Preview

```bash
export PATH="/opt/homebrew/opt/ruby/bin:$(/opt/homebrew/opt/ruby/bin/gem environment gemdir)/bin:$PATH"
cd /Users/boyuanwang/Desktop/github/wangby511.github.io
jekyll serve --livereload
```

Open `http://127.0.0.1:4000/` in your browser to preview changes live.
