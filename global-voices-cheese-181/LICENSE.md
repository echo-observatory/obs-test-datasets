# License

## Article texts

The article texts in `globalvoices_cheese_en_ccby.csv` (columns `title` and `text`) were written by the authors named in the `author` column and first published by [Global Voices](https://globalvoices.org). Global Voices publishes its own content under the **Creative Commons Attribution 3.0 Unported licence (CC BY 3.0)**.

- Licence summary: https://creativecommons.org/licenses/by/3.0/
- Full legal code: https://creativecommons.org/licenses/by/3.0/legalcode
- Global Voices republishing guidelines: https://globalvoices.org/about/global-voices-attribution-policy/

Only articles whose pages carry the Global Voices CC BY 3.0 notice were included. Articles that Global Voices republished from partner outlets, or that were first published elsewhere, were left out because they may be under other terms.

## Dataset compilation

The selection, cleaning and metadata (the CSV structure, the `word_count`, `cheese_mentions` and `attribution` columns, and `DATASET.md`) are also released under **CC BY 3.0**, so the whole dataset can be reused under one set of terms.

## How to give credit

CC BY requires you to credit the authors, link to the licence and say if you changed anything. Global Voices asks that reuse include the author's name and a link to the original story.

- **For each article** you republish or quote, use the ready-made line in the `attribution` column. For example:
  > This story by Melissa De León originally appeared on Global Voices on January 7, 2006: https://globalvoices.org/2006/01/07/cooking-up-the-world/
- **For the dataset as a whole** (for example in a paper or model card):
  > Global Voices "cheese" corpus: 181 English-language articles from Global Voices (https://globalvoices.org) by the authors listed in the dataset, licensed under CC BY 3.0. Compiled and converted to plain text in November 2026.

## Changes made to the original articles

- Converted from HTML to plain text: formatting, hyperlinks, embedded media and page navigation were removed.
- Images were not included. Their captions and photo credits remain in the text.
- Metadata columns were added. The wording of the articles was not edited.

## Things the licence does not cover

- **Images and other media** in the original articles often belong to other people and have their own licences. They are not part of this dataset.
- **Quoted material**: articles quote blogs, social media posts and other publications. Those quotes remain the work of their original authors.
- **No endorsement**: neither Global Voices nor the authors endorse this dataset or any work built on it.
- **Trademarks**: the Global Voices name and logo are not licensed under CC BY.

## Code

Any code in this repository is not covered by this file. If you add scripts, give them a separate software licence (for example MIT) in their own file.
