# EHC-CycleGAN
## Edge-HU Conditioned CycleGAN for CBCT-to-Synthetic CT (sCT) Synthesis

> Research code for medical-image translation from cone-beam CT (CBCT) to synthetic CT (sCT), with emphasis on structural boundaries and Hounsfield-unit (HU) fidelity.

**Project page:** https://angelia-portfolio.vercel.app/projects/ehc-cyclegan  
**Notebook:** [NVIDIA Nemotron submission demo](notebooks/nvidia-nemotron-submission-demo.ipynb)

## Overview

CBCT images are valuable for image-guided radiotherapy and other clinical workflows, but may exhibit image-quality limitations that make direct use for quantitative CT tasks challenging. This project explores CycleGAN-based synthesis of CT-like images from CBCT, with explicit attention to edge structure and HU calibration.

The accompanying notebook contains the implementation and experiment workflow. This README distinguishes implementation details visible in that notebook from broader project motivation; clinical utility and generalization require independent validation.

## Method implemented in the notebook

The notebook documents an Edge-HU Conditioned CycleGAN (EHC-CycleGAN) workflow and includes:

- Paired CT/CBCT slice loading from preprocessed NumPy arrays.
- Joint geometric augmentation of the two modalities using Albumentations.
- 256 × 256 resizing and float32 tensors normalized to [-1, 1].
- A custom composite objective comprising least-squares adversarial loss, cycle-consistency loss, Sobel edge-aware loss, HU-calibrated tissue loss, and SSIM perceptual loss.
- Test-set export with per-slice MAE, RMSE, mean error/bias, SSIM, and PSNR, along with image triplets for CBCT, generated sCT, and reference CT.

The notebook's data-loader output reports 37,376 training slices, 8,008 validation slices, and 8,008 test slices. These are slice counts reported by the notebook; they should not be interpreted as patient counts.

## Reported test-set results

The notebook's executed test-export cell reports the following aggregate metrics across 8,008 test slices:

| Metric | Reported mean ± standard deviation |
|---|---:|
| MAE | 38.04 ± 27.82 HU |
| RMSE | 88.07 ± 52.80 HU |
| Mean error (bias) | -2.74 ± 32.15 HU |
| SSIM | 0.9557 ± 0.0430 |
| PSNR | 34.93 ± 5.88 dB |

These values are transcribed from the notebook output and have not been independently reproduced in this repository. Interpret them in the context of the notebook's preprocessing, normalization, split construction, and evaluation implementation. They are not, by themselves, evidence of clinical readiness.

## Repository contents

```text
EHC-CycleGAN/
├── README.md
└── notebooks/
    └── nvidia-nemotron-submission-demo.ipynb
```

Additional source modules, figures, and dependency pins can be added as the project is packaged for reproducibility.

## Notebook and compute acknowledgement

The experiment notebook is associated with the NVIDIA Nemotron submission/demo workflow. NVIDIA Nemotron compute facilities were used for this work, as noted by the project author.

## Reproducibility notes

The notebook references a Kaggle-hosted preprocessed dataset and Kaggle working-directory paths. Those paths are environment-specific and will need to be configured for another runtime.

The notebook uses Python and libraries including PyTorch, NumPy, Albumentations, scikit-image, pandas, Matplotlib, and tqdm. A pinned `requirements.txt` should be generated after validating the exact runtime package versions.

Model checkpoint files and the underlying medical imaging dataset are not included in this repository. Follow the dataset provider's access terms and applicable data-governance requirements before attempting to reproduce the experiments.

## Running the notebook

1. Obtain access to the referenced preprocessed CT/CBCT dataset.
2. Configure the dataset root and checkpoint paths for your environment.
3. Install compatible versions of the notebook dependencies.
4. Run the notebook cells in order, ensuring the expected model definitions and checkpoints are available before evaluation/export cells.

## Limitations

- The notebook's current data split is described in code as deterministic shuffling of slice files. This is not demonstrably patient-level separation from the visible implementation; patient-level leakage must be ruled out before making generalization claims.
- Evaluation depends on the provided preprocessing and HU denormalization scheme.
- The reported metrics are notebook outputs, not independently audited results.
- Clinical deployment would require rigorous external validation, uncertainty characterization, and assessment by qualified clinical stakeholders.

## Citation and attribution

Please cite the associated project page and this repository when referencing the implementation:

- Project page: https://angelia-portfolio.vercel.app/projects/ehc-cyclegan
- Repository: https://github.com/angeliaaju/EHC-CycleGAN

## License

No license has been selected yet. Unless and until a license is added, standard copyright applies and reuse is not automatically granted.
