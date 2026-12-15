# Sources and third-party notices

All dictionary text in this repository (definitions, Chinese glosses, examples, translations,
phonetics and notes) is original writing for fastknow. Two third-party lists were used only to decide
*which* words appear, at what exam level and in what order. Their notices follow and must be kept
with any copy of `lexicon/manifest.tsv`, the `level`, `frequency_rank` and `cefr_level` fields, or the
`wordsets/exam/` lists.

## ECDICT

- Repository: <https://github.com/skywind3000/ECDICT>, commit `ab22ad36302cafc6349a050e2b60894855208055`
- Used for: exam tag membership (the `tag` column) and an ordinal frequency order computed from
  `min(bnc, frq)`. Raw corpus numbers and all ECDICT text (translations, definitions, phonetics) are
  not included.

```text
MIT License

Copyright (c) 2025 Linwei

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## CEFR-J Wordlist 1.5

- Repository: <https://github.com/openlanguageprofiles/olp-en-cefrj>, commit `d4e45b75b38f27b30dfc5c44d8c571aec7e7092f`
- Used for: the `cefr_level` field (lowest CEFR-J level among matching headwords).
- Terms: free for research and commercial use, provided the dataset is cited. Copyright belongs to
  Tono Laboratory, Tokyo University of Foreign Studies.
- The levels are that project's judgment, not an official Council of Europe list; do not present them
  as official.

Citation: The CEFR-J Wordlist Version 1.5. Compiled by Yukio Tono, Tokyo University of Foreign
Studies. Retrieved from <http://www.cefr-j.org/download.html> on 1/20/2020.

## Exam levels

The exam codes (`zk`, `gk`, `cet4`, `cet6`, `ky`, `ielts`, `toefl`, `gre`) describe a common
preparation range. They are not official examination syllabi or lists published by any testing
organization, and this project is not affiliated with any of them.
