+++
title = "Calibrated Probabilistic Rainfall Forecasts with Conservative Diffusion Models"
date = 2026-12-01
description = "A diffusion model for precipitation that conserves water mass and stays calibrated at long lead times."
template = "paper.html"
path = "calibrated-rainfall"     # served at example.org/calibrated-rainfall/

[extra]
authors = [
  { name = "Elena Márquez", url = "https://example.org", affiliations = [1], star = true, email = "elena@example.org" },
  { name = "Tomás Rivas", affiliations = [1], star = true },
  { name = "Ana Beltrán", affiliations = [2] },
  { name = "Jorge L. Cruz", affiliations = [1, 2], contact = "https://example.org/contact" },
]
affiliations = [
  { name = "Universidad del Valle Central", url = "https://example.org" },
  "Instituto Politécnico del Norte",
]
star = "Equal contribution"
venue = { name = "NeurIPS 2026", url = "https://neurips.cc" }
venue_short = "NeurIPS 2026"
type = "conference"
featured = true
note = "Spotlight"
links = [
  { type = "pdf", url = "https://example.org/papers/calibrated-rainfall.pdf" },
  { type = "arxiv", url = "https://arxiv.org/" },
  { type = "code", url = "https://github.com/" },
  { type = "slides", url = "https://example.org/slides.pdf" },
]
teaser = "teaser.webp"
teaser_alt = "Three samples of a precipitation field from the model."
teaser_caption = "Three samples for the same day. Each one conserves the total water mass of the coarse forecast."
footer = "© 2026 The authors. Text under CC BY 4.0."
bibtex = """
@inproceedings{marquez2026calibrated,
  title     = {Calibrated Probabilistic Rainfall Forecasts with Conservative Diffusion Models},
  author    = {M{\\'a}rquez, Elena and Rivas, Tom{\\'a}s and Beltr{\\'a}n, Ana and Cruz, Jorge L.},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026}
}
"""
+++

## Abstract

Diffusion models produce sharp precipitation fields, but their samples often violate conservation of water mass and become overconfident at long lead times. We introduce a conservative sampler that projects each denoising step onto the set of fields with the correct total mass, and a calibration loss based on the continuous ranked probability score.

## Method

Let `$x_0 \in \mathbb{R}^{H \times W}$` be a precipitation field and `$q(x_t \mid x_{t-1})$` the forward noising process. At every reverse step we project the denoised estimate onto the affine set of fields with total mass `$m$`:

{% <as.math> %}
\Pi_m(x) = x + \frac{m - \mathbf{1}^\top x}{HW}\,\mathbf{1},
\qquad
\mathcal{L} = \mathbb{E}\left[\operatorname{CRPS}(F_\theta, y)\right] + \lambda \sum_{t=1}^{T} \left\lVert \Pi_m(\hat{x}_t) - \hat{x}_t \right\rVert_2^2 .
{% </as.math> %}

The projection is exact and costs `$O(HW)$`, so it adds nothing noticeable to sampling time.

## Results

On three regional datasets the method reduces the CRPS by 11% relative to the best baseline and keeps the spread–skill ratio close to one up to ten days ahead.

{{ <as.figure src={["teaser.webp", "teaser.webp"]} alt={["Samples from the baseline.", "Samples from our model."]} caption="Baseline (left) and conservative sampler (right)." /> }}
