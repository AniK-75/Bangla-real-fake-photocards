# BanglaFakePhotocard (BFP)

A Bangla fake and real news photocard dataset and a zero-shot test of Qwen3-VL.

Authors: Rahber Rahman Adib, Ashikur Rahman Anik, Nacher Uddin Sakib
Supervisor: Md. Abu Sayem, Department of CSE, University of Asia Pacific

## Summary
- 4,998 labelled Bangla photocards (2,479 fake, 2,519 real)
- Automatic masking pipeline (EasyOCR + OpenCV)
- Zero-shot benchmark with Qwen3-VL-4B-Instruct
- Held-out accuracy 70.8% (2,499 cards), AUC 0.787 over all cards

## Dataset availability
The dataset is private for now because the images belong to their
publishers. It will be publicly available after publication, as masked
copies or links to the source pages, together with the metadata file.

## How to run
1. `pip install -r requirements.txt`
2. `python src/01_clean_and_rename.py`
3. `python src/02_mask_cards.py`
4. `python src/03_score_qwen3vl.py`
5. `python src/04_evaluate.py`

Scoring was run on one NVIDIA Tesla T4 GPU (Kaggle).

## Important note
Labels come from the type of page and not from a check of every card.
The results show that the model scores the two groups differently.
They do not show that it detects fake news.

## Licence
Code: MIT. Metadata: CC BY 4.0 (planned), subject to the rights of the publishers.
