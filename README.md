# Tares French Language Pack Source Notice

This folder contains generated French language-pack data for Tares.

## Files

- `words.txt`: Five-letter French words generated from the sources below.
- `pack.json`: French language-pack metadata, including the keyboard layout,
  word length, supported script, and commonness fallback data.
- `wordRanks.json`: French Practical-mode commonness scores derived from
  `wordfreq`.
- `topWords.json`: Suggested starting words generated from the French word list
  and rank data.
- `LICENSE-MPL-2.0.txt`: Mozilla Public License 2.0 license text.

## Word-List Sources

- Seed list: Hugo0/wordle French `fr_5words.txt`
  - https://github.com/Hugo0/wordle/blob/main/webapp/data/languages/fr/fr_5words.txt
- Hunspell dictionary: wooorm/dictionaries French dictionary
  - https://github.com/wooorm/dictionaries/tree/main/dictionaries/fr
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/fr/index.aff
  - https://github.com/wooorm/dictionaries/blob/main/dictionaries/fr/index.dic
- Original dictionary project: Grammalecte
  - https://grammalecte.net/

The French Hunspell dictionary is licensed upstream as MPL-2.0. Tares
distributes the French Hunspell-derived language-pack data under MPL-2.0.

## Frequency Source

`wordRanks.json` includes commonness scores derived from `wordfreq` 3.1.1:

- https://github.com/rspeer/wordfreq
- wordfreq code license: Apache-2.0
- wordfreq data license: Creative Commons Attribution-ShareAlike 4.0
  International and source-specific attribution requirements documented by the
  wordfreq project

## Tares Transformations

Generated on 2026-05-28 for Tares.

Tares expands lowercase French Hunspell stems with prefix and suffix rules,
filters to five-letter alphabetic words, filters to the configured French
language-pack letters, and merges those words with the Hugo0 French seed list.
Tares then filters wordfreq output to the French language-pack words, excludes
zero-frequency entries, normalizes remaining Zipf frequencies to a 0-100 score
within the pack, and rounds scores to four decimal places.

Generated output counts:

- `words.txt`: 4,486 words
- `wordRanks.json`: 4,096 ranked words
- `topWords.json`: 100 suggested opening words

## Distribution Note

When Tares distributes an app build containing this French language pack, the
generated files in this folder should remain publicly available under the
licenses and notices described here. The commercial Tares app code is a larger
work and is licensed separately from this language-pack data.
