# FromA2Z.github.io

Personal academic homepage & blog, powered by [Jekyll](https://jekyllrb.com/) and the [academic-homepage](https://github.com/luost26/academic-homepage) template.

## Bilingual site (English / 中文)

The site ships in two languages, switchable with the `EN / 中文` pill in the top-left corner of the navbar.

| | English (default) | 中文 |
|---|---|---|
| Home | `/` — `index.html` | `/zh/` — `zh/index.html` |
| Publications | `/publications/` — `publications.html` | `/zh/publications/` — `zh/publications.html` |
| Blog | `/blog/` — `blog.html` | `/zh/blog/` — `zh/blog.html` |

Every page declares its language in the front matter:

```yaml
lang: zh            # "en" (default) or "zh"
nav_key: home       # which navbar item to highlight: home / publications / blog
alt_url: /          # the same page in the other language (used by the switcher + hreflang)
```

### Adding translated text

Translation is data-driven: English is the base value, and the Chinese version is the same key
with a `_zh` suffix. `_includes/i18n/t.html` picks the right one and silently falls back to English
when a `_zh` value is missing.

```yaml
# _data/profile.yml
- name: Tsinghua University
  name_zh: 清华大学
  position: M.Eng.
  position_zh: 工程硕士
```

```liquid
{% include i18n/t.html obj=site.data.profile key='name' %}
```

UI strings (buttons, headings, date formats, footer) live in `_data/i18n.yml`, data-driven content
lives next to its English original:

| Content | File | Bilingual keys |
|---|---|---|
| Profile, education, experience, awards | `_data/profile.yml` | `name_zh`, `position_zh`, `date_zh`, `short_bio_zh` |
| Navbar labels / URLs | `_data/navigation.yml` | `name_zh`, `url_zh` |
| Footer | `_data/display.yml` | `footer_text_zh` |
| News | `_news/*.md` | `title_zh` |
| Publications | `_publications/**/*.md` | `title_zh`, `pub_zh`, `abstract_zh`, `links_zh` |
| Blog posts | `_posts/*.md` | `title_zh` (post bodies keep their own language, marked with `lang:`) |

So to translate a news item you only edit one file — no duplicated collection entries.
