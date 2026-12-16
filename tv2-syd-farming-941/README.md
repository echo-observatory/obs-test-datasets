# TV SYD: farming (941 articles)

941 Danish (`da-DK`) articles from TV SYD that contain a word starting with "landbrug" (farming, agriculture) anywhere in their headline, standfirst or body, for translation testing. The set contains 189,593 body words (0–1,842 per article; median 172), published from 2010-01-05 to 2020-02-05. It contains Danish source text only, not English reference translations. It is a test fixture, not a representative sample of Danish news.

## Selection

The selection was automatic, with no hand-picking:

- every TV SYD article in the source corpus whose headline, standfirst or body text matches `landbrug*` (case ignored, at the start of a word), which also covers compounds such as "landbrugsstøtte";
- wire articles (byline Ritzau) and records marked as partner material were left out.

Since the word may appear anywhere, many articles are about farming only in passing: local business, the environment, planning, politics or accidents that mention agriculture once. One article (`id` 11399) has an empty body: it matched on its standfirst, and the source corpus holds no body for it. 31 articles have fewer than 50 body words. They were kept.

## Files and fields

| File | Contents |
|---|---|
| `articles.jsonl` | UTF-8 JSON Lines, one full record per article, in publication-date order |
| `articles.csv` | UTF-8 overview with the same metadata but without `text` |
| [`index.md`](index.md) | Articles in date order, with links to the originals |
| [`LICENSE.md`](LICENSE.md) | CC BY 4.0 licence text |

The fields are those of [`tv2-syd-mixed-22`](../tv2-syd-mixed-22/README.md), without `topic`:

- `id`: article ID in the source corpus; the raw filename is `<id>.json`.
- `date`: publication date (`YYYY-MM-DD`), derived from the source timestamp in `Europe/Copenhagen`.
- `title`, `author`, `summary`: original Danish headline, byline, and standfirst, with whitespace normalized. Eight articles have no byline.
- `publisher`, `language`, `url`, `license`, `license_url`: source and attribution metadata. `url` is the original article URL supplied by the corpus.
- `text`: main article body, with paragraphs and subheadings separated by blank lines.
- `word_count`: whitespace-separated word count of `text`, excluding title and summary.

## Source and modifications

Source: Leon Derczynski and Claus Ladefoged (2020), *TV2 Regionerne News Corpus*, [doi:10.6084/m9.figshare.12382610](https://doi.org/10.6084/m9.figshare.12382610). All its articles come from TV SYD.

The text was extracted as for `tv2-syd-mixed-22`, and the same extraction reproduces that dataset's 22 texts exactly. The main HTML body blocks were converted to plain text in source order; paragraphs, subheadings and line breaks became blank-line-separated paragraphs. Inline link labels and quotations in the prose were kept; markup and link destinations were removed. HTML entities were decoded, and whitespace and Unicode were normalized. Separate layout blocks (including pull quotes, fact boxes, related links and media) and author contact fields were omitted. This is a main-text extraction, not a complete reproduction of every page element. The Danish wording has not been edited or modernized.

## Licence and attribution

The source corpus is released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Keep the article byline, TV SYD credit, original URL, licence and corpus citation with reused articles. Indicate that the text was extracted and converted to plain text, and note any further changes, including translation. No separately credited media assets are included.

Suggested attribution:

> “[Article title]” by [byline], TV SYD ([original URL]), CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Main article text extracted and converted to plain text from Derczynski and Ladefoged (2020), *TV2 Regionerne News Corpus*, https://doi.org/10.6084/m9.figshare.12382610.
