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

**Hybrid detector (features + fine-tuned model):** added later.
