+++
title = "The CRPS, explained with one picture"
date = 2026-10-12
description = "Why the continuous ranked probability score rewards forecasts that are both sharp and honest."

[extra]
show_reading_time = true
+++

A point forecast says *it will rain 12 mm*. A probabilistic forecast says *there is a 60% chance of more than 10 mm*. To compare them fairly, we need a score that looks at the whole distribution.

The **continuous ranked probability score** (CRPS) does exactly that. It measures the squared distance between the forecast's cumulative distribution and a step function placed at the observed value.

> A good probabilistic forecast is as sharp as possible, subject to being calibrated.

## Two properties worth remembering

1. For a single number, the CRPS reduces to the absolute error, so it is easy to compare with deterministic models.
2. It is a *proper* score: you cannot improve it by reporting something other than what you believe.

| Forecast | Spread | CRPS (mm) |
|---|---|---|
| Deterministic | none | 4.1 |
| Overconfident ensemble | narrow | 3.6 |
| Calibrated ensemble | wide enough | 2.7 |

In code, with an ensemble of samples:

```python
import numpy as np

def crps_ensemble(samples, obs):
    samples = np.sort(samples)
    term1 = np.mean(np.abs(samples - obs))
    term2 = np.mean(np.abs(samples[:, None] - samples[None, :])) / 2
    return term1 - term2
```
