# Wikinews test dataset: Iran's nuclear programme, many repeated claims

A dataset of 59 English-language news articles published on [Wikinews](https://en.wikinews.org)
between 2005 and 2025 about the international dispute over Iran's nuclear programme. The dataset is
intended **for technical testing only** (pipelines, parsers, NLP and machine-learning prototypes),
in particular for tasks where the same actors restate the same positions across several news items.
It is not a representative sample of news coverage.

## How the articles were selected

The articles were selected because actors in the dispute (governments, officials, international
organisations) restate similar positions across multiple articles, either in direct quotes or in
reported speech. To find them, we first looked for positions that are commonly restated in this
dispute and searched for the sentences where an actor states one of them, using keyword patterns
and simple rules to identify who is speaking. The detections were then reviewed by hand. We kept only
articles in which at least one such position is restated by the same actor or side as in at least
two other articles of the corpus, so that the dataset is compact and each article contributes to the
repetition.

This was an exploratory selection, not a systematic annotation, and no annotations are included: the
positions, actors and their occurrences are deliberately left out so that they can be retrieved by
the systems being tested. The selection is neither exhaustive (other Wikinews articles also contain
restated positions) nor validated by a quality measure.

## Contents

| File | Description |
|---|---|
| `articles.jsonl` | One article per line (UTF-8 JSON), see fields below |
| `articles.csv` | Overview table (id, date, title, word count, quote count, licence, URL, lead) |
| `index.md` | Human-readable list of the articles with links |

Fields in `articles.jsonl`:

- `id`: sequential id (1-59, in date order)
- `page_id`, `rev_id`: Wikinews page and revision ids
- `title`, `date` (publication date, YYYY-MM-DD), `url`
- `license`: licence of this article (see below)
- `categories`: Wikinews categories
- `sources`: the external sources cited by the article (url, title, publisher, date, when available)
- `lead`: first paragraph
- `text`: plain-text body of the article
- `word_count`, `quote_count`: simple counts computed on `text` (`quote_count` counts quoted
  passages of at least 25 characters)

About 23,500 words in total: 87 to 1,715 words per article (median 325). Most articles were
published between 2006 and 2010.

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

- **58 articles** (published 2005 to 2013): [Creative Commons Attribution 2.5 Generic (CC BY 2.5)](https://creativecommons.org/licenses/by/2.5/)
- **1 article** (published in 2025): [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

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

The articles reflect what Wikinews reported at the time they were published, on a contested
political subject. Statements made by the actors are not facts, and the articles were not
fact-checked for this dataset. The dataset is provided as is, without warranty.
