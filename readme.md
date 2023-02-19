# NeuroSeg3D

**NeuroSeg3D** is an open toolkit and benchmark for **3D neuronal soma segmentation** in label-free brain microscopy. It covers oblique illumination and Dodt gradient contrast (DGC) across rat, mouse, and human slices, with a focus on **cross-species generalization** without fluorescent staining.

| Resource | Link |
|---|---|
| Source code | https://github.com/suzuki-minato/neuroseg3d |
| Benchmark dataset (240 annotated 3D stacks, train/val/test split) | Zenodo — https://doi.org/10.5281/zenodo.19812777 |
| Pretrained models (all methods and training splits) | Hugging Face — https://huggingface.co/suzuki-minato/neuroseg3d |
| Getting started | [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) |

**New to Python or conda?** Follow [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) for installation, a first segmentation, viewing results, your own data, and troubleshooting.

The `neuroseg` Python package downloads benchmark data, loads model weights from the Hub, and runs full inference pipelines (normalisation, network forward pass, post-processing). Reproduce benchmark metrics or segment new stacks without editing config files.

## Methods

| Method | `--method` | Environment file | Training code |
|---|---|---|---|
| nnU-Net v2 | `nnunet` | `environments/nnunet.yml` | `nnUnet/` |
| 3D U-Net | `unet3d` | `environments/tensorflow.yml` | `unet/` |
| StarDist3D | `stardist3d` | `environments/tensorflow.yml` | `stardist/` |
| Cellpose 3 | `cellpose3` | `environments/cellpose3.yml` | `cellpose/` |
| Cellpose-SAM | `cellpose_sam` | `environments/cellpose4.yml` | `cellpose_sam/` |
| micro-SAM | `microsam` | `environments/microsam.yml` | `microsam/` |

Each method has its own conda environment because dependencies conflict. The `neuroseg` package only requires `numpy` and `tifffile` at import time; framework code loads when you select a model.

## Installation

```bash
git clone https://github.com/suzuki-minato/neuroseg3d
cd neuroseg3d
conda env create -f environments/nnunet.yml      # or another method from the table above
conda activate neuroseg3d-nnunet
```

Run commands from the repository root. GPU workflows were tested with CUDA 12 on NVIDIA RTX A5000 (24 GB). Use `--device cpu` on machines without a GPU (slower).

## Segment your own stacks

```bash
python -m neuroseg.predict --method nnunet --model rat_dgc --input my_stack.tif --output segmented/
python -m neuroseg.predict --method cellpose_sam --model human_oblique --input folder_with_tifs/ --output segmented/
```

Or from Python:

```python
from neuroseg import load_model, read_volume, write_labels

model = load_model("nnunet", "rat_dgc")
labels = model.predict(read_volume("my_stack.tif"))
write_labels("my_stack_labels.tif", labels)
```

- `--model`: `human_dgc`, `mouse_dgc`, `rat_dgc`, `human_oblique`, `rat_oblique`, `mouse_oblique`, or archive names such as `rat_neurons_dodt`. Pooled nnU-Net v2 and Cellpose-SAM models: `rat_mouse_dgc`, `rat_mouse_oblique`, `all_dgc`, `all_oblique`, `all_dgc_oblique`, `human_dgc_oblique`.
- Match the imaging modality. Native voxel grids: DGC 1 × 0.115 × 0.115 µm, oblique 1 × 0.171 × 0.171 µm (z, y, x). Pooled `all_dgc` and `all_oblique` (nnU-Net v2) are the most robust defaults within each modality.
- `--variant` where applicable: `unet3d` — `no_aug` (default) \| `light_aug`; `stardist3d` — `noaug` \| `lightaug`; `microsam` — `pretrained`.
- **Input:** TIFF (Z, Y, X). **Output:** label TIFF plus `neuroseg_predict.json`.
- `--low-memory` lowers nnU-Net v2 GPU use without changing results.

Example (~1.3 GB dataset download):

```bash
python -m neuroseg.download_data --out data --datasets rat_oblique
python -m neuroseg.predict --method nnunet --model rat_oblique \
    --input data/rat_neurons_oblique/images/20250811_140233_2.tif --output example_output/
```

## Reproduce benchmark results

```bash
python -m neuroseg.download_data --out data
python -m neuroseg.reproduce --data data --method nnunet
python -m neuroseg.reproduce --data data --method nnunet --experiment transfer
python -m neuroseg.reproduce --data data --method cellpose_sam --experiment transfer
python -m neuroseg.reproduce --data data --method stardist3d --variant lightaug
```

`reproduce` runs every test volume in `split.json`, computes metrics in `neuroseg/metrics.py` (AJI, object F1/precision/recall at IoU 0.5, mAP 0.5–0.95, pixel Dice/IoU/precision/recall), and writes `results/<method>/<experiment>/` with predictions, `metrics_per_volume.csv`, and `summary.md` (vs. `neuroseg/reference_results.json`).

## Released models (Hugging Face)

Model files live under https://huggingface.co/suzuki-minato/neuroseg3d with the same layout as in `neuroseg/registry.py`. For offline use, clone that repository and set `NEUROSEG_MODEL_DIR` to its root.

| Folder on the Hub | Models |
|---|---|
| `nnunet/Dataset00{1-6}_*/` | nnU-Net v2 per species–modality |
| `nnunet/Dataset10{1-5,8}_*/` | nnU-Net v2 pooled training sets |
| `unet3d/unet3d_<dataset>_{no_aug,light_aug}/` | 3D U-Net |
| `stardist3d/stardist_<dataset>_{noaug,lightaug}_final/` | StarDist3D |
| `cellpose/<dataset>_chunked/` | Cellpose 3 |
| `cellpose_sam/<dataset>/` | Cellpose-SAM |
| `cellpose_sam/Dataset10{1-5,8}_*/` | Cellpose-SAM pooled |
| `microsam/checkpoints/microsam_vit_b_lm_finetuned_<dataset>/` | micro-SAM |

## Dataset

Zenodo archives `<species>_neurons_<modality>.zip` contain `images/`, `masks/`, `split.json`, and `preproc_meta.json`. Use `python -m neuroseg.download_data` to fetch them into `data/<dataset>/`.

## Training

Point each method’s config to `data/<dataset>/` and train in that method’s conda environment. See per-method READMEs and scripts under `nnUnet/`, `unet/`, `stardist/`, `cellpose/`, `cellpose_sam/`, and `microsam/`.

## Evaluation utilities

`neuroseg/metrics.py` defines benchmark metrics. Additional analysis notebooks and scripts are in `eval_scripts/`.

## Citation

If you use NeuroSeg3D, please cite:

```bibtex
@software{suzuki_minato_neuroseg3d,
  title   = {NeuroSeg3D: Cross-species 3D soma segmentation in label-free microscopy},
  author  = {suzuki-minato},
  year    = {2026},
  url     = {https://github.com/suzuki-minato/neuroseg3d},
  version = {2.0.0}
}
```

When using the benchmark annotations, also cite the dataset: https://doi.org/10.5281/zenodo.19812777

## License

MIT — see [LICENSE](LICENSE).