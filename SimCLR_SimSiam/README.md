# SimCLR, SimSiam and supervised baselines

Pengyu Li trained the baseline models and built the shared ResNet-50 evaluation.
[Experiment settings](../docs/experiments.md) · [Results](results/)

| Task | Implementation |
|---|---|
| Contrastive pretraining | [SimCLR](SimCLR/pretrain_b9.py) |
| Siamese pretraining with a stop-gradient target | [SimSiam](SimSiam/pretrain_simsiam.py) |
| Train a classifier on frozen features | [Linear evaluation](SimCLR/linear_eval_b9.py) |
| Train or fine-tune with 1%, 3%, 5% or 10% of labels | [Training](Baseline/train_labeled.py) · [Nested splits](Baseline/splits/cifar10_seed0_nested.json) |

From the repository root, regenerate the plot and CSV from the saved metrics.

```bash
python SimCLR_SimSiam/SimCLR/plot_all_linear_evals.py
python SimCLR_SimSiam/analysis/build_data_scarcity_summary.py
```

The [linear evaluation](results/linear/) covers 40 checkpoints. The
[limited-label study](results/data_scarcity/) covers 16 fine-tuning runs
and seven supervised baselines. The 1% subset has only 500 examples,
so there is no supervised run with batch size 1,024 at that fraction.
