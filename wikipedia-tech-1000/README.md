# Wikipedia test dataset: 1,000 claims on technology

A dataset of 1,000 claims about technology topics. Each claim is a short passage taken from English
[Wikipedia](https://en.wikipedia.org): the first paragraph of an article, 25 to 125 words long.
Unlike the article datasets in this repo, it is not a stand-in for pipeline input but for the claims the
pipeline infers. It was made for developing [`docs-to-map`](https://github.com/echo-observatory/docs-to-map),
which maps inferred claims: a list of short texts, with ids, on related topics, large enough to embed, map
and cluster. The claims have only an id and a text, plus their source; they have no actor and are not in
the form of inferred claims.
The dataset is intended **for technical testing only**. It is not a representative sample of
Wikipedia or of technology topics.

## Contents

| File | Description |
|---|---|
| `claims.jsonl` | One claim per line (UTF-8 JSON), see fields below |
| `claims.csv` | The same records as a table, text included |
| [`index.md`](index.md) | Human-readable list of the source articles with links |

Fields:

- `id`: sequential id (1-1000, in order of page views, most viewed first)
- `title`: title of the Wikipedia article
- `url`: link to the article
- `category`: the Wikipedia category the article was found through (empty for 30 articles whose title was
  redirected)
- `word_count`: number of words in `text`, counted by splitting on whitespace
- `views_60d`: the article's page views over the 60 days before collection
- `license`, `license_url`: CC BY-SA 4.0 for every passage
- `attribution`: a ready-to-use credit line for the passage
- `text`: the claim: the first paragraph of the article's lead section, as plain text

About 66,500 words in total: 25 to 125 words per claim (median 63). The articles were found through
337 categories; the most frequent are artificial intelligence, consumer electronics, audio engineering,
acoustics and internet terminology.

## Source and modifications

The passages were collected through the Wikipedia API in November 2026. Candidate articles were found by
walking a set of technology-related categories on English Wikipedia and their subcategories, such as
computing, the internet, consumer electronics, telecommunications, energy technology, robotics, medical
equipment and tools. Lists, timelines, glossaries and disambiguation pages were left out. For each article,
the first paragraph of the lead section was kept if it had 25 to 125 words. The 1,000 passages from the most
viewed articles were kept, so that well-known topics are favoured over highly specialised ones.

The first paragraph was converted to plain text. Its wording was not changed or cleaned: passages may contain
pronunciations, alternative names in brackets and other features of Wikipedia's writing style. Because the
articles were selected through Wikipedia's category tree, a few of them are only loosely related to
technology.

## Licence

The text comes from Wikipedia and is licensed under the
[Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
This dataset is released under the same licence.

You may copy, modify and redistribute it, including commercially, on two conditions:

- **Attribution:** credit Wikipedia and its contributors, and link to the source article. The `url` and
  `attribution` fields contain this information for every passage.
- **ShareAlike:** if you distribute a modified version, you must release it under CC BY-SA 4.0 or a
  compatible licence.

Each article's author history is available from its "View history" page on Wikipedia.

### Attribution

If you reuse or modify this dataset or the passages in it, please credit them like this:

> Passages from English Wikipedia (https://en.wikipedia.org), by Wikipedia contributors, licensed under
> CC BY-SA 4.0. First paragraphs of articles, converted to plain text. See each passage's `url` for the
> original article and its authors.

## Disclaimer

The passages are taken as published at the time of collection. They have not been fact-checked and may
contain errors or outdated information. The current version of an article can be different. The dataset is
provided as is, without warranty.
