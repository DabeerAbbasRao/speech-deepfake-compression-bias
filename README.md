# speech-deepfake-compression-bias
Evaluating and mitigating MP3 compression bias in frozen wav2vec2-base vs. MFCC for speech deepfake detection.
# Compression-Induced Bias in Speech Deepfake Detection

Evaluating and mitigating MP3 bitrate degradation (64, 32, and 16 kbps) in frozen `facebook/wav2vec2-base` embeddings vs. a 20-D MFCC baseline with logistic regression on a balanced 2,000-file subset of Fake-or-Real (seed `42`, 80/20 stratified split).

## Key Results (16 kbps MP3, 400-sample test split)
| Model / Mitigation | Acc (%) | Real Recall (%) | Notes |
| :--- | :---: | :---: | :--- |
| MFCC + LogReg (Clean) | 78.75 | 75.00 | 20-D mean-pooled MFCC baseline |
| `wav2vec2-base` (Clean-Trained) | 76.00 | 52.50 | 95 false positives (severe fake bias) |
| `wav2vec2-base` (MP3-Aug.) | 87.75 | 80.00 | +11.75 pp acc, +27.50 pp recall (-0.75 pp clean) |

## Repo Structure
- `paper/main.tex`, `paper/refs.bib` — IEEEtran LaTeX source
- `paper/*.pdf` — Final 2-page compiled paper
- `figures/` — Degradation and recovery plots
- `notebook/` — Colab experiment snapshot

## Citation (Preprint / Technical Report — Not Peer-Reviewed)
```bibtex
@misc{rao2026compression,
  author       = {Rao, Dabeer Abbas},
  title        = {Compression-Induced Bias in Speech Deepfake Detection: Evaluating and Mitigating Bitrate Degradation in Frozen Wav2Vec2},
  year         = {2026},
  publisher    = {Zenodo},
  version      = {v1},
  doi          = {10.5281/zenodo.25422750},
  url          = {[https://doi.org/10.5281/zenodo.25422750](https://doi.org/10.5281/zenodo.25422750)}
}
