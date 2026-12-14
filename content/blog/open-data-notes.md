+++
title = "Notes on publishing climate datasets"
date = 2026-05-03
description = "What I learned releasing a benchmark: licences, file formats and documentation."
+++

Releasing RainBench-MX took longer than training any model on it. These are the decisions that mattered most.

- **Licence first.** Station data came with three different licences; the most restrictive one decides what you can publish.
- **One format.** We ship Zarr only, with a short script to convert to NetCDF.
- **A datasheet.** Every variable has its units, source and known problems written down.
