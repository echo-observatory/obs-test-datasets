# obs-test-datasets
Test datasets for observatory purposes

## Datasets

| Folder | Source | Articles | Words | Dates | Licence |
|---|---|---|---|---|---|
| [`wikinews-piracy-30`](wikinews-piracy-30/README.md) | English Wikinews, hand-picked on piracy, file sharing and DRM | 30 | 29,784 | 2004–2021 | CC BY 2.5 / public domain |
| [`wikinews-quote-rich-100`](wikinews-quote-rich-100/README.md) | English Wikinews, hand-picked on science, technology and culture; every article quotes named people | 100 | 97,182 | 2005–2025 | CC BY 2.5 / CC BY 4.0 |
| [`wikinews-repeated-claims-iran-nuclear-59`](wikinews-repeated-claims-iran-nuclear-59/README.md) | English Wikinews on Iran's nuclear programme, picked so the same actors restate the same positions across articles | 59 | 23,504 | 2005–2025 | CC BY 2.5 / CC BY 4.0 |
| [`global-voices-cheese-181`](global-voices-cheese-181/README.md) | Global Voices (English), site search for "cheese" | 181 | 197,457 | 2006–2026 | CC BY 3.0 |
| [`global-voices-cheese-8`](global-voices-cheese-8/README.md) | 8 articles of `global-voices-cheese-181`, picked to cover different situations; quick to run | 8 | 6,190 | 2008–2025 | CC BY 3.0 |
| [`tv2-syd-translation-22`](tv2-syd-translation-22/README.md) | TV SYD (Danish), longer reporting and technology story clusters for Danish-to-English translation | 22 | 14,282 | 2011–2020 | CC BY 4.0 |

Each folder documents how its articles were selected and how to credit them.
The Global Voices search matches "cheese" anywhere in a post, so many of its articles are not about cheese.

## Queries

[`queries/`](queries/) holds search queries the team developed and used on real corpora, for tools that start from a corpus's query, such as the topic anchor. They come with no articles. Each is cut to shorter lengths: `<topic>-<n>.txt` keeps the first `n` alternatives joined by `OR`, and `<topic>-full.txt` is the query as developed.

| Topic | Alternatives in `-full` | Shorter versions |
|---|---:|---|
| `atomkraft` | 3 | `-1` |
| `lynetteholm` | 6 | `-1`, `-3` |

Queries that go with a dataset's articles are in that dataset's folder, e.g. [`tv2-syd-mixed-22/queries/`](tv2-syd-mixed-22/README.md#queries).
