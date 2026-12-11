<div align="center">

# 🍕 Custom Datasets & Data Augmentation in PyTorch

**Building an image classification pipeline on your own image folders, with a hand-written `Dataset` class, data augmentation and a TinyVGG CNN trained from scratch.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![torchvision](https://img.shields.io/badge/torchvision-EE4C2C)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

</div>

---

## Overview

Public benchmark datasets are easy to load. Real projects usually start with a folder of images. This notebook builds the full pipeline for that case on a small three-class food dataset (**pizza, steak, sushi**):

```
Image folders  →  Dataset  →  Transforms & augmentation  →  DataLoader  →  TinyVGG  →  Training & loss curves
```

## What's inside

- 📥 **Data download and exploration**: walk the directory tree, view random images with their size and class.
- 🧩 **A custom `Dataset` class**: `ImageFolderCustom`, a subclass of `torch.utils.data.Dataset` that copies the behaviour of `torchvision.datasets.ImageFolder`, including a `find_classes()` helper that builds the class-to-index mapping.
- 🔄 **Data augmentation**: random horizontal flips and `TrivialAugmentWide`, with plots that compare original and transformed images.
- 🧠 **TinyVGG model**: a compact CNN with its architecture shown through `torchinfo`.
- 🔁 **Reusable training code**: `train_step()`, `test_step()` and a `train()` loop that records the results of every epoch.
- 📈 **Loss and accuracy curves**: `plot_loss_curves()` to spot overfitting and underfitting.

## Files

```
Custom-Datasets-revise/
└── custom_dataset.ipynb   # The complete pipeline, from download to loss curves
```

## Run it

```bash
git clone https://github.com/parsaestakhry/Custom-Datasets-revise.git
cd Custom-Datasets-revise
pip install torch torchvision torchinfo matplotlib requests tqdm jupyter
jupyter notebook custom_dataset.ipynb
```

The notebook downloads the pizza/steak/sushi image subset itself.

## Author

**Parsa Estakhri**: M.Sc. Embedded Systems Engineering, University of Freiburg
[GitHub](https://github.com/parsaestakhry) · [LinkedIn](https://www.linkedin.com/in/parsa-estakhri)
