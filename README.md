# fastknow wordlists

Open English–Chinese learner vocabulary data from [fastknow](https://github.com/fastknow-labs):
a dictionary written for Chinese learners of English, exam word lists from middle school to GRE,
collocations and confusable-word notes, sentence packs and graded reading.

面向中文母语者的开放英语学习词库：原创中英释义与例句、中考到 GRE 的分级词表、搭配与易混词辨析、
场景句子包和分级短文。数据以 CC BY 4.0 发布，可免费用于个人、教学和商业项目，使用时请署名 fastknow。

## What is inside

| Folder | Contents | Size |
|---|---|---|
| `lexicon/` | Dictionary entries: US/UK IPA, inflected forms, 1–4 senses each with a Chinese gloss, a plain-English definition and example sentences with Chinese translations | 14,895 entries, 22,113 senses, 29,809 examples |
| `wordsets/exam/` | Exam word lists in frequency order, split into units of 50 | zk 1,600 · gk 2,112 · cet4 1,629 · cet6 1,747 · ky 305 · ielts 989 · toefl 2,739 · gre 3,477 |
| `wordsets/scene/` | Topic word sets (daily life, travel, work, ...) | 29 sets, 736 items |
| `notes/` | Collocations, confusable-word comparisons, learner notes | 11,902 · 2,746 · 2,670 |
| `memory/` | Exam tags and CEFR levels per lemma, phrases, word roots with memory stories | 6,370 lemmas, 1,514 phrases, 40 roots |
| `sentences/` | Everyday sentence packs, English with Chinese | 41 packs, 820 sentences |
| `reading/` | Short graded articles | 80 articles |

Exam codes: `zk` 中考, `gk` 高考, `cet4` 四级, `cet6` 六级, `ky` 考研, `ielts` 雅思, `toefl` 托福,
`gre` GRE. Each word appears in the list of the earliest exam where it is expected, so the `cet6`
list holds only words beyond `zk`, `gk` and `cet4`. These ranges are a common preparation range, not
official syllabi published by any testing organization.

## Format

Every `.jsonl` file is UTF-8 JSON Lines: one JSON object per line.

A dictionary entry (`lexicon/`):

```json
{"lemma":"borrow","phonetic_us":"/ˈbɑːroʊ/","phonetic_uk":"/ˈbɒrəʊ/","level":"zk","cefr_level":"a2","frequency_rank":1830,"forms":["borrows","borrowed","borrowing"],"senses":[{"sense_id":"take-and-return","pos":"v","grammar":"vt.","zh":"借；借入","en":"to take something from someone and promise to give it back later","example":"Can I borrow your pen for a minute?","example_zh":"我能借一下你的笔吗？"}]}
```

- `level`: earliest exam code; `cefr_level`: lowest CEFR-J level (`a1`–`b2`) when known;
  `frequency_rank`: ordinal frequency position (1 = most frequent).
- `senses[].sense_id` is a stable slug. Senses with more than one meaning carry a Chinese `signpost`.
  Optional `extra_examples` hold up to two more example pairs.

`lexicon/manifest.tsv` lists every lemma with its earliest exam level, all exam tags, CEFR level,
frequency ordinal and authoring batch. `manifest-inflections.tsv` lists inflected forms that were
folded into their base word.

Word sets (`wordsets/`) are split into `steps` (units). Each item is `lemma:sense_id`, pointing at one
sense of a `lexicon/` entry, for example `alarm:clock`.

Notes (`notes/`) are `{"lemma", "kind", "body"}` where `kind` is `collocation`, `confusable` or
`learner_note`; some carry a `sense_id` tying the note to one sense. Memory records (`memory/`) carry a `kind` of `entry_memory`, `phrase` or `morpheme`.

## License and attribution

The data is released under the [Creative Commons Attribution 4.0 International](LICENSE) license.
You may copy, adapt and use it commercially. Please credit it as:

> fastknow wordlists, https://github.com/fastknow-labs/wordlists, CC BY 4.0

The definitions, translations, examples, notes, sentences and articles were written for fastknow
with AI assistance and editorial review; no text from ECDICT, Wiktionary, WordNet or any commercial
dictionary is included. Word-list membership, frequency order and CEFR levels are derived from
third-party lists; see [SOURCES.md](SOURCES.md) for the notices that must travel with the data.

Corrections and suggestions are welcome as issues or pull requests.
