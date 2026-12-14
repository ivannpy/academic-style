+++
title = "Calibrated Probabilistic Rainfall Forecasts with Conservative Diffusion Models"
date = 2026-12-01
description = "Un modelo de difusión para precipitación que conserva la masa de agua y se mantiene calibrado a plazos largos."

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

## Resumen

Los modelos de difusión producen campos de precipitación nítidos, pero sus muestras suelen violar la conservación de la masa de agua y se vuelven demasiado seguras a plazos largos. Proponemos un muestreador conservativo que proyecta cada paso de eliminación de ruido sobre el conjunto de campos con la masa total correcta, y una pérdida de calibración basada en el CRPS.

En tres conjuntos de datos regionales, el método reduce el CRPS un 11 % respecto a la mejor línea base y mantiene la razón dispersión–habilidad cerca de uno hasta diez días de anticipación.

## Puntos clave

- La conservación de masa se impone de forma exacta, sin costo adicional de entrenamiento.
- La calibración mejora sobre todo en eventos extremos, donde importa para las alertas de inundación.
- El código y los modelos entrenados están disponibles para uso en investigación.
