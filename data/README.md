# BanglaFakePhotocard (BFP) Dataset

A collection of Bangla fake and real news photocards, with an automatic
masking pipeline and a zero-shot benchmark using Qwen3-VL-4B-Instruct.

## Availability
The dataset is **private for now**, because the images belong to their
publishers. It **will be publicly available after publication**, as masked
copies of the cards or as links to their source pages, together with the
metadata file and the scripts. The original images will not be redistributed.

## Contents of this folder
| File | Description |
|---|---|
| `metadata.csv` | One row per card: neutral identifier, label, OCR text of the kept headline, masking mode |
| `qwen_scores_full.csv` | Zero-shot Qwen3-VL-4B-Instruct score for each scored card: s = z_FAKE − z_REAL (higher means the model prefers FAKE) |

## Dataset summary
| Item | Value |
|---|---|
| Cards found | 5,000 |
| Exact duplicate excluded | 1 |
| Masked image lost during processing | 1 |
| Cards scored (final collection) | 4,998 |
| Fake / real | 2,479 / 2,519 |
| Masking mode: strict / relaxed / relaxed short | 4,893 / 95 / 10 |

## Metadata fields (`metadata.csv`)
- `id`: neutral identifier (`pc_00001`, `pc_00002`, ...). Cards were shuffled
  with a fixed seed (42) and renamed, so no file name reveals a label.
- `filename`: file name of the card image (neutral, same as `id`).
- `masked_filename`: file name of the masked card image.
- `label`: `fake` or `real`.
- `clean_text`: OCR text of the headline kept after masking.
- `mask_mode`: `strict`, `relaxed` or `relaxed_short`.

The original file names are not included, because they can show which
outlet a card came from.

## Scores (`qwen_scores_full.csv`)
- `id`: neutral identifier, same as in `metadata.csv`.
- `label`: `fake` or `real`.
- `fake_score`: s = z_FAKE − z_REAL from Qwen3-VL-4B-Instruct (higher means
  the model prefers FAKE). It is not a probability.

## How the data was collected
- Source: public Facebook pages.
- Period: October 2026 to the first week of November 2026. All cards were
  published in 2026.
- Cards were saved by hand. The collectors read each headline before saving,
  and no scraping tool was used.
- Fake class: cards from well-known pages that post fake news.
  Real class: cards from the pages of well-known news outlets.

## Labels: important limits
- Labels follow the **type of page**, not a fact-check of each card.
- Labels were set by the three collectors and were not checked by an
  independent annotator, so some cards may be labelled wrongly.
- Most real cards come from only two or three pages, while fake cards come
  from many pages (estimated 50 to 100). A model may separate the classes by
  the card template and not by the claim.

## Masking
Cards are masked with EasyOCR and OpenCV. The pipeline hides low-confidence
text, the top and bottom 12% of the card, outlet names, dates, URLs, verdict
words and logos (10 saved logo templates), and keeps the headline. If fewer
than 12 characters remain, the card is processed again with relaxed rules.

## Known limits
- Only exact duplicates were removed. About 284 visually similar cards were
  suggested by an earlier rough check on a previous version and were kept.
- The masking is rule-based, and the full set was not checked card by card.

## Intended use and ethics
- For research on fake news detection only, not for reposting.
- Some cards show real people, and some carry false claims. Any shared copy
  will mark fake cards clearly.
- Not meant for judging pages or people.
- Planned licences: MIT for code, CC BY 4.0 for the metadata, subject to
  the rights of the publishers.

## Citation
Rahber Rahman Adib, Ashikur Rahman Anik, Nacher Uddin Sakib and
Md. Abu Sayem, "A Bangla Fake and Real News Photocard Dataset and a
Zero-Shot Test of Qwen3-VL", University of Asia Pacific, 2026.
