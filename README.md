# Image Filtering and Morphology

A quantitative comparison of spatial filters and morphological operations on real images from three domains: **chest X-rays, industrial defects and satellite scenes**.

The question behind it: which operator suits each kind of image, and how do we measure it instead of judging by eye?

![Effect of each operator on a chest X-ray](figures/I01_montage.png)

## Findings

| Domain | Best operator | Why |
|---|---|---|
| Chest X-rays | Gaussian, low σ | Removes grain and keeps anatomy: SSIM up to **0.96** |
| Repetitive industrial textures | Median, r = 2 | Preserves edges in regular patterns: SSIM **0.98** |
| Fine defects | Unsharp masking | Makes the defect stand out from the background |
| Uniform backgrounds | Morphological opening | Merges fragmented regions into clean components |
| Rivers | Morphological closing | Reconnects broken linear structures |

## Images

![The nine images of the study](figures/originals_grid.png)

| Domain | Source |
|---|---|
| Medical | [Open-I, Indiana University Chest X-Ray Collection](https://openi.nlm.nih.gov/) |
| Industrial | [MVTec Anomaly Detection](https://www.mvtec.com/company/research/datasets/mvtec-ad) |
| Satellite | [EuroSAT](https://github.com/phelber/EuroSAT) |

## Method

- **Spatial filters:** Gaussian, median, unsharp masking, Sobel, Laplacian and Canny.
- **Morphology:** erosion, dilation, opening, closing, top-hat and black-hat.
- **Pipelines:** three chained sequences, such as median followed by unsharp masking.
- **Metrics:** SSIM for structural similarity, robust noise estimation (MAD), RMS contrast, edge density and connected components.

The full study is in the [report](report/report.pdf) (Spanish).

## Reproduce the figures

```bash
pip install -r requirements.txt
python scripts/make_figures.py
```

## Project structure

```
images/      the nine source images
figures/     generated figures
notebooks/   full experiment, from download to ranking
scripts/     figure generation
report/      report in PDF and LaTeX source
```

## Authors

Alejandro Morales Miranda, Paula Polo Cabas and Miguel Fernández Llamas. Computer Vision, Master's in Artificial Intelligence (UNIR, 2025-2026).

Each image keeps the licence of its dataset. MVTec AD is distributed under CC BY-NC-SA 4.0, for non-commercial use.
