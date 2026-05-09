# Verifying Integrity in Wireless ECG Data Through ML-Driven Anomaly Detection

**Master's Thesis — TU Dresden, Faculty of Computer Science**
**Distributed Systems Engineering · Submitted May 2025**

Supervisor: Dr.-Ing. habil. Waltenegus Dargie

---

## Abstract

ECG signals are increasingly used for biometric verification and health monitoring, yet their integrity under adversarial manipulation remains under-studied. This work addresses the problem of **ECG tampering detection** — specifically, the scenario where segments from one individual are injected into another's recording to manipulate health or identity outcomes.

Six tampering strategies are proposed and simulated, ranging from contiguous segment replacements to randomized sporadic insertions with linear blending. Seven deep learning architectures are evaluated, including pure Transformer models, CNN/ResNet baselines, and CNN-Transformer hybrids operating on both raw 1D ECG signals and CWT (Continuous Wavelet Transform) time-frequency spectrograms.

A complementary **Siamese network-based person verification** system is also developed to handle full-segment replacements that are structurally indistinguishable from genuine data. The hybrid CNN+Transformer Siamese variant achieves **100% accuracy** on person verification, while the best tampering detection models reach **>98% accuracy** across all six tampering strategies.

---

## Problem Statement

Adversaries can tamper with ECG recordings — for example, by injecting healthier segments from another individual to mask a medical condition and gain financial benefits (e.g., lower insurance premiums). Standard biometric authentication systems verify identity but provide no assurance about the physiological integrity of the underlying signal. This thesis treats tampering detection as a standalone task and proposes a full detection pipeline.

---

## Repository Structure

```
.
├── notebooks/
│   ├── Tampering_detection_pipeline.ipynb   # Full tampering detection pipeline
│   └── Person_verification_pipeline.ipynb   # Siamese network person verification
├── docs/
│   └── Thesis_Report.pdf                    # Full thesis document
├── data/
│   └── README.md                            # Dataset description and access info
├── requirements.txt
└── LICENSE
```

---

## Methodology

### Data

- **54 participants** across 4 data collection batches (2019–2025)
- **8 physical activities** per participant: Sitting, Standing, Walking, Running, Climbing Stairs Up/Down, Skipping, Badminton Simulation
- Recorded with a **Shimmer3 ECG sensor** at 512 Hz
- Segments: 4-second windows (2048 samples) with 30% overlap

### Preprocessing

1. Bandpass filtering (noise removal)
2. Min-Max normalization
3. For CWT-based models: transformation to 2D time-frequency spectrograms (2048×96)

### Tampering Strategies Simulated

| Strategy | Description |
|---|---|
| 50-50 | First half from Person A, second half from Person B |
| 75-25 | 75% from Person A, 25% from Person B |
| 50-25-25 | A–B–A multi-source pattern |
| 50-10 Alternating | Frequent switching between A and B |
| Sporadic 20% | ~20% of the segment randomly replaced |
| Sporadic 50% | ~50% of the segment randomly replaced with sporadic insertions |

Linear blending is applied at all splice boundaries to simulate realistic, hard-to-detect transitions.

### Model Architectures

**Tampering Detection (7 models):**
- `CNN` — 1D convolutional baseline
- `ResNet` — residual network with skip connections
- `Trans-DeepFFN` — Transformer with deep dense feed-forward network (CWT input)
- `Trans-CNNFFN` — Transformer with CNN-based feed-forward layers (CWT input)
- `FeatCNN-Trans` — CNN feature extractor + Transformer encoder (raw 1D input)
- `FeatCNN-TransCNN` — CNN extractor + Transformer with CNN feed-forward (raw 1D input)
- `CWT-FeatCNN-Trans` — CNN extractor on CWT spectrograms + Transformer (CWT input)

**Person Verification (Siamese Networks):**
- `Siamese-Trans-DeepFFN` — Transformer encoder on CWT input
- `Siamese-FeatCNN-Trans` — CNN extractor + Transformer encoder on raw 1D input

---

