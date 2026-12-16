+++
title = "Calibrated Probabilistic Rainfall Forecasts with Conservative Diffusion Models"
date = 2026-12-01
description = "Un modelo de difusión para precipitación que conserva la masa de agua y se mantiene calibrado a plazos largos."
template = "paper.html"
path = "es/calibrated-rainfall"  # la traducción lleva el código del idioma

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
star = "Contribución igual"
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
teaser_alt = "Tres muestras de un campo de precipitación generadas por el modelo."
teaser_caption = "Tres muestras para el mismo día. Cada una conserva la masa total de agua del pronóstico grueso."
footer = "© 2026 Los autores. Texto bajo CC BY 4.0."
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

## Método

Sea `$x_0 \in \mathbb{R}^{H \times W}$` un campo de precipitación y `$q(x_t \mid x_{t-1})$` el proceso de ruido. En cada paso inverso proyectamos la estimación sobre el conjunto afín de campos con masa total `$m$`:

{% <as.math> %}
\Pi_m(x) = x + \frac{m - \mathbf{1}^\top x}{HW}\,\mathbf{1},
\qquad
\mathcal{L} = \mathbb{E}\left[\operatorname{CRPS}(F_\theta, y)\right] + \lambda \sum_{t=1}^{T} \left\lVert \Pi_m(\hat{x}_t) - \hat{x}_t \right\rVert_2^2 .
{% </as.math> %}

La proyección es exacta y cuesta `$O(HW)$`, así que no añade tiempo apreciable al muestreo.

## Resultados

En tres conjuntos de datos regionales, el método reduce el CRPS un 11 % respecto a la mejor línea base y mantiene la razón dispersión–habilidad cerca de uno hasta diez días de anticipación.

{{ <as.figure src={["teaser.webp", "teaser.webp"]} alt={["Muestras de la línea base.", "Muestras de nuestro modelo."]} caption="Línea base (izquierda) y muestreador conservativo (derecha)." /> }}
