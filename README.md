# Hyperpolarised Gas MRI Segmentation

Trained deep learning model that segments the ventilated lung on hyperpolarised gas MRI.

## Paper

If you use this model, please cite:

Astley JR, Biancardi AM, Hughes PJC, Marshall H, Smith LJ, Collier GJ, Eaden JA, Weatherley ND, Hatton MQ, Wild JM, Tahir BA. **Large-scale investigation of deep learning approaches for ventilated lung segmentation using multi-nuclear hyperpolarized gas MRI**. *Scientific Reports*, 2022. [https://doi.org/10.1038/s41598-022-14672-2](https://doi.org/10.1038/s41598-022-14672-2)

An earlier version of this work: [MICCAI Thoracic Image Analysis 2020](https://doi.org/10.1007/978-3-030-62469-9_3).

The model runs with NiftyNet and TensorFlow 1.15, which are no longer maintained. Use **Linux (x86_64)**.

## 1. Install

You need [conda](https://docs.conda.io) and [Git LFS](https://git-lfs.com) (the trained model is stored with Git LFS).

```bash
git lfs install
git clone https://github.com/josh-astleyK/Hyperpolarised-Gas-MRI-Segmentation.git
cd Hyperpolarised-Gas-MRI-Segmentation
conda env create -f environment.yml
conda activate hyperpolarised-gas-mri-segmentation
```

## 2. Prepare your images

Put your hyperpolarised gas (129Xe) ventilation MRI scans in a folder called `input/`, one 3D NIfTI file (`.nii` or `.nii.gz`) per scan.

## 3. Run inference

From the repository folder:

```bash
bash run_inference.sh
```

Each segmentation is saved as `output/window_seg_<file name>__niftynet_out.nii.gz` (1 = ventilated lung, 0 = background).

Before running on a different set of images, delete the file lists left by the previous run:

```bash
rm -f model/*.csv
```

## Troubleshooting

If a result looks poor, for example with very anisotropic or unusually formatted images, try changing these
settings in the configuration file: `border` (for example `(8, 8, 8)`), `spatial_window_size`, `axcodes` or
`volume_padding_size`. Each image must be at least as large as the inference window after resampling to 1 mm.

## Testing

Installation and inference were tested on Linux (CPU) using synthetic images.

## Intended use

Research use only. This is not a medical device and must not be used for clinical decision-making.
