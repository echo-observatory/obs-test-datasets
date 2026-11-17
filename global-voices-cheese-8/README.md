# Global Voices "cheese", 8 articles

8 articles of [`global-voices-cheese-181`](../global-voices-cheese-181/README.md), picked to cover different situations for the pipeline, not for their topic. It is small enough to run again and again: about 8 minutes of Karaage with its default profile on an Apple M5 Pro.

- Articles: 8, from 2008-01-03 to 2025-05-31, by 7 authors
- Size: 37,500 characters, 6,190 words
- Language: English
- Licence: CC BY 3.0 (see [LICENSE.md](LICENSE.md))

## Articles

| Id | Date | Characters | Title | Why |
| --- | --- | --- | --- | --- |
| 36292 | 2008-01-03 | 1,282 | Caribbean: 2007 – The Year of Elections | The shortest article of the dataset: a blog roundup with almost no attributed speech. |
| 169881 | 2010-10-24 | 6,035 | Barbados: A Nation Mourns | With 172071: Barbadian bloggers on the death of their prime minister, 11 days apart, quoting the same blogs (Barbados Free Press, Barbados Underground, The Bajan Reporter), with name variants ("David Thompson", "Prime Minister David Thompson"). Claims across documents, and actor reconciliation. |
| 172071 | 2010-11-04 | 2,726 | Barbados: A Final Farewell | See 169881. |
| 483946 | 2014-08-06 | 4,865 | Putin Is Banning a Bunch of Western Imports. Russians Fear for Their Booze. | Political actors and organisations, several of them quoted. |
| 690473 | 2019-11-24 | 4,859 | A favourite Nepali hard cheese finds favour with canines | About cheese, with no quotations: mostly the text's own voice. |
| 726199 | 2021-01-11 | 8,181 | Bangladesh moves to revive production of muslin, fabric of legend | Bengali words, in a text that is not in Unicode NFC: normalisation, and words in another language. |
| 766250 | 2022-06-30 | 4,708 | Turkey's former mayor claims officials discovered hidden jellybean reserves | An emoji, outside the Basic Multilingual Plane: offsets in code points. A named politician's claims. |
| 834917 | 2025-05-31 | 4,844 | ‘It was the cow that built your school’: Mama Anna’s grassroots revolution on Mount Meru, Tanzania | A grassroots figure quoted at length, and a quotation in the title. |

## Files

- `articles.jsonl`: one article per line, sorted by date, with the columns of `global-voices-cheese-181` as fields, all strings: `id`, `url`, `title`, `author`, `date`, `language`, `license`, `license_url`, `attribution`, `text`.

The records are those of `global-voices-cheese-181` as committed, unchanged. JSONL escapes the line breaks inside texts, so a checkout can't change them, and texts keep `\n` line endings.

With Karaage:

```bash
karaage run --input articles.jsonl --output out/ --field published_at=date
```

## Licence and attribution

CC BY 3.0, like `global-voices-cheese-181`: see [LICENSE.md](LICENSE.md). Credit each article with its `attribution` field.
