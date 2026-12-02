# Postcards & Passport Stamps

The blog at https://blog.bychrissy.co. It's built with Jekyll, which GitHub Pages runs automatically on every push to `main`.

## Add a new post

1. Create a file in `_posts/` named `YYYY-MM-DD-short-name.md`, for example `_posts/2026-12-10-neuschwanstein-from-the-back.md`. The short name becomes the link: `/posts/neuschwanstein-from-the-back.html`.
2. Start it with this block, then write the post below it in Markdown:

```yaml
---
title: "Neuschwanstein from the Back via the Tegelbergbahn"
subtitle: "One line that shows under the title and on the tiles."
country: germany            # must match a slug in _data/countries.yml
category: Side Trips        # Long Stays, Side Trips, Travel Days or Wellness
place: "Schwangau"          # shown on the tile if there's no photo
image: /images/posts/neuschwanstein.jpg   # optional, the big photo
image_alt: "What the photo shows"
glance:                     # optional "At a glance" box
  - label: "Best for"
    value: "Skipping the bus queue"
---

## First section

Write normally. Use `## ` for section headings.

![What the photo shows](/images/posts/photo.jpg)
*Optional caption*
```

That's it. The homepage, the country page and the topic page all update themselves.

## Add a country

Add an entry to `_data/countries.yml`, then copy `places/japan.md` to `places/<slug>.md` and change the slug in both lines.

## Change a country's big photo

Edit `hero` and `hero_alt` for that country in `_data/countries.yml`.

## Photos

Shrink photos to about 1800px on the long side before adding them. Phone photos are 3 to 4 MB and slow the site down a lot.

## Preview locally (optional)

```
bundle install
bundle exec jekyll serve
```
then open http://localhost:4000.
