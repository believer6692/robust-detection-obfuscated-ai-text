# Robust Detection of Obfuscated and Style-Mimicking AI Text

Final year project. Detects AI-generated text even after paraphrasing,
character swaps, back-translation, and style-mimicking prompts.

## Status
- [x] GitHub setup
- [x] Day 1: baseline detector and attacks
- [x] Day 2: dataset
- [x] Day 3: attack pipeline
- [ ] Day 4: features and classical model
- [ ] Day 5: fine-tuning and hybrid
- [ ] Day 6: evaluation
- [ ] Day 7: demo and report

## How to run
(Add later)

## Results
**Dataset (HC3):** 24,322 questions, split by question 80/10/10.
Working set matched on source and length: 3000 train, 600 val, 600 test
(equal human and AI).

**Baseline detector** (RoBERTa trained on HC3):

| Attack | AUROC | AI caught @0.5 |
|---|---|---|
| clean | 1.000 | 100% |
| homoglyph | 0.905 | 0% |
| zero-width | 0.971 | 8.3% |
| l-to-I swap | 0.997 | 82.7% |
| typos | 1.000 | 100% |
| paraphrase | 1.000 | 99.0% |
| back-translation | 1.000 | 99.3% |
| style-mimic (Gemini casual voice) | 0.989 | 44.0% |

The first seven rows use 300 AI and 300 human test texts. The style-mimic
row uses 100 AI and 100 human texts, compared with 100% caught on the same
original AI texts.

Character-level attacks and style-mimicking break the baseline. Paraphrase
and back-translation did not reduce detection on in-distribution HC3 text.
AUROC stays high even when the detector misses most AI text at its default
threshold, so "AI caught" is reported alongside it.

**Defence results (text cleaning) and the hybrid detector:** added later.
