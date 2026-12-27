# Adding a news item

Every item on <https://elenadelpup.com/news/> is one file in `_news/`. To add one,
create a file named `YYYY-MM-DD-short-slug.md`:

```markdown
---
layout: post
title: Short title, used only in the page source
date: 2027-01-15
inline: true
related_posts: false
---

One or two sentences, with a [link to the source](https://example.com/).
```

Commit and push. The list rebuilds itself, newest first.

## Notes

- **`inline: true`** renders the text straight into the list. It is the right
  choice for almost everything. Leave it out only if an item needs its own page,
  and then also set `output: true` for the `news` collection in `_config.yml`.
- **Dates.** The list shows the exact day. If a source gives only a month, add
  `date_precision: month` to the front matter and use the first of the month —
  the item then renders as "Sep 2026" rather than inventing a day.
- **Markdown** works in the body: links, `*italics*`, `**bold**`.
- **Order** comes from `date`, not the filename, though keeping them in step
  makes the folder easier to read.

## Taking an item from LinkedIn

Copy the post's URL from the post's "..." menu → _Copy link to post_, and put it
in `link`. Write your own one- or two-sentence summary rather than pasting the
whole post. For the picture, save the image from the post into
`assets/img/news/` and point `img` at it.

LinkedIn cannot be made to update this page automatically: there is no public
feed or API for a profile's posts. Individual posts _can_ be embedded as an
iframe ("..." → _Embed this post_), but each embed loads LinkedIn tracking into
the page and does not match the site's styling, so plain links are used instead.
