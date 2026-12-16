# academic-style

A Zola theme for academic personal sites. Bilingual from the start, built from
blocks you can reorder, and with no JavaScript, Node or CSS framework: only
Zola, Tera templates and Sass compiled by Zola.

![Screenshot](screenshot.png)

- Home page made of blocks: profile, news, summaries of any section, free text, contact.
- Section layouts for publications, talks, posts, project cards and timelines (teaching, experience).
- English and Spanish built in; add any other language with a few lines of TOML.
- Pages without a translation still appear in other languages, marked with their original language.
- Your own name highlighted in author lists, BibTeX blocks, link rows with discreet icons.
- A soft tinted band behind the header, the profile or page title, and the footer.
- Project and paper pages (title, authors with affiliations, link buttons, teaser, BibTeX) at any URL, in any language.
- Formulas rendered to MathML at build time, with no JavaScript in the browser.
- Light and dark mode following the system, responsive down to small phones.
- Bundled fonts (Newsreader and Source Sans 3) served from your site, or system fonts.

Requires **Zola 0.23.6 or newer** (Tera 2).

## Try the demo

The repository is itself a demo site:

```sh
zola serve
```

## Install

```sh
cd your-site
git submodule add https://github.com/ivannpy/academic-style.git themes/academic-style
```

In your `zola.toml`:

```toml
theme = "academic-style"
compile_sass = true          # required: the stylesheets are Sass
default_language = "en"

[languages.es]               # or any other language code

[extra]
name = "Your Name"
avatar = "img/me.jpg"        # inside static/
author_names = ["Your Name", "Y. Name"]
social = [
  { type = "email", url = "mailto:you@example.org" },
  { type = "googlescholar", url = "https://scholar.google.com/citations?user=..." },
  { type = "github", url = "https://github.com/you" },
]
```

The demo `zola.toml` lists every option with comments, and `theme.toml`
documents the defaults.

## Content

```
content/
  _index.md              home page (English)
  _index.es.md           home page (Spanish)
  publications/
    _index.md            extra.layout = "publications"
    _index.es.md
    my-paper.md
    my-paper.es.md       optional translation
  talks/                 extra.layout = "talks"
  projects/              extra.layout = "cards"
  teaching/              extra.layout = "timeline"
  blog/                  extra.layout = "posts"
```

Every first-level section appears in the menu, ordered by `weight`. Hide one
with `extra.in_nav = false`, or rename its menu entry with `extra.nav_title`.

Each language needs its own `_index.<lang>.md` for every section (Zola
requirement). Pages do not: an untranslated page is shown in the other
language with a small marker, unless you set `language_fallback = false`.

### Home page

The body of `content/_index.md` is your biography. The front matter holds the
rest and the list of blocks, in display order:

```toml
+++
title = "Your Name"
description = "One sentence for search engines and link previews."

[extra]
role = "Postdoctoral researcher"
affiliations = [{ name = "Lab, University", url = "https://..." }]
interests = ["Topic one", "Topic two"]
education = [{ degree = "PhD in ...", institution = "...", year = "2024", note = "Thesis: *Title*" }]   # note is optional, Markdown
address = "Office 1.23  \nUniversity"
news = [{ date = 2026-11-30, text = "Markdown **allowed**." }]

[[extra.blocks]]
type = "profile"

[[extra.blocks]]
type = "news"
limit = 5

[[extra.blocks]]
type = "section"
path = "publications"
title = "Selected publications"   # optional, defaults to the section title
featured = true                    # only pages with extra.featured = true
limit = 5                          # optional

[[extra.blocks]]
type = "text"
title = "Students"
body = "Markdown text."

[[extra.blocks]]
type = "contact"
+++

Your biography in Markdown.
```

If a translated home page has no `blocks`, the default language's blocks are
used.

### Section layouts

Set in the section's `_index.md`:

```toml
[extra]
layout = "publications"   # publications | talks | posts | cards | timeline
group_by = "year"         # year | type | none (publications and talks)
types = ["journal", "conference", "preprint"]   # order of groups with group_by = "type"
```

A page's own content makes its title a link to a detail page; without content
the title is plain text (or links to `extra.url` if set).

**Publication** (`publications/my-paper.md`):

