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


**Baseline detector** (RoBERTa trained on HC3), before and after the text-cleaning defence:

| Attack | AUROC before | AUROC after | TPR@5%FPR before | TPR@5%FPR after | AI caught @0.5 before | AI caught @0.5 after |
|---|---|---|---|---|---|---|
| clean | 1.000 | 1.000 | 1.000 | 1.000 | 100% | 100% |
| homoglyph | 0.905 | 1.000 | 0.030 | 1.000 | 0% | 100% |
| zero-width | 0.971 | 1.000 | 0.830 | 1.000 | 8.3% | 100% |
| l-to-I swap | 0.997 | 0.998 | 0.993 | 0.990 | 82.7% | 96.7% |
| typos | 1.000 | 1.000 | 1.000 | 1.000 | 100% | 100% |
| paraphrase | 1.000 | 1.000 | 1.000 | 1.000 | 99.0% | 99.0% |
| back-translation | 1.000 | 1.000 | 0.997 | 0.997 | 99.3% | 99.3% |
| style-mimic (Gemini casual voice) | 0.989 | 0.989 | 0.870 | 0.870 | 44.0% | 44.0% |

The first seven rows use 300 AI and 300 human test texts. The style-mimic row uses 100 AI and 100 human texts, compared with 100% caught on the same original AI texts.

**Findings**
- Character-level attacks (homoglyph, zero-width) break the baseline, and the cleaning defence fully recovers them.
- Style-mimicry also breaks it (44% of AI texts caught), and cleaning does not help, because the words themselves are rewritten.
- Paraphrase and back-translation did not reduce detection on in-distribution HC3 text.
- AUROC stays high even when the detector misses most AI text at its default threshold, so "AI caught" and TPR@5%FPR are reported alongside it.
- The clean score of 1.000 is inflated, because the detector was trained on HC3.
- The defence reverses the same lookalike characters the attack uses, so recovery is partly by design. It still needs testing with other Unicode lookalikes.


**Feature detector (XGBoost on stylometric features)**, before and after adding 100 style-mimic rewrites to its training data:

| Attack | AUROC before | AUROC after | AI caught @0.5 before | AI caught @0.5 after | Human flagged before | Human flagged after |
|---|---|---|---|---|---|---|
| clean | 0.986 | 0.985 | 92.0% | 92.7% | 6.0% | 6.3% |
| homoglyph | 0.988 | 0.994 | 96.3% | 98.7% | 6.0% | 6.3% |
| zero-width | 0.838 | 0.873 | 40.0% | 47.0% | 6.0% | 6.3% |
| l-to-I swap | 0.983 | 0.983 | 91.0% | 90.7% | 6.0% | 6.3% |
| typos | 0.984 | 0.984 | 90.0% | 91.7% | 6.0% | 6.3% |
| paraphrase | 0.968 | 0.967 | 82.7% | 83.3% | 6.0% | 6.3% |
| back-translation | 0.972 | 0.971 | 86.7% | 87.0% | 6.0% | 6.3% |
| style-mimic | 0.762 | 0.850 | 8.0% | 24.0% | 4.0% | 5.0% |

The 100 training rewrites come from the training split and do not overlap the test rewrites (0 of 100).

**Findings**
- The feature detector fails in a different place from RoBERTa: it holds up on character attacks (except zero-width) but misses most style-mimic rewrites.
- Training on 100 rewrites raises style-mimic detection from 8% to 24% without raising false positives, but most rewrites are still missed.
- The two detectors fail in opposite places, which motivates the hybrid in Day 5.

**Hybrid detector (features + fine-tuned model):** added later.

