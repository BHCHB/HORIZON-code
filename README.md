<p align="center">
  <img src="assets/favicon.svg" alt="HORIZON Logo" width="70">
  <h1 align="center">HORIZON: Recoverable Physical-Domain Expansion for Policy Generalization</h1>
  <p align="center">
    <strong>ICLR 2027</strong>
  </p>
  <p align="center">
    <a href="https://github.com/BHCHB">Chenhao Bai</a><sup>1</sup>
    ·
    Liqin Lu<sup>2</sup>
    ·
    Kaijun Wang<sup>1</sup>
    ·
    <a href="https://oliverchhhh.github.io/">Hui Chen</a><sup>1</sup>
    <br>
    <a href="https://chuan-10.github.io/">Jin-Chuan Shi</a><sup>1</sup>
    ·
    Yuyang Liu<sup>1</sup>
    ·
    <a href="https://stan-haochen.github.io/">Hao Chen</a><sup>1,*</sup>
    ·
    <a href="https://cshen.github.io/">Chunhua Shen</a><sup>1,*</sup>
  </p>
  <p align="center">
    <sup>1</sup>Zhejiang University, State Key Lab of CAD &amp; CG &nbsp;·&nbsp; <sup>2</sup>Zhejiang University of Technology &nbsp;·&nbsp; <sup>*</sup>Corresponding authors
  </p>
  <h3 align="center">
    <a href="https://arxiv.org/abs/2606.05143">Paper</a> |
    <a href="https://bhchb.github.io/horizon/">Project Page</a> |
    <a href="https://huggingface.co/papers/2606.05143">Hugging Face</a>
  </h3>
</p>

<p align="center">
  <img src="assets/teaser.png" alt="HORIZON Progressive Expansion and Control Capability" width="100%">
</p>

<p align="center">
We introduce <strong>HORIZON</strong>, a recoverable curriculum that treats physical-domain expansion in on-policy reinforcement learning as a coupled update of the training distribution and learning state.
</p>

## Method
<p align="center">
  <img src="assets/pipeline.png" alt="HORIZON Checkpointed Expansion Pipeline" width="100%">
</p>

<strong>Overview of HORIZON.</strong>
Each expansion phase proposes wider physical-randomization ranges for one domain group and runs bounded PPO training with a 32-step KV-cached decoder-only transformer actor and a privileged critic. A candidate expansion is committed only when both candidate-range feasibility ($L_k$) and one-rollout retention under previously accepted ranges ($C_k$) hold. Upon rejection, HORIZON restores both the accepted physical ranges and the full checkpointed learning state (actor, critic, optimizer, learning rate, and enabled observation normalizers) while retaining the failed boundary for finer $\alpha$-bracketed refinement.

## TODOs
- [x] Release Paper &amp; Project Page.
- [ ] Release Training &amp; Evaluation Code.
- [ ] Release Pretrained Checkpoints.

## Citation
If you find our work useful for your research, please consider citing:

```bibtex
@article{bai2026horizon,
  title         = {HORIZON: Recoverable Physical-Domain Expansion for Policy Generalization},
  author        = {Bai, Chenhao and Lu, Liqin and Wang, Kaijun and Chen, Hui and
                   Shi, Jin-Chuan and Liu, Yuyang and Chen, Hao and Shen, Chunhua},
  journal       = {arXiv preprint arXiv:2606.05143},
  year          = {2026},
  eprint        = {2606.05143},
  archivePrefix = {arXiv},
  url           = {https://arxiv.org/abs/2606.05143}
}
```

## Contact
If you have any questions, please open an issue on this repository or contact us at `0925921@zju.edu.cn`.

## Acknowledgements
This project is built on top of open-source robotics and reinforcement learning frameworks including [Isaac Lab](https://github.com/isaac-sim/IsaacLab) and [RSL-RL](https://github.com/leggedrobotics/rsl_rl). We thank the authors for their great open-source contributions.