```toml
+++
title = "Paper title"
date = 2026-07-01                # used for sorting and the year
description = "One sentence."

[extra]
authors = ["Your Name", "Coauthor"]
venue = "Journal or conference"
type = "journal"                 # journal | conference | workshop | preprint | thesis | book | other
featured = true
note = "Best paper"              # short highlight after the venue
links = [
  { type = "pdf", url = "..." },
  { type = "code", url = "..." },
  { label = "Blog post", url = "...", icon = "blog" },
]
bibtex = """
@article{...}
"""
+++

Abstract and anything else, in Markdown.
```

**Talk**: `title`, `date`, `extra.event`, `extra.location`, `extra.links`.

**Post**: `title`, `date`, `description`; `extra.show_reading_time = true`
adds the reading time.

**Project card**: `title`, `description`, `weight`, `extra.image`,
`extra.image_alt`, `extra.tags`, `extra.links`, `extra.url`.

**Timeline** entries live in the section front matter:

```toml
[extra]
layout = "timeline"
entries = [
  { title = "Course name", organization = "University", url = "...", location = "Role", start = "2021", end = "2024", description = "Markdown." },
]
```

Leave `end` out for something ongoing ("2021–present").

### Link and social types

`type` chooses the icon and the translated label: `pdf`, `code`, `slides`,
`video`, `poster`, `dataset`, `doi`, `arxiv`, `project`, `website`, `blog`,
`cv`, `rss`, `email`, and the services `github`, `gitlab`, `codeberg`,
`orcid`, `googlescholar`, `researchgate`, `semanticscholar`, `dblp`,
`linkedin`, `bluesky`, `mastodon`, `x`, `youtube`, `huggingface`, `kaggle`,
`zenodo`, `osf`, `stackoverflow`, `inspire`, `zotero`, `figshare`, `threads`,
`instagram`. Add `label` to override the text and `icon` to use another icon.

The `email` icon can point at any URL, not only `mailto:`. With
`url = "/contact"`, for example a server redirect to `mailto:`, the address
stays out of the HTML.

`url` can also differ per language, for example a CV in each language:

```toml
social = [
  { type = "cv", url = { en = "/cv-en.pdf", es = "/cv-es.pdf" } },
]
```

A language not listed uses the default language's link. This works for
`social`, page `links` and `menu` entries.

### Figures in Markdown

```
{{ <as.figure src="plot.png" alt="..." caption="Figure 1. ..." /> }}
```

`src` can be a list to put several images side by side
(`src={["a.png", "b.png"]} alt={["...", "..."]}`), and `.mp4` or `.webm` files
are shown as videos. A bare file name is looked up next to the page.

## Project and paper pages

Any page can use `template = "paper.html"` to get a project page in the style
of the Academic Project Page Template: centred title, authors with numbered
affiliations, venue, link buttons, a teaser image or video, the text, and a
BibTeX block. Put the page in a folder with its images and choose its URL with
`path`:

```
content/publications/my-paper/
  index.md        # path = "my-paper"
  index.es.md     # path = "es/my-paper"
  teaser.webp
```

```toml
+++
title = "Paper title"
date = 2026-12-01
template = "paper.html"
path = "my-paper"            # example.org/my-paper/

[extra]
authors = [
  { name = "Your Name", url = "https://...", affiliations = [1], star = true,
    email = "you@example.org" },   # corresponding author
  { name = "Co-author", affiliations = [1, 2], star = true },
]
affiliations = [
  { name = "University A", url = "https://..." },
  "Institute B",               # or a plain string, without a link
]
star = "Equal contribution"
venue = { name = "NeurIPS 2026", url = "https://neurips.cc" }   # or a plain string
links = [ { type = "pdf", url = "..." }, { type = "code", url = "..." } ]
teaser = "teaser.webp"       # image or .mp4/.webm
teaser_alt = "..."
teaser_caption = "..."
bibtex = """@inproceedings{...}"""
footer = "© 2026 The authors."
+++
```

The page looks like a site of its own: it has no site name, menu, back link or
feed, the browser tab shows only its title, and the language switch only offers
its own translations. The rest of your site still links to it from the
section's list. `footer = "..."` (Markdown) adds a line to its footer.

An author with `email` or `contact` is a corresponding author, marked with †.
With `email`, the line under the affiliations shows the address as a `mailto:`
link. With `contact` (a URL, or one per language), it shows the author's name
linked to that URL, and the address never appears in the HTML. Point it, for
example, at a server redirect to `mailto:` so that scrapers reading the HTML
don't find it. If both are set, `contact` wins.