## Results

### Tampering Detection Accuracy (%)

| Model | 50-50 | 75-25 | 50-25-25 | 50-10 Alt. | Sp20% | Sp50% |
|---|---|---|---|---|---|---|
| Trans-DeepFFN | 85.50 | 85.62 | 87.14 | 85.22 | 91.33 | 98.41 |
| Trans-CNNFFN | 86.50 | 85.80 | 87.30 | 92.10 | 91.62 | 98.91 |
| FeatCNN-Trans | 98.07 | 98.54 | **99.81** | **100.00** | **99.89** | **99.92** |
| **FeatCNN-TransCNN** | **98.46** | **98.68** | **99.78** | **100.00** | **99.83** | **99.94** |
| CWT-FeatCNN-Trans | 94.90 | 95.48 | 95.50 | 98.54 | 99.36 | 99.81 |
| CNN | 97.90 | 98.30 | 99.47 | 99.59 | 99.80 | 99.90 |
| ResNet | 98.10 | 98.78 | 98.36 | **100.00** | 99.90 | **100.00** |

All models evaluated over 25 repeated runs with stratified 80/10/10 train/val/test splits.

### Person Verification (Siamese Network)

| Encoder | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Trans-DeepFFN | 98.30% | 98.99% | 97.60% | 98.29% |
| **FeatCNN-Trans** | **100.00%** | **100.00%** | **100.00%** | **100.00%** |

### Key Findings

- **Hybrid CNN+Transformer models** (FeatCNN-Trans, FeatCNN-TransCNN) consistently outperform pure Transformer models across all tampering strategies — combining local morphological feature extraction with global temporal modeling is the most effective approach.
- **Pure Transformers on CWT inputs** underperform on subtle tampering (50-50, 75-25) but match hybrid models on heavy tampering (Sporadic 50%).
- **CNN and ResNet baselines** are competitive (>98%) but more sensitive to hyperparameter settings.
- The **Siamese FeatCNN-Trans** variant achieves perfect person verification, enabling detection of full-segment replacements that bypass morphological tampering detectors.

---

## Setup

```bash
git clone https://github.com/sidcommits/transformer-ecg-tampering.git
cd transformer-ecg-tampering
pip install -r requirements.txt
```

Open the notebooks in order:
1. `notebooks/Tampering_detection_pipeline.ipynb` — data preprocessing, model training, and evaluation
2. `notebooks/Person_verification_pipeline.ipynb` — Siamese network training and verification

> **Note:** The ECG dataset is not included in this repository (see `data/README.md`).

---

## Dataset

The dataset is **not publicly available** due to participant privacy and consent constraints. It consists of ECG recordings from 54 participants collected at TU Dresden using Shimmer3 ECG sensors. For research inquiries, see `data/README.md`.

---

## Citation

If you use this work, please cite the thesis:

```bibtex
@mastersthesis{deshpande2025ecgthesis,
  author  = {Deshpande, Siddhant Dayanand},
  title   = {Verifying Integrity in Wireless Electrocardiogram Data Through Machine Learning-Driven Anomaly Detection},
  school  = {Technische Universit{\"a}t Dresden},
  year    = {2025},
  month   = {May},
  type    = {Master's Thesis}
}
```

A preprint derived from this thesis is also available on arXiv:

```bibtex
@misc{deshpande2025ecgpreprint,
  title         = {Detection of Intelligent Tampering in Wireless Electrocardiogram Signals Using Hybrid Machine Learning},
  author        = {Siddhant Deshpande and Yalemzerf Getnet and Waltenegus Dargie},
  year          = {2025},
  eprint        = {2507.06402},
  archivePrefix = {arXiv},
  primaryClass  = {cs.LG},
  url           = {https://arxiv.org/abs/2507.06402}
}
```

---

## License

This work is licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — free to use, share, and adapt for non-commercial purposes with attribution. Commercial use is not permitted.

The thesis document (`docs/Thesis_Report.pdf`) is the author's own academic work submitted to TU Dresden and is included for reference.
