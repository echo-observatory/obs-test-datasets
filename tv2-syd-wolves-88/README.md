# TV SYD: wolves (88 articles)

88 Danish (`da-DK`) articles from TV SYD whose headline or standfirst contains a word starting with "ulv" (wolf), for translation testing. The set contains 17,029 body words (56–529 per article; median 177.5), published from 2010-02-15 to 2019-12-30. It contains Danish source text only, not English reference translations. It is a test fixture, not a representative sample of Danish news.

## Selection

The selection was automatic, with no hand-picking:

- every TV SYD article in the source corpus whose headline or standfirst matches `ulv*` (case ignored, at the start of a word);
- wire articles (byline Ritzau) and records marked as partner material were left out.

Most articles follow the return of wolves to Jutland: sightings, attacks on sheep, DNA tests, public meetings and wolf management. The query also matches words that are not about wolves, so about a dozen articles are on other topics: the place name Ulvemose (a wind-farm dispute in Varde), the street name Ulvevej, a viking play called "Ulvesommer", and the plant "ulvefod". They were kept.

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
- `title`, `author`, `summary`: original Danish headline, byline, and standfirst, with whitespace normalized. Two articles have no byline.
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
