# TV SYD: Danish-to-English translation test dataset

22 Danish (`da-DK`) articles from TV SYD, selected for document-level translation testing. The set contains 14,282 body words (259–1,308 per article; median 537.5), published from 2011-05-05 to 2020-01-19. It contains Danish source text only, not English reference translations. It is a test fixture, not a representative sample of Danish news.

## Selection

- **3 on data centres:** local business forecasts, waste-heat reuse, and Apple's cancellation of the Aabenraa project.
- **4 on automation:** industrial robots, job and workplace effects, and training for automation.
- **5 on west-coast power lines:** several stages of the dispute over overhead lines and underground cables.
- **10 other articles:** longer reporting on topics including archaeology, local development, road safety, culture, and politics. Nine have more than 700 body words.

The topic clusters give translators recurring names and terminology across documents. The longer pieces add context, dialogue, institutional vocabulary, numbers, and different writing styles. Shorter articles were kept when they added a distinct part of a story. The selection excludes wire bylines and records marked as partner material.

## Files and fields

| File | Contents |
|---|---|
| `articles.jsonl` | UTF-8 JSON Lines, one full record per article, in publication-date order |
| `articles.csv` | UTF-8 overview with the same metadata but without `text` |
| [`index.md`](index.md) | Articles grouped by topic, with links to the originals |
| [`LICENSE.md`](LICENSE.md) | CC BY 4.0 licence text |
| [`queries/`](queries/) | Search queries for the three topic clusters, at four lengths each (see [Queries](#queries)) |
| [`labels/`](labels/) | The names in each article that a translation must keep as written, labelled by hand, and the rules they were labelled by (see [Name labels](#name-labels)) |

- `id`: article ID in the source corpus; the raw filename is `<id>.json`.
- `date`: publication date (`YYYY-MM-DD`), derived from the source timestamp in `Europe/Copenhagen`.
- `title`, `author`, `summary`: original Danish headline, byline, and standfirst, with whitespace normalized.
- `publisher`, `language`, `url`, `license`, `license_url`: source and attribution metadata. `url` is the original article URL supplied by the corpus.
- `topic`: editorial grouping for this test set, not a source tag.
- `text`: main article body, with paragraphs and subheadings separated by blank lines.
- `word_count`: whitespace-separated word count of `text`, excluding title and summary.

## Queries

`queries/` holds a search query for each topic cluster, for tools that start from a corpus's query, such as the topic anchor and the article filter. Each topic has four queries of different lengths, named `<topic>-<n>.txt`: `n` is the number of alternatives joined by `OR` (`1`, `3` or `6`), or `full`. Every alternative of a shorter query is also in the longer ones, so between two queries of a topic only the length changes.

The syntax is that of the ECHOlive query files: `AND` and `OR` in capitals, parentheses, `"phrases"`, and `*` wildcards at either end of a word. The full data-centre query is the one the actor-statement extraction MVP filtered on, a query developed on a real corpus. The power-line and automation queries were written in its style for this test set and were never used on a real corpus: they fit these articles, but don't stand for a developed query. In a first test of the topic anchor, the one-word `power-lines-1` (`*elmast*`) gave an anchor about telecom masts, and `automation-1` one about algorithmic decision-making rather than robots in production. For queries developed on real corpora, see [`queries/`](../queries/) at the top of this repository. The vault's query compiler doesn't accept a wildcard at the start of a word, so these queries are for the pipeline's tools, not for fetching articles.

Articles matched, in the title, standfirst or body, by ECHOlive's matching rules (wildcards, any case):

| Topic | Articles | `-1` | `-3` | `-6` | `-full` | Alternatives in `-full` |
|---|---:|---:|---:|---:|---:|---:|
| `data-centres` | 3 | 2 | 3 | 3 | 3 | 9 |
| `power-lines` | 5 | 5 | 5 | 5 | 5 | 10 |
| `automation` | 4 | 4 | 4 | 4 | 4 | 9 |

No query matches an article of another topic or of the other reporting. `data-centres-1` (`*datacenter*`) misses 130486, which uses only the plural forms *datacentre* and *datacentrene*.

## Name labels

`labels/names.jsonl` holds the names that a translation must keep exactly as written: 177 labels in the 22 articles, 61 persons and 116 organisations. They were labelled by hand in the title and the text of each article, to measure how many of them a translation tool finds and keeps. [`labels/labelling-rules.txt`](labels/labelling-rules.txt) gives the rules. Places are not labelled.

The file has one record per article:

- `file`, `id`: the article, as the name of its file (`articles.jsonl`) and its `id` there.
- `text_sha256`: SHA-256 of the article's `text` in UTF-8, as it was when labelled. Labels count only while the text is unchanged.
- `labelled`: `true` when the whole article has been gone through.
- `names`: the labels, each `{"name", "kind"}`. `kind` is `person` or `organisation`.

A label is a string, not a position: it stands for every place where that string is in the article's title and text.

## Source and modifications

Source: Leon Derczynski and Claus Ladefoged (2020), *TV2 Regionerne News Corpus*, [doi:10.6084/m9.figshare.12382610](https://doi.org/10.6084/m9.figshare.12382610). This subset uses articles from TV SYD.

The main HTML body blocks were converted to plain text in source order. Inline link labels and quotations in the prose were kept; markup and link destinations were removed. HTML entities were decoded, and whitespace and Unicode were normalized. Separate layout blocks (including pull quotes, fact boxes, related links and media) and author contact fields were omitted. This is a main-text extraction, not a complete reproduction of every page element. The Danish wording has not been edited or modernized.

## Licence and attribution

The source corpus is released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Keep the article byline, TV SYD credit, original URL, licence and corpus citation with reused articles. Indicate that the text was extracted and converted to plain text, and note any further changes, including translation. No separately credited media assets are included.

Suggested attribution:

> “[Article title]” by [byline], TV SYD ([original URL]), CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Main article text extracted and converted to plain text from Derczynski and Ladefoged (2020), *TV2 Regionerne News Corpus*, https://doi.org/10.6084/m9.figshare.12382610.
