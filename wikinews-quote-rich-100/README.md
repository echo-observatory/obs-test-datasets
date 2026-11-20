# Wikinews test dataset: science, technology and culture, with many quotes.

A dataset of 100 English-language news articles published on [Wikinews](https://en.wikinews.org)
between 2005 and 2025, on science, technology, the environment, space and culture (music, television,
film, the arts, the internet). The articles were manually curated to be quote-rich: each one quotes or
reports the positions of named people. The dataset is intended **for technical testing only**
(pipelines, parsers, NLP and machine-learning prototypes). It is not a representative sample of news
coverage.

## Contents

| File | Description |
|---|---|
| `articles.jsonl` | One article per line (UTF-8 JSON), see fields below |
| `articles.csv` | Overview table (id, date, title, word count, quote count, licence, URL, lead) |
| `index.md` | Human-readable list of the articles with links |

Fields in `articles.jsonl`:

- `id`: sequential id (1-100, in date order)
- `page_id`, `rev_id`: Wikinews page and revision ids
- `title`, `date` (publication date, YYYY-MM-DD), `url`
- `license`: licence of this article (see below)
- `categories`: Wikinews categories
- `sources`: the external sources cited by the article (url, title, publisher, date, when available)
- `lead`: first paragraph
- `text`: plain-text body of the article
- `word_count`, `quote_count`: simple counts computed on `text` (`quote_count` counts quoted
  passages of at least 25 characters)

About 97,000 words in total: 401 to 6,958 words per article (median 608), with 3 to 75 quoted
passages (median 7). Roughly two thirds of the articles are about science, technology and the
environment and one third about culture. Most were published between 2006 and 2009.

## Source and modifications

The articles come from the English Wikinews database dump of 1 May 2026, the site's final state
(Wikinews was closed and made read-only on 4 May 2026). Each article's original page, with its full
history and list of authors, is at its `url`.

The articles were modified as follows: the wiki markup was converted to plain text; images, templates,
category links and the "Sources", "Related news" and "External links" sections were removed from the
text; and metadata (date, categories, cited sources, counts) was extracted into separate fields. The
wording of the articles was not changed.

## Licence

All articles are works of the **Wikinews contributors**, licensed under Creative Commons Attribution
licences that depend on their publication date:

- **97 articles** (published 2005 to 2023): [Creative Commons Attribution 2.5 Generic (CC BY 2.5)](https://creativecommons.org/licenses/by/2.5/)
- **3 articles** (published in 2025): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

The `license` field gives the licence of each article. The dataset as a whole (selection, formatting
and extracted metadata) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The `sources` field only lists bibliographic references (titles and URLs) to third-party articles.
Their content is not included and remains under its owners' copyright.

### Attribution

If you reuse or modify this dataset or the articles in it, please credit them like this:

> Articles by Wikinews contributors (https://en.wikinews.org), licensed under CC BY 2.5 or CC BY 4.0
> (see each article's `license` field). Converted to plain text. See each article's `url` for the
> original and its authors.

Keep each article's `url` and `license` with any copy of it, and say that the text was modified, as
described above (and describe any further changes you make).

## Disclaimer

The articles reflect what Wikinews reported at the time they were published. Some statements may be
outdated, and they were not checked for this dataset. The dataset is provided as is, without warranty.
