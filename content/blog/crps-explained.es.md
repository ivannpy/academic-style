+++
title = "El CRPS, explicado con una imagen"
date = 2026-10-12
description = "Por qué el CRPS premia los pronósticos que son nítidos y honestos a la vez."

[extra]
show_reading_time = true
+++

Un pronóstico puntual dice *lloverán 12 mm*. Un pronóstico probabilístico dice *hay 60 % de probabilidad de que caigan más de 10 mm*. Para compararlos con justicia necesitamos una medida que considere toda la distribución.

El **CRPS** (*continuous ranked probability score*) hace exactamente eso: mide la distancia cuadrática entre la distribución acumulada del pronóstico y un escalón colocado en el valor observado.

> Un buen pronóstico probabilístico es tan nítido como sea posible, siempre que esté calibrado.

## Dos propiedades que conviene recordar

1. Para un solo número, el CRPS se reduce al error absoluto, así que es fácil compararlo con modelos deterministas.
2. Es una medida *propia*: no se puede mejorar reportando algo distinto de lo que uno cree.