Authors can also be plain strings, as in the publications list. Each language
is a separate file, so the page can be translated like any other.

## Formulas

Formulas are written in LaTeX and turned into MathML after `zola build` by
[math-core](https://github.com/tmke8/math-core) (`cargo install math-core-cli`),
so the browser needs no JavaScript. They use the bundled STIX Two Math font.

Inline, write the formula as code with dollar signs, so Markdown leaves the
backslashes alone:

```
Let `$x_0 \in \mathbb{R}^{H \times W}$` be a field.
```

For a displayed formula, use the `as.math` component:

```
{% <as.math> %}
\mathcal{L} = \sum_{t=1}^{T} \lVert \hat{x}_t - x_t \rVert_2^2
{% </as.math> %}
```

Then convert the built site:

```sh
zola build
mathcore -r -q \
  --inline-open '<code>$' --inline-close '$</code>' \
  --block-open '<div class="as-math-tex">' --block-close '</div>' \
  public/
```

Without that step the LaTeX is shown as code, so nothing breaks. Any inline
code that starts with `$` is treated as a formula; write shell variables such
as `$HOME` without the dollar or inside a code block. Inside `as.math`, write
`\lt` and `\gt` instead of `<` and `>`.

## Languages

English and Spanish interface strings are built in. To use another language,
declare it and add its strings; anything missing falls back to English:

```toml
[languages.fr]

[extra.i18n.fr]
interests = "Centres d'intérêt"
education = "Formation"
news = "Actualités"
see_all = "Tout voir"
```

The same table changes a built-in string, e.g. `[extra.i18n.es] news = "Noticias"`.
All keys are in `templates/components/i18n.html`.

Dates are written with each language's conventions ("14 March 2026",
"14 de marzo de 2026"). To pick a regional variant, use
`date_locales = { en = "en-US" }`; to change the pattern, use `date_formats`
with [UTS-35](https://unicode.org/reports/tr35/tr35-dates.html) patterns, where
text between single quotes is literal:

```toml
[extra]
date_formats = { en = { day = "MMMM d, y" }, de = { day = "d. MMMM y" } }
```

The styles are `year`, `short` (news), `month` and `day`.

The default language can be any of them: set `default_language = "es"` and
name the files `_index.md` (Spanish) and `_index.en.md` (English).

## Customising

- **Colours**: add your own stylesheet and override the CSS custom properties.
  For example, `sass/custom.scss` in your site:

  ```scss
  :root { --as-accent: #8a3b12; }
  @media (prefers-color-scheme: dark) { :root { --as-accent: #e0a27c; } }
  ```

  and in `zola.toml`: `stylesheets = ["custom.css"]` under `[extra]`. The
  properties are `--as-accent`, `--as-paper`, `--as-ink`, `--as-muted`,
  `--as-rule`, `--as-soft`, and `--as-tint` / `--as-tint-rule` for the soft band
  behind the header, page titles and footer.
- **Content-Security-Policy**: the theme has no inline `<style>`, `<script>` or
  `style=""`, and loads nothing from other domains, so a strict policy works:
  `default-src 'self'; script-src 'none'; object-src 'none'; base-uri 'self'`.
  If you add analytics from another domain, allow that host. Syntax highlighting
  writes `style=""` by default; use classes instead and link the generated file:

  ```toml
  [markdown.highlighting]
  style = "class"
  theme = "catppuccin-mocha"

  [extra]
  stylesheets = ["giallo.css"]
  ```
- **Icons**: all icons are symbols in one cached file,
  `static/academic-style/icons.svg`. To add one, add a
  `<symbol id="name" viewBox="0 0 24 24">` there and its name to the list in
  `templates/components/icons.html`.
- **Fonts**: `fonts = "system"` drops the bundled fonts.
- **Extra tags in `<head>`** (analytics...): create `templates/base.html` in
  your site:

  ```
  {% extends "academic-style/templates/base.html" %}
  {% block head_extra %}<link rel="stylesheet" href="/extra.css">{% endblock head_extra %}
  ```

  Other blocks: `header`, `content`, `footer`, `body_extra`.
- **Footer**: `footer = { en = "...", es = "..." }` adds a line; `show_credits = false`
  removes the credits.

## Licence

MIT, see [LICENSE](LICENSE). Bundled fonts and icons keep their own licences,
listed in [THIRD-PARTY.md](THIRD-PARTY.md).
