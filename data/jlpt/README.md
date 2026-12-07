# JLPT vocabulary lists (N5–N1)

CSV word lists used by onlinequicktool.com's JLPT vocabulary pages and flashcards.

| File | Words |
|------|------:|
| `n5.csv` | 684 |
| `n4.csv` | 640 |
| `n3.csv` | 1,730 |
| `n2.csv` | 1,812 |
| `n1.csv` | 3,423 |

Columns: `level, kanji, kana, romaji, meaning, pos, jmdict_seq` (UTF-8, comma-separated,
RFC 4180 quoting). `kanji` is empty for words normally written in kana. `pos` is a short
part-of-speech label taken from the word's JMdict entry; `jmdict_seq` links to that entry.
A word listed at two levels is kept at the easier one (4 words).

There have been no official JLPT vocabulary lists since the test changed in 2010. These are
Jonathan Waller's widely used lists — the same ones jisho.org uses — and are an educated
estimate of each level, not an official syllabus.

## Sources and licence

- **Word lists and English meanings:** Jonathan Waller, JLPT Resources,
  http://www.tanos.co.uk/jlpt/ — Creative Commons Attribution (CC BY).
- **JMdict sequence numbers and modernised spellings:** stephenmk,
  https://github.com/stephenmk/yomitan-jlpt-vocab — CC BY-SA 4.0.
- **Parts of speech:** JMdict, the Electronic Dictionary Research and Development Group
  (EDRDG), https://www.edrdg.org/jmdict/j_jmdict.html — CC BY-SA 4.0.
- **Romaji:** generated with WanaKana (MIT).

These files are a derivative of the above and are released under
**CC BY-SA 4.0** (see `LICENSE.txt`). If you reuse them, credit Jonathan Waller, stephenmk,
EDRDG and onlinequicktool.com, and share your changes under the same licence.
