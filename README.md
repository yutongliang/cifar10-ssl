# Self-supervised learning on CIFAR-10

How much do unlabeled images help when only 1% of the training labels are
available? We compared RotNet, SimCLR and SimSiam using the same ResNet-50
backbone and downstream evaluation. We also tested what happens when SimCLR
treats rotated views as positives.

[Report](docs/report.pdf) · [Supplement](docs/supplement.pdf) · [Updated poster](docs/poster.pdf) · [Experiment settings](docs/experiments.md)

## Results

CIFAR-10 test accuracy (%) for one seed and pretraining batch size 256.
The first four columns use fine-tuning. The last column uses all labels
to train a linear classifier on frozen features.

| Method | 1% | 3% | 5% | 10% | Linear |
|---|---:|---:|---:|---:|---:|
| SimCLR | **89.1** | **90.3** | **90.6** | **91.2** | **92.7** |
| SimSiam | 59.1 | 73.1 | 78.1 | 83.9 | 85.8 |
| RotNet | 36.5 | 69.5 | 73.8 | 82.5 | 20.5 |
| Supervised from scratch | 31.4 | 42.3 | 55.1 | 72.0 | — |

**Why did RotNet score only 20.5%?** The shared classifier struggled to fit
its features. Standardizing those same features and fitting a linear classifier
to convergence gave 81.9%. [Probe analysis](docs/RotNet.md)

**What changed with rotation?** On rotated test images, RotCLR reached 73.0%
versus 35.9% for SimCLR with the saved BatchNorm statistics. The scores changed
substantially when we recalibrated those statistics. The comparison also
changes the number of views per image. [RotCLR analysis](docs/RotCLR.md)

## Reproduce the figures

From the repository root in a fresh Python 3.10 environment, run the commands
below. They use saved results and synthetic tests. No GPU or dataset is needed.

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests
python scripts/plot_r50.py
python scripts/plot_rotnet_b7.py
python scripts/plot_rotnet_part2.py
```

| Study | Code and results |
|---|---|
| ResNet-50 comparison, 97 runs | [RotNet](cifar_ssl/) · [SimCLR, SimSiam and shared evaluation](SimCLR_SimSiam/) · [Metrics](results/r50/) |
| RotCLR follow-up, 15 runs | [Training](cifar_ssl/pretrain_rotclr.py) · [Rotation probes](results/r50/rotation/) · [Calibration grids](results/r50/angle_bn/) |
| Earlier ResNet-20 study | [Pretraining grid](experiments/rotnet/) · [Results](results/rotnet/) |

For new runs, see the [training commands](docs/experiments.md#training-commands).
This archive omits datasets, checkpoints, cluster scripts and raw scheduler logs.
Paths in the saved results are relative. The course PDFs retain the original
repository address. For the public archive, use
[yutongliang/cifar10-ssl](https://github.com/yutongliang/cifar10-ssl).

## Team

Duke University · ECE 661 · Team 38 · Fall 2026

- **Yutong Liang** led RotNet training, the probe analysis and the RotCLR
  extension, prepared figures and drafted the report and poster.
- **Pengyu Li** led SimCLR, SimSiam and the supervised baselines, built the
  shared evaluation scripts and label splits, and assembled the poster.

Both authors revised the report and poster. The [final report](docs/report.pdf)
documents the division of work and the tools used. [MIT license](LICENSE)
