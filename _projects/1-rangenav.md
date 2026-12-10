---
title: "RangeNav: Task-Aligned LiDAR Range-Image Pretraining for Robot Navigation"
excerpt: |
  <div class="media-row media-row--sm">
    <img src="/images/projects/rangenav/training.webp" width="293" height="200" loading="lazy" style="width: 293px; max-width: 100%;" alt="RangeNav’s pretraining pipeline and recurrent navigation policy" />
    <video controls loop playsinline preload="metadata" width="356" height="200" style="max-width: 100%; height: auto;" aria-label="RangeNav deployment excerpt">
      <source src="/images/projects/rangenav/deployments-excerpt.mp4" type="video/mp4" />
    </video>
  </div>
collection: projects
---

**Samuel Foo Enze**, Manthan Patel, Fan Yang, Linus Kramer, Pascal Roth, Marco Hutter, Cesar Cadena

[Project website](https://rangenav.github.io/) · [arXiv preprint (2026)](https://arxiv.org/abs/2610.29845)

<figure>
  <video controls loop playsinline preload="metadata" width="960" height="540" style="max-width: 100%; height: auto;" aria-label="RangeNav deployment excerpt" aria-describedby="rangenav-deployment-caption">
    <source src="{{ '/images/projects/rangenav/deployments-excerpt.mp4' | relative_url }}" type="video/mp4" />
    <a href="{{ '/images/projects/rangenav/deployments-excerpt.mp4' | relative_url }}">Watch the deployment excerpt</a>
  </video>
  <figcaption id="rangenav-deployment-caption">A 10-second excerpt from the deployment video.</figcaption>
</figure>

RangeNav pretrains a 183,000-parameter encoder on synthetic panoramic LiDAR range images. It learns to reconstruct range images, segment objects by class, and predict a bird’s-eye view. The encoder is then frozen while a navigation policy is trained with reinforcement learning.

We deployed the policy zero-shot on a Unitree B2-W quadruped and tested it in dense crowds, low-light settings, and construction zones.

<figure>
  <img src="{{ '/images/projects/rangenav/training.webp' | relative_url }}" width="2200" height="1504" loading="lazy" style="height: auto;" alt="A LiDAR range image feeds an encoder and three pretraining decoders. The frozen encoder then feeds a recurrent navigation policy alongside goal and proprioception inputs." />
  <figcaption>RangeNav’s pretraining pipeline and recurrent navigation policy.</figcaption>
</figure>
