# Wikinews test dataset: technology (500 articles)

A dataset of 500 English-language news articles about technology, published on
[Wikinews](https://en.wikinews.org) between 2005 and 2026: computing, the internet, software, consumer
electronics, video games, telecommunications, tech companies (Google, Microsoft, Apple, Yahoo...),
online services, and the law and business around them. The articles were picked for citing many
external sources, not for quoting people. The dataset is intended **for technical testing only**
(pipelines, parsers, retrieval, NLP and machine-learning prototypes). It is not a representative sample
of news coverage.

## Contents

| File | Description |
|---|---|
| `articles.jsonl` | One article per line (UTF-8 JSON), see fields below |
| `articles.csv` | Overview table (id, date, title, word count, quote count, licence, URL, lead) |
| [`index.md`](index.md) | Human-readable list of the articles with links |

Fields in `articles.jsonl`:

- `id`: sequential id (1-500, in date order)
- `page_id`, `rev_id`: Wikinews page and revision ids
- `title`, `date` (publication date, YYYY-MM-DD), `url`
- `license`: licence of this article (see below)
- `categories`: Wikinews categories
- `sources`: the external sources cited by the article, with `url`, `title`, `author`, `pub`
  (publisher), `date` and `lang`, as the article gives them: often empty, dates as written
  ("September 3, 2009"), languages as names or codes
- `lead`: first paragraph
- `text`: plain-text body of the article
- `word_count`, `quote_count`: simple counts computed on `text` (`quote_count` counts quoted
  passages of at least 25 characters)

About 202,000 words in total: 201 to 2,754 words per article (median 307). 2,088 citations from 966
publishers, 2 to 24 per article (median 3). 1,839 quoted passages, 0 to 43 per article (median 2);
90 articles have none. Most articles (430) were published between 2005 and 2011.

## Selection

The selection was automatic. Its criteria describe the curation strategy, and so the profile and
biases of the dataset; they are not guarantees about every article:

- articles tagged with technology categories (such as Computing, Software, Google, Microsoft,
  Apple Inc., Games), or with broader ones such as Internet and a lot of technology vocabulary;
- 200 to 3,000 words, with a lead paragraph, and text that converted well;
- at least 2 cited sources, keeping the 500 articles with the most;
- stories mainly about deaths, disasters and wars, and a few sensitive topics, were left out, though
  some articles still touch on them.

A few articles also appear in other datasets of this repo.

## Source and modifications

The articles come from the English Wikinews database dump of 1 May 2026, the site's final state
(Wikinews was closed and made read-only on 4 May 2026). Each article's original page, with its full
history and list of authors, is at its `url`.

The wiki markup was converted to plain text; images, templates, category links and the "Sources",
"Related news" and "External links" sections were removed; and metadata (date, categories, cited
sources, counts) was extracted into separate fields. The wording of the articles was not changed.
The cleaning was automatic and is not perfect: a few articles keep traces of markup (such as
`__NOTOC__`), a section heading, run-together paragraphs or invisible characters.

## Licence

All articles are works of the **Wikinews contributors**, licensed under Creative Commons Attribution
licences that depend on their publication date:

- **498 articles** (published 2005 to 2024): [Creative Commons Attribution 2.5 Generic (CC BY 2.5)](https://creativecommons.org/licenses/by/2.5/)
- **2 articles** (published in 2025 and 2026): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

The `license` field gives the licence of each article. The dataset as a whole (selection, formatting
and extracted metadata) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The `sources` field only lists bibliographic references (titles and URLs) to third-party articles.
Their content is not included and remains under its owners' copyright. Many of these links are old
and may no longer work.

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
