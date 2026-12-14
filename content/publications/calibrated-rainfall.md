+++
title = "Calibrated Probabilistic Rainfall Forecasts with Conservative Diffusion Models"
date = 2026-12-01
description = "A diffusion model for precipitation that conserves water mass and stays calibrated at long lead times."

[extra]
authors = ["Elena Márquez", "Tomás Rivas", "Ana Beltrán", "Jorge L. Cruz"]
venue = "Advances in Neural Information Processing Systems (NeurIPS)"
type = "conference"
featured = true
note = "Spotlight"
links = [
  { type = "pdf", url = "https://example.org/papers/calibrated-rainfall.pdf" },
  { type = "arxiv", url = "https://arxiv.org/" },
  { type = "code", url = "https://github.com/" },
  { type = "slides", url = "https://example.org/slides.pdf" },
]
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

Diffusion models produce sharp precipitation fields, but their samples often violate conservation of water mass and become overconfident at long lead times. We introduce a conservative sampler that projects each denoising step onto the set of fields with the correct total mass, and a calibration loss computed on the continuous ranked probability score.

On three regional datasets, the method reduces the CRPS by 11% relative to the best baseline and keeps the spread–skill ratio close to one up to ten days ahead.

## Highlights

- Mass conservation is enforced exactly, with no extra training cost.
- Calibration improves most for extreme events, where it matters for flood warnings.
- Code and trained models are available for research use.
