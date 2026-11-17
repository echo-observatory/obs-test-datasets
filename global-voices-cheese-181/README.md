# Global Voices "cheese" corpus

English-language news articles from [Global Voices](https://globalvoices.org) that match the site search for "cheese", filtered for licence, authorship and length. Collected on 2026-11-17.

## At a glance

| | |
|---|---|
| Articles | 181 |
| Total words | 197,457 |
| Words per article | min 213, median 940, mean 1091, max 4596 |
| Date range | 2006-01-07 to 2026-01-20 |
| Distinct authors | 84 |
| Language | English |
| Licence | CC BY 3.0 (see [LICENSE.md](LICENSE.md)) |
| Files | `globalvoices_cheese_en_ccby.csv` (UTF-8, all fields quoted, one row per article); `articles.jsonl`, the same records with the columns as string fields, one article per line, which keeps line breaks inside texts safe from line-ending conversion |

## Columns

| Column | Description |
|---|---|
| `id` | Global Voices (WordPress) post ID |
| `url` | Link to the original article |
| `title` | Article title |
| `author` | Byline as shown on Global Voices |
| `date` | Publication date (YYYY-MM-DD) |
| `language` | Always `en` |
| `license`, `license_url` | CC BY 3.0 |
| `attribution` | Ready-to-use credit line in the form Global Voices asks for |
| `text` | Article body as plain text, HTML removed, paragraphs separated by blank lines |

## How the data was selected

1. All 285 posts returned by the Global Voices WordPress API for the search term "cheese" (same results as https://globalvoices.org/?s=cheese).
   - Removed 15: not CC BY Global Voices content (republished from a partner outlet or originally published elsewhere)
   - Removed 6: no individual author (desk, guest or collective account)
   - Removed 81: too short (< 200 words)
   - Removed 2: not English (stop-word check)
2. 181 articles remain.

Notes:

- **English**: all articles come from the English edition (globalvoices.org); a simple stop-word check confirmed every kept text is English. Quotations in other languages may appear inside articles.
- **Licence**: every kept article page carries the Global Voices CC BY 3.0 notice. Articles that say they were republished from partner outlets, or first published elsewhere, were excluded, since Global Voices only licenses its own content under CC BY.
- **Author**: articles posted under institutional accounts (Global Voices, Guest Contributor, RuNet Echo, Akhal-Tech Collective) were excluded. A few kept bylines are pseudonyms or usernames (e.g. "Senor Pablo", "Karlo"), as published by Global Voices.
- **Length**: articles under 200 words were excluded; these were mostly very short early blog-roundup posts.
- The site search matches "cheese" anywhere in a post, including blog names (e.g. the Barbadian blog *Cheese-on-bread!*, often quoted in Caribbean roundups) and photo captions. Many articles are therefore not about cheese (see the mention counts below).
- `text` includes image captions and photo credits as they appear in the article. Images themselves are not included (they often have separate licences).

## Cheese mentions

Mentions are words starting with "chees" (cheese, cheeses, cheesy…), case-insensitive, counted in title and text.

| Mentions | Articles |
|---|---|
| 0 (word not in title or text; matched elsewhere, e.g. tags) | 14 |
| 1 | 117 |
| 2–4 | 40 |
| 5–9 | 9 |
| 10 or more | 1 |

## Articles per year

| Year | Articles |
|---|---|
| 2006 | 29 |
| 2007 | 22 |
| 2008 | 14 |
| 2009 | 36 |
| 2010 | 11 |
| 2011 | 11 |
| 2012 | 9 |
| 2013 | 5 |
| 2014 | 6 |
| 2015 | 7 |
| 2016 | 8 |
| 2017 | 2 |
| 2018 | 3 |
| 2019 | 3 |
| 2020 | 4 |
| 2021 | 2 |
| 2022 | 3 |
| 2023 | 2 |
| 2025 | 3 |
| 2026 | 1 |

## Most frequent authors

| Author | Articles |
|---|---|
| Janine Mendes-Franco | 27 |
| Melissa De León | 21 |
| Veronica Khokhlova | 7 |
| Amira Al Hussaini | 6 |
| Juliana Rincón Parra | 6 |
| Salam Adil | 5 |
| Ayesha Saldanha | 5 |
| Eduardo Avila | 4 |
| Kevin Rothrock | 4 |
| Mong Palatino | 3 |

## Articles most about cheese

| Mentions | Title | Date |
|---|---|---|
| 13 | [Eat Your Heart Out, Boston Tea Party. This Is How Russia Destroys Food.](https://globalvoices.org/2015/08/11/eat-your-heart-out-boston-tea-party-this-is-how-russia-destroys-food/) | 2015-08-11 |
| 8 | [A favourite Nepali hard cheese finds favour with canines](https://globalvoices.org/2019/11/24/a-favourite-nepali-hard-cheese-finds-favour-with-canines/) | 2019-11-24 |
| 7 | [Don't go near the sea on Good Friday, and other Caribbean Easter traditions](https://globalvoices.org/2006/04/15/dont-go-near-the-sea-on-good-friday-and-other-caribbean-easter-traditions/) | 2006-04-15 |
| 7 | [How the Portuguese Influenced Indian Cuisine](https://globalvoices.org/2014/02/27/how-the-portuguese-influenced-indian-cuisine/) | 2014-02-27 |
| 7 | [Caribbean cooking in the time of COVID-19](https://globalvoices.org/2020/04/07/caribbean-cooking-in-the-time-of-covid-19/) | 2020-04-07 |
| 6 | [Ropa Vieja and Malanga, Guarapo de Piña, and Colita de Cuadril from across Latin America](https://globalvoices.org/2007/04/30/ropa-vieja-and-malanga-guarapo-de-pina-and-colita-de-cuadril-from-across-latin-america/) | 2007-04-30 |
| 6 | [‘It was the cow that built your school’: Mama Anna’s grassroots revolution on Mount Meru, Tanzania](https://globalvoices.org/2025/05/31/it-was-the-cow-that-built-your-school-mama-annas-grassroots-revolution-on-mount-meru-tanzania/) | 2025-05-31 |
| 5 | [Global Fusion: Creating Delicious Food One Meal at the Time!](https://globalvoices.org/2006/01/21/global-fusion-creating-delicious-food-one-meal-at-the-time/) | 2006-01-21 |
| 5 | [Colombia: The Tradition of Arepas in the Afternoon](https://globalvoices.org/2009/11/23/colombia-the-tradition-of-arepas-in-the-afternoon/) | 2009-11-23 |
| 5 | [Guatemala: Stories and Artisan Crafts from The Ixil Triangle](https://globalvoices.org/2009/12/14/guatemala-stories-and-artisan-crafts-from-the-ixil-triangle/) | 2009-12-14 |
