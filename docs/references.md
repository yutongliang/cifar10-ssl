# References

| Paper | What to read |
|---|---|
| [SimCLR · Chen et al., 2020](https://arxiv.org/abs/2002.05709) | Augmentation and training recipe, Figure B.7 batch/epoch comparison, Section 6 label-efficiency experiment |
| [RotNet · Gidaris et al., 2018](https://arxiv.org/abs/1803.07728) | Rotation task and CIFAR feature evaluation in Section 3.1, limited-label comparison in Figure 5 |
| [SimSiam · Chen and He, 2021](https://arxiv.org/abs/2011.10566) | Predictor and stop-gradient in Section 3, CIFAR recipe in Appendix D |
| [Rotation as positive or negative · Miyai et al., 2023](https://arxiv.org/abs/2210.12681) | Closest prior work to [RotCLR](RotCLR.md): "rotation PDA" in Section 4.2 and Table 2 |
| [E-SSL · Dangovski et al., 2022](https://arxiv.org/abs/2111.00899) | SimCLR with rotation predicted or ignored on CIFAR-10, Table 1 |
| [Addepalli et al., 2022](https://arxiv.org/abs/2210.09866) | SimCLR with rotation prediction on CIFAR-10, Table 5 |
| [LooC · Xiao et al., 2021](https://arxiv.org/abs/2008.05659) | MoCo with rotation augmentation, Table 1 |
| [SupCon · Khosla et al., 2020](https://arxiv.org/abs/2004.11362) | Contrastive loss with several positives, Equation 2 |
| [Poly-View · Shidani et al., 2024](https://arxiv.org/abs/2403.05490) | Contrastive learning with more than two views |
| [ResNet · He et al., 2016](https://arxiv.org/abs/1512.03385) | CIFAR ResNet-20 architecture in Section 4.2 |
| [LARS · You et al., 2017](https://arxiv.org/abs/1708.03888) | Layer-wise learning-rate scaling for large batches |

Implementation references are available in the
[SimCLR repository](https://github.com/google-research/simclr), its
[learning-rate scheduler](https://github.com/google-research/simclr/blob/master/tf2/model.py),
and the [SimSiam repository](https://github.com/facebookresearch/simsiam).
