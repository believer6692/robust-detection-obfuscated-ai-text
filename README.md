# Robust Detection of Obfuscated and Style-Mimicking AI Text

Final year project. Detects AI-generated text even after paraphrasing,
character swaps, back-translation, and style-mimicking prompts.

## Status
- [x] GitHub setup
- [x] Day 1: baseline detector and attacks
- [x] Day 2: dataset
- [x] Day 3: attack pipeline
- [x] Day 4: features and classical model
- [x] Day 5: fine-tuning and hybrid
- [ ] Day 6: evaluation
- [ ] Day 7: demo and report

## How to run
(Add later)

## Results

**Dataset (HC3):** 24,322 questions, split by question 80/10/10. Working set matched
on source and length: 3000 train, 600 val, 600 test (equal human and AI).

**Detectors compared (6):** the public RoBERTa-HC3 detector (raw and with text cleaning),
XGBoost on 21 hand-built style features, and DistilRoBERTa fine-tuned by me, each trained
on clean data or on adversarially augmented data. Cleaning maps look-alike letters back
to Latin and removes invisible characters.

![AI text caught under each attack](results/figs/ai_caught_by_attack.png)

**Share of AI text caught at threshold 0.5** (300 AI + 300 human test texts;
style-mimic: 100 AI + 100 human):

| Detector | clean | homoglyph | zero-width | l-to-I | typos | para | back-transl. | style-mimic |
|---|---|---|---|---|---|---|---|---|
| RoBERTa-HC3 (raw) | 100% | 0% | 8.3% | 82.7% | 100% | 99.0% | 99.3% | 44% |
| RoBERTa-HC3 + cleaning | 100% | 100% | 100% | 96.7% | 100% | 99.0% | 99.3% | 44% |
| XGBoost (clean-trained) | 92.0% | 92.0% | 92.0% | 91.0% | 90.7% | 83.3% | 86.0% | 9% |
| XGBoost (adv-trained) | 93.3% | 93.3% | 93.3% | 91.3% | 92.7% | 92.0% | 90.0% | 28% |
| DistilRoBERTa (clean-trained) | 100% | 100% | 100% | 92.0% | 95.0% | 100% | 100% | 36% |
| DistilRoBERTa (adv-trained) | 100% | 100% | 100% | 93.0% | 99.7% | 100% | 100% | 100% |

Human text wrongly flagged on the clean test set: RoBERTa 0.7%, XGBoost 6.3% (clean-trained)
and 6.0% (adv-trained), DistilRoBERTa 2.7% (clean-trained) and 3.3% (adv-trained).

**Unseen voices** (rewrites in styles not used in training; 40 AI + 40 human each):

| Detector | blogger caught | terse caught | human flagged |
|---|---|---|---|
| RoBERTa-HC3 (raw / cleaned) | 32.5% | 12.5% | 0% |
| XGBoost (clean-trained) | 100% | 47.5% | 7.5% |
| XGBoost (adv-trained) | 100% | 65.0% | 7.5% |
| DistilRoBERTa (clean-trained) | 100% | 15.0% | 5.0% |
| DistilRoBERTa (adv-trained) | 100% | 85.0% | 2.5% |

**Findings**
- Look-alike letters and invisible characters break the public detector (0% and 8.3% caught);
  the cleaning step fixes both.
- Casual-voice rewrites by Gemini cut the public detector to 44% and XGBoost to 9%.
  Cleaning cannot help because no characters change.
- Adversarial training raised style detection from 36% to 100% for DistilRoBERTa, and on an
  unseen terse voice from 15% to 85%, with human false positives at or below 5%.
- AUROC stays high even when the catch rate falls (RoBERTa style-mimic: AUROC 0.981, 44% caught),
  so the catch rate is reported alongside it.
- Paraphrase and back-translation did not reduce detection on in-distribution HC3 text.

**Limitations**
- All text is English HC3 (mostly Reddit). The public detector was trained on HC3, so its
  clean score is inflated.
- All style rewrites come from the Gemini family, with 40-100 AI texts per set; one text is
  1-2.5 points of a catch rate.
- Single training run: an earlier run of the same recipe differed by up to about 15 points on
  some attacks, so small differences between detectors are not reliable.
- The blogger voice is not discriminating (most trained models catch 100%); terse is the real test.
- Fairness for non-native writers, other generators and other languages was not tested.
