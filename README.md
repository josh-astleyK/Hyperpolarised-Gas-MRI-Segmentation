# Hyperpolarised Gas MRI Segmentation

Segmentation of the ventilated lung on hyperpolarised gas MRI with a 3D convolutional neural network. This repository contains the trained model and the configuration needed to run inference.

> **Legacy software.** The model uses [NiftyNet](https://github.com/NifTK/NiftyNet) with TensorFlow 1.15, both of
> which are no longer maintained. Use Linux x86_64. Installation from `environment.yml` and CPU inference were
> checked on Linux using synthetic images; GPU inference has not been re-tested. The standard TensorFlow 1.15
> package does not run on Apple silicon.

## Installation

```bash
git lfs install
git clone https://github.com/josh-astleyK/Hyperpolarised-Gas-MRI-Segmentation.git
cd Hyperpolarised-Gas-MRI-Segmentation
conda env create -f environment.yml
conda activate hyperpolarised-gas-mri-segmentation
```

A CPU is used by default. For GPU inference install `tensorflow-gpu==1.15.*` with a matching CUDA toolkit and set
`num_gpus` in `config_inference.ini`.

## Usage

Hyperpolarised gas (129Xe) ventilation MRI as NIfTI files in `input/`.

```bash
bash run_inference.sh
```

Segmentations are written to `output/` as `window_seg_<subject>__niftynet_out.nii.gz` (1 = segmented region).
NiftyNet also writes file lists and logs into `model/`; delete `model/*.csv` before running on a new set of files.

## Troubleshooting

For anisotropic or unusually formatted images, try changing `border` (for example `(8, 8, 8)`),
`spatial_window_size`, `axcodes` or `volume_padding_size` in `config_inference.ini`.

## Intended use

Research use only. Not a medical device and not for clinical decision-making. The model was trained at the
University of Sheffield; check the paper for the data it was developed on.

## Paper

Astley JR, Biancardi AM, Hughes PJC, Marshall H, Smith LJ, Collier GJ, Eaden JA, Weatherley ND, Hatton MQ, Wild JM, Tahir BA. **Large-scale investigation of deep learning approaches for ventilated lung segmentation using multi-nuclear hyperpolarized gas MRI**. *Scientific reports*, 2022. https://doi.org/10.1038/s41598-022-14672-2
