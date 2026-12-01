# DanceNet: A Feature Dependency Learning Network for Fine-Grained Sports Dance Recognition


## Overview

This repository provides dance recognition models for the intersection of artificial intelligence and sports.

## Repository Structure

```python
DanceNet/
├── test_exp_1.ipynb            # DanceNet testing code
├── train_exp_1.ipynb           # DanceNet training code
├── figs/                       # Experimental results figures
│   ├── confusion_matrix.png    
│   ├── tsne_features_2d.png    
│   ├── training_curves_Dance12_swin_transformer_v2_b_DanceNet.png   
├── data/
│   ├──Dance8/                  # dance8 dataset
│   │   ├──train/               # Train datasets
│   │   │   ├──Belly/           # Dance category images
│   │   │   ...
│   │   ├──test/                # Test datasets
│   │   │   ├──Belly/           # Dance category images
│   │   │   ...
│   ├──Dance12/                 # dance12 dataset
│   │   ├──train/               # Train datasets
│   │   │   ├──Belly/           # Dance category images
│   │   │   ...
│   │   ├──test/                # Test datasets
│   │   │   ├──Belly/           # Dance category images
│   │   │   ...
│   ├──Dance20/                 # dance20 dataset
│   │   ├──train/               # Train datasets
│   │   │   ├──Belly/           # Dance category images
│   │   │   ...
│   │   ├──test/                # Test datasets
│   │   │   ├──Belly/           # Dance category images
│   │   │   ...
├── save_models/
│   ├── best_Dance12_swin_transformer_v2_b.pth # Saved the pretrained model
requirements.txt                # Python development environment package      
README.md                       # Readme file
```

## Installation

### Prerequisites
- Anaconda
- Python 3.10.18 (newer versions may also work)
- Pytorch 1.13.1+cu117 (newer versions may also work)
- CUDA-compatible GPU (recommended: 16GB+ VRAM)
- Tested on Windows10

### Context

This project was developed and tested on Anaconda, so the commands and examples below assume a Anaconda command environment. 

### Setup Environment

```bash
# Clone the repository
git clone https://github.com/your-org/RADE-Net.git
cd DanceNet

# Create and activate a virtual environment
conda create -n pytorch113 python=3.10
conda activate pytorch113

# Install dependencies
# Pytorch-GPU (default)
pip install torch==1.13.1+cu117 torchvision==0.14.1+cu117 torchaudio==0.13.1 --extra-index-url https://download.pytorch.org/whl/cu117
# Pytorch-CPU (If your computer don't have GPU)
pip install torch==1.13.1+cpu torchvision==0.14.1+cpu torchaudio==0.13.1 --extra-index-url https://download.pytorch.org/whl/cpu

pip install -r requirements.txt   # Optional: --no-cache-dir

# Install code editor
pip install jupyterlab
# Verify if jupyterlab is installed successfully
jupyter lab --version
```

### How to train and test

```bash
# First, activate the virtual environment
conda activate pytorch113

# Then, run the jupyter lab
jupyter lab 

# Open the train_our_exp_1.ipynb and and execute commands step by step in the jupyterlab

```

*Note*: If the installation of jupyterlab and pytorch fails for any reason, please refer to the original implementation and installation instructions in the [jupyterlab official repository](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html) and [pytorch official repository](https://pytorch.org/get-started/previous-versions/).

## Dataset Preparation

### Downloading Dance12 dataset

1. Download the Dance12 dataset from the [official repository](https://sites.google.com/view/syd-net/home.)
2. The dataset should contain:
   - `train/` — 12 categories of dance image folders
   - `test/` — 12 categories of dance image folders
*Note*: Some leaked data are listed in the duplicate_data folder, which can be deleted when using the dance12 dataset.

## License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.

## Citation

If you use our project in your research, please cite:

```bibtex
@article{
}
```
