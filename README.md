# obs-test-datasets
Test datasets for observatory purposes

Datasets come in two kinds: articles, which stand in for the pipeline's input documents, and claims, which stand in for the claims the pipeline infers from them.
Each folder documents how its data was selected and how to credit it.

## Datasets of articles

Each holds its articles in `articles.jsonl`.

| Folder | Source | Articles | Words | Dates | Licence |
|---|---|---|---|---|---|
| [`wikinews-piracy-30`](wikinews-piracy-30/README.md) | English Wikinews, hand-picked on piracy, file sharing and DRM | 30 | 29,784 | 2004–2021 | CC BY 2.5 / public domain |
| [`wikinews-quote-rich-100`](wikinews-quote-rich-100/README.md) | English Wikinews, hand-picked on science, technology and culture; every article quotes named people | 100 | 97,182 | 2005–2025 | CC BY 2.5 / CC BY 4.0 |
| [`wikinews-repeated-claims-iran-nuclear-59`](wikinews-repeated-claims-iran-nuclear-59/README.md) | English Wikinews on Iran's nuclear programme, picked so the same actors restate the same positions across articles | 59 | 23,504 | 2005–2025 | CC BY 2.5 / CC BY 4.0 |
| [`wikinews-tech-500`](wikinews-tech-500/README.md) | English Wikinews on technology, the 500 articles that cite the most sources | 500 | 202,052 | 2005–2026 | CC BY 2.5 / CC BY 4.0 |
| [`global-voices-cheese-181`](global-voices-cheese-181/README.md) | Global Voices (English), site search for "cheese" | 181 | 197,457 | 2006–2026 | CC BY 3.0 |
| [`global-voices-cheese-8`](global-voices-cheese-8/README.md) | 8 articles of `global-voices-cheese-181`, picked to cover different situations; quick to run | 8 | 6,190 | 2008–2025 | CC BY 3.0 |
| [`tv2-syd-mixed-22`](tv2-syd-mixed-22/README.md) | TV SYD (Danish), longer reporting and technology story clusters for Danish-to-English translation | 22 | 14,282 | 2011–2020 | CC BY 4.0 |
| [`tv2-syd-wolves-88`](tv2-syd-wolves-88/README.md) | TV SYD (Danish), headline or standfirst matching `ulv*` (wolf), for translation testing | 88 | 17,029 | 2010–2019 | CC BY 4.0 |
| [`tv2-syd-farming-941`](tv2-syd-farming-941/README.md) | TV SYD (Danish), any text matching `landbrug*` (farming), for translation testing | 941 | 189,593 | 2010–2020 | CC BY 4.0 |

The Global Voices search matches "cheese" anywhere in a post, so many of its articles are not about cheese.

## Datasets of claims

Each holds its claims in `claims.jsonl`.

| Folder | Source | Claims | Words | Dates | Licence |
|---|---|---|---|---|---|
| [`wikipedia-tech-1000`](wikipedia-tech-1000/README.md) | English Wikipedia, first paragraphs of the most viewed technology articles; for developing `docs-to-map` | 1,000 | 66,530 | collected 2026-11 | CC BY-SA 4.0 |
