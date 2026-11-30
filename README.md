# Coarse-to-fine 3D U-Net for inferior alveolar canal segmentation

Code for the experiments in our paper on segmenting the inferior alveolar
canal (IAC) in CBCT volumes with a two-stage 3D U-Net.

The idea is simple. A small U-Net looks at the whole scan at low resolution
and finds roughly where the canal is. A bigger U-Net then segments the canal
at full resolution, but only inside that region. We compare this against a
single-stage U-Net trained on the whole volume.

The results are exploratory. The baseline and the fine model use different
patch sampling, so the comparison does not isolate the effect of the coarse
stage. The paper discusses this in detail.

## Contents

- `notebook.ipynb`: everything in one notebook (data loading, training of the
  coarse, fine and baseline models, whole-volume evaluation, figures)

## Data

We use the ToothFairy dataset and only the 153 scans that have dense
annotations. The data is not included here, please get it from the official
ToothFairy release.

The notebook expects one folder per patient, containing:

- `data.npy`: the CBCT volume (Hounsfield units)
- `gt_alpha.npy`: the dense canal mask

Set the data path at the top of the notebook (the `ROOT` variable) to wherever
you put the dataset.

## Setup

We ran everything on Kaggle with a single T4 GPU (16 GB).

    pip install monai scipy pandas matplotlib

PyTorch is already installed on Kaggle. A GPU is needed for the full
configuration; on CPU the notebook only works as a quick sanity check.

## How to run

1. Attach the dataset and enable the GPU.
2. Run the notebook from top to bottom. The split uses a fixed seed (42), so
   you get the same 99 / 24 / 30 patient split every time.
3. The notebook trains the coarse model, the fine model and the baseline, then
   evaluates all of them on the full volumes of the 30 test patients.
4. Results are written to CSV (per-patient and summary) next to the
   checkpoints.

## Main settings

| | Coarse model | Fine model / baseline |
|---|---|---|
| Input | whole volume resized to 40x96x96 | 96x96x96 patches |
| Channels | 16, 32, 64, 128 | 16, 32, 64, 128, 256 |
| Parameters | about 0.6M | about 4.8M |
| Batch size | 4 | 2 |
| Max epochs | 60 | 80 |

Optimiser: AdamW (lr 1e-3, weight decay 1e-5), cosine schedule, gradient
clipping at 1.0. Loss: class-weighted binary cross-entropy. The ROI box is
the thresholded coarse prediction, padded by 10 voxels along the axial axis
and 20 in-plane.

## Known limitations

- Sampling differs between the baseline (uniform) and the fine model (70%
  centred on the canal), so the two are not a matched comparison.
- The coarse thresholds (0.15, 0.30, 0.50) were compared on the test set.
- Distances in mm, per-side results and significance tests are not included.

Please see the paper for the full list.

## License

MIT
