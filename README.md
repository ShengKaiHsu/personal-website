# Sheng-Kai Hsu — personal website

Hugo site deployed to GitHub Pages by `.github/workflows/hugo.yaml`.

- **CV content** (positions, publications, preprints, talks) comes from
  [ShengKaiHsu/cv](https://github.com/ShengKaiHsu/cv). `scripts/sync_cv.py`
  converts its `cv.md` into `data/cv.json`. The deploy workflow runs it on every
  build and once a day, so CV updates reach the site automatically.
- **Bio, research interests and news** are edited in `hugo.toml` under `[languages.en.params]` and `[languages.zh-tw.params]`; **links, email and photo** under `[params]`.
- **Photo:** add a square `static/images/profile.jpg` and set `photo = 'images/profile.jpg'`.

- **Chinese version:** the page is bilingual, with English at the root and 中文 under `/zh-tw/`. A
  switch in the top bar changes language. Bio, title, interests and news are under
  `[languages.en]` / `[languages.zh-tw]` in `hugo.toml`, and interface text is in `i18n/`.
  Positions, degrees and talk types from the CV are translated with `data/zh.yaml`: add a line
  there when the CV gains a new entry. Paper titles stay in English.

Local preview:

```bash
python3 scripts/sync_cv.py
hugo server
```
