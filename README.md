# Zap

A fast, ultra-minimal Zola theme by [jimmyff](https://www.jimmyff.co.uk). Perfect PageSpeed scores (100 performance, 100 accessibility, 100 best practices, 100 SEO). See the [demo](https://www.jimmyff.co.uk/zola-zap/) or read the [blog post](https://www.jimmyff.co.uk/blog/zap-theme/).

[![Screenshot](screenshot.png)](https://www.jimmyff.co.uk/zola-zap/)

## Features

- Inline CSS (~2KB) with OKLCH colors
- Inline SVG icons via spritesheet
- Responsive grid nav (auto-splits on mobile)
- Responsive image gallery grid
- Click-to-enlarge lightbox
- Responsive images with srcset
- Light/dark mode toggle
- Print-friendly styling
- OpenGraph & Twitter Cards
- Atom & RSS feeds
- Fuse.js search

## Installation

```bash
cd themes
git clone https://github.com/jimmyff/zola-zap zap
```

In your `config.toml`:

```toml
theme = "zap"
```

## Configuration

See `config.toml` for available options.

## Icons

Configure which icons to load in `config.toml`:

```toml
[extra]
inline_icons = true
icon_path = "static/icons/"
icons = ["home", "chat", "search", "light", "asleep", "rss"]
```

Place SVG icons in your `static/icons/` folder. The theme includes icons from [Carbon Design System](https://carbondesignsystem.com/elements/icons/library/).

## Using the responsive image component

Zola 0.23 replaced shortcodes and macros with Tera 2 components, so the theme
ships components rather than shortcodes.
Components are hygienic: `config` and `page` have to be passed explicitly.

```md
{{<zap.image config page src="yourimage.jpg" alt="This is my image" />}}
```

Also available: `zap.image_original`, `zap.thumbnail`, `zap.youtube` and `zap.spotify`.

## Overriding theme markup

The extension points live in `templates/components/hooks.html`.
Shadow that file in your own `templates/components/hooks.html` to redefine
`zap.hooks.post_above_content`, `zap.hooks.post_below_content`,
`zap.hooks.post_below_tags`, `zap.hooks.posts_below_title` or
`zap.hooks.og_image_tags`.

