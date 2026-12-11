# JitenKitsumi - dictionaries for Kitsumi

Word-frequency dictionaries and an English-Japanese dictionary in the Yomitan format, hosted here so that
[Kitsumi](https://github.com/Olexify/Kitsumi) can offer them in **Dict -> Get more**
with one click (they also work in Yomitan and anything that imports Yomitan
frequency dictionaries). Each word gets its rank - 1 is the most common word.

The files are in the [Releases](https://github.com/Olexify/JitenKitsumi/releases).
The frequency files are licensed **CC BY-SA 4.0** (see [LICENSE](LICENSE)); the credits
below are part of that licence - keep them when you share the files. The EJDict file is
public domain (**CC0 1.0**), see its section.

## Japanese - Jiten

`jiten_freq_*.zip` - the frequency lists of **[Jiten](https://jiten.moe)**
([frequency dictionaries](https://jiten.moe/frequency-dictionaries)), redistributed
**unchanged** under their licence, **CC BY-SA 4.0**. Built by Jiten from its corpus of
Japanese media; revision `26-10-09`.

| File | Built from |
| --- | --- |
| `jiten_freq_global.zip` | all media (Jiten's recommended default) |
| `jiten_freq_anime.zip` | Japanese subtitles of anime |
| `jiten_freq_drama.zip` | subtitles of live-action dramas |
| `jiten_freq_movie.zip` | subtitles of films |
| `jiten_freq_novel.zip` | published novels |
| `jiten_freq_visualnovel.zip` | visual novel scripts |
| `jiten_freq_manga.zip` | manga |
| `jiten_freq_videogame.zip` | video game scripts |
| `jiten_freq_youtube.zip` | subtitles of YouTube channels |
| `jiten_freq_webnovel.zip` | web novels |
| `jiten_freq_nonfiction.zip` | non-fiction books |
| `jiten_freq_audio.zip` | audio work transcripts |

Jiten also uses dictionary data from JMdict / JMnedict / KANJIDIC, the property of the
[Electronic Dictionary Research and Development Group](https://www.edrdg.org/), used
under the Group's licence. All credit for these lists goes to Jiten - please support them.

## Other languages - wordfreq

`wordfreq_<language>.zip` - the most common words (up to 50,000) of each language from
**[wordfreq](https://github.com/rspeer/wordfreq)** by Robyn Speer, whose data is
licensed **CC BY-SA 4.0**. Packed by Olexify for Kitsumi: the word list is unchanged,
each word's position in it became its rank (Yomitan `term_meta` "freq" rows).
wordfreq's data is a snapshot up to about 2021.

Codes: wordfreq's (`sh` = Serbo-Croatian - Croatian, Serbian and Bosnian share it;
`nb` = Norwegian Bokmål; `fil` = Filipino).

Citation: Robyn Speer. (2022). rspeer/wordfreq: v3.0 (v3.0.2). Zenodo.
https://doi.org/10.5281/zenodo.7199437

wordfreq is built from many sources, which ask to be credited:

- **Google Books Ngrams** - the [Google Books Ngram Viewer](https://books.google.com/ngrams) is a source.
- **SUBTLEX** - the subtitle frequency lists by Marc Brysbaert and colleagues; SUBTLEX is freely
  available data, used with permission. The papers are cited in
  [wordfreq's README](https://github.com/rspeer/wordfreq#license).
- **OpenSubtitles 2018** - subtitle data from [OpenSubtitles](https://www.opensubtitles.org/).
- **Wikipedia** (CC BY-SA), the **Leeds Internet Corpus**, **ParaCrawl**, **NewsCrawl**,
  **GlobalVoices**, **OSCAR**, Reddit and Twitter word counts, and the word list of the
  Jieba segmenter (Chinese).

See [wordfreq's licence section](https://github.com/rspeer/wordfreq#license) for the full list.

## English to Japanese - EJDict

`ejdict_en_ja.zip` (release `ejdict-2026-12-10`) - **[EJDict](https://github.com/kujirahand/EJDict)**
by kujirahand, an English-Japanese dictionary of about 47,000 words with short, plain Japanese
meanings, for Japanese speakers learning English. EJDict is public domain under
**[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)**, and so is this packed copy.
Packed by Olexify for Kitsumi from EJDict revision `bea8345` (2026-12-10): the meanings are
unchanged; each run of senses with the same part of speech became one Yomitan entry, labelled
with the part of speech from EJDict's own `tags.tsv` (e.g. 名詞, 自動詞), and that tag left the
sense text. All credit goes to kujirahand and EJDict's contributors.

## Building

EJDict is packed by `tools/build-ejdict.py` in the Kitsumi source (`python tools/build-ejdict.py
<EJDict clone> ejdict_en_ja.zip`). The frequency files are made by `tools/build-freq.py` in the Kitsumi source: the Jiten lists are
downloaded from Jiten as they are, the wordfreq ones are made with the `wordfreq` Python
package (`top_n_list(lang, 50000, wordlist="best")`).
