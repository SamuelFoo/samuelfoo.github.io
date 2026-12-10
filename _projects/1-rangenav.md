---
title: "RangeNav: Task-Aligned LiDAR Range-Image Pretraining for Robot Navigation"
excerpt: "A compact LiDAR encoder pretrained on synthetic data for 360° robot navigation."
collection: projects
---

**Samuel Foo Enze**, Manthan Patel, Fan Yang, Linus Kramer, Pascal Roth, Marco Hutter, Cesar Cadena

[Project website](https://rangenav.github.io/) · [arXiv preprint (2026)](https://arxiv.org/abs/2610.29845)

RangeNav pretrains a 183,000-parameter encoder on synthetic panoramic LiDAR range images. It learns to reconstruct range images, segment objects by class, and predict a bird’s-eye view. The encoder is then frozen while a navigation policy is trained with reinforcement learning.

We deployed the policy zero-shot on a Unitree B2-W quadruped and tested it in dense crowds, low-light settings, and construction zones.
