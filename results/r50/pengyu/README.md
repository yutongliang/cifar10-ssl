# SimCLR, SimSiam and supervised results (Pengyu)

Generated from Pengyu's raw metric files in `SimCLR_SimSiam/results/`.

- `finetune.csv`: whole-network fine-tunes from `data_scarcity/`, plus the supervised
  baseline trained from scratch (`experiment = supervised`). SSL fine-tunes all use
  downstream batch 256, so `batch_size` here is the *pretraining* batch for SimCLR and
  SimSiam and the *training* batch for the supervised rows. Supervised batch 1024 at 1%
  does not exist because the 500-image subset is smaller than one batch.
- `linear.csv`: frozen-encoder linear evaluation from `linear/`, 100% labels, every 100
  pretraining epochs.
