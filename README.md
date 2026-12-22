# Preparation for the International Olympiad in AI

Notebooks with tasks I solved while preparing for the 2026 International Olympiad in AI (IOAI). All three are image classification tasks.

## Tasks

| Notebook | Task | Method | Recorded result |
|---|---|---|---|
| [24-June-Task-FashionMNIST](24-June-Task-FashionMNIST) | Fashion-MNIST, 10 classes of clothing | A small convolutional network, augmentation, Optuna search | 85.65% validation accuracy in the best search trial |
| [29-June-Task-Spanish-TST](29-June-Task-Spanish-TST) | Scenes, 6 classes (buildings, forest, glacier, mountain, sea, street) | EfficientNetB0 transfer learning in Keras | 97.26% best validation accuracy |
| [MLCompete-59](MLCompete-59) | Cartoons, 4 classes (Pokemon, Tarzan, Snow White, Winnie the Pooh) | A pretrained torchvision model with a new final layer, in PyTorch | no validation score recorded |

## How to run

The files are Jupyter notebooks saved without the `.ipynb` ending. GitHub shows them as raw JSON. To open one locally, make a copy with the ending:

```bash
cp MLCompete-59 /tmp/MLCompete-59.ipynb
jupyter notebook /tmp/MLCompete-59.ipynb
```

The notebooks were written for Kaggle and read data from `/kaggle/input/`. The data is not in this repository. Attach the matching Kaggle competition or dataset, or change the paths.

## Licence

Our own code is under the [MIT licence](LICENSE). The competition data belongs to its owners.
