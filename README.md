# Super-resolution of 2D Darcy flow with Fourier Neural Operators

Course project, Scientific Machine Learning, SPEIT (Shanghai Jiao Tong University), 2026.

The model takes the permeability field `a(x, y)` and a low-resolution pressure
field (4x4) and predicts the pressure at 64x64. I compare a CNN (SRCNN) with two
Fourier Neural Operators (8 and 16 modes) on the Darcy equation
`-div(a grad u) = f` on the unit square.

![Predictions on a test sample](results/qualitative_clean.png)

## Results

Test set, 4x4 to 64x64 (x16):

| Model | Parameters | Relative L2 | PSNR (dB) |
|---|---|---|---|
| CNN | 131k | 0.0375 | 39.6 |
| FNO-8 | 533k | 0.0229 | 43.9 |
| FNO-16 | 2.1M | 0.0188 | 45.6 |

Same models tested on resolutions not seen during training:

| Setting | CNN | FNO-8 | FNO-16 |
|---|---|---|---|
| 4 to 128 (x32) | 0.207 | 0.038 | 0.031 |
| 8 to 64 (x8) | 0.144 | 0.124 | 0.127 |
| 8 to 128 (x16) | 0.178 | 0.133 | 0.133 |

On a finer output grid (4 to 128) the FNO keeps a low error while the CNN does
not, because the FNO works in Fourier space and is not tied to one grid. When
the input resolution changes (8x8), both models lose accuracy.

![Zero-shot results](results/zero_shot_comparison.png)

## Setup

| | |
|---|---|
| Data | 800 train / 200 test samples, generated with a finite-difference solver |
| Training | 200 epochs, batch 16, Adam, learning rate halved every 50 epochs |

## Run

```bash
pip install torch numpy scipy pandas matplotlib jupyter
jupyter notebook FNO_Darcy_super_resolution4_64.ipynb
```

The notebook generates the dataset in `data/` on the first run and saves
figures in `results/`. Earlier versions are in `archive/`.

## Reference

Z. Li et al., Fourier Neural Operator for Parametric Partial Differential
Equations, ICLR 2021.
