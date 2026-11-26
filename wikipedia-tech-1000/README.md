# Wikipedia Technology-related Claims

A collection of 1,000 short passages about technology topics, taken from English Wikipedia. Each passage is the first paragraph of a Wikipedia article and is between 25 and 125 words long.

## Contents

The data is in `tech-claims.csv`, with one passage per row and these columns:

| Column | Description |
|---|---|
| `id` | Row number, 1–1000 |
| `title` | Title of the Wikipedia article |
| `url` | Link to the article |
| `category` | The Wikipedia category the article was found through (empty for 30 rows whose title was redirected) |
| `words` | Number of words in the passage, counted by splitting on whitespace |
| `views_60d` | Article page views over the 60 days before collection |
| `text` | The passage: the first paragraph of the article's lead section, as plain text |
| `license` | CC BY-SA 4.0 for every row |
| `attribution` | A ready-to-use credit line for the passage |

Passage length ranges from 25 to 125 words, with a median of 63.

## How it was made

The passages were collected through the Wikipedia API in November 2026. Candidate articles were found by walking a set of technology-related categories on English Wikipedia and their subcategories, such as computing, the internet, consumer electronics, telecommunications, energy technology, robotics, medical equipment and tools. Lists, timelines, glossaries and disambiguation pages were left out. For each article, the first paragraph of the lead section was kept if it had 25 to 125 words. The 1,000 passages from the most viewed articles were kept, so that well-known topics are favoured over highly specialised ones.

The text has not been cleaned or edited. Passages may contain pronunciations, alternative names in brackets and other features of Wikipedia's writing style. Because the articles were selected through Wikipedia's category tree, a few of them are only loosely related to technology.

The passages are taken as published at the time of collection. They have not been fact-checked and may contain errors or outdated information. The current version of an article can be different.

## License and attribution

The text comes from Wikipedia and is licensed under the [Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/). This dataset is released under the same license.

You may copy, modify and redistribute it, including commercially, on two conditions:

- **Attribution:** credit Wikipedia and its contributors, and link to the source article. The `url` and `attribution` columns contain this information for every passage.
- **ShareAlike:** if you distribute a modified version, you must release it under CC BY-SA 4.0 or a compatible license.

Each article's author history is available from its "View history" page on Wikipedia.
