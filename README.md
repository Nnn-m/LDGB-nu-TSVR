# LDGB-ν-TSVR

Selected code excerpts and algorithm overview for granular-ball-based ν-twin support vector regression and its application to PM2.5 concentration forecasting.

## Overview

The method represents training samples using granular balls and uses local-density information to construct robust ball-level representations. Two ν-twin regression functions are fitted, and their predictions are averaged. The application considers direct PM2.5 forecasting across multiple monitoring stations and forecast horizons.

## Repository contents

| Path | Description |
| --- | --- |
| [`src/granular_ball_excerpt.py`](src/granular_ball_excerpt.py) | Selected ball-level representation operations |
| [`src/twin_regression_excerpt.py`](src/twin_regression_excerpt.py) | Selected prediction aggregation and training interface |
| [`docs/algorithm_framework.md`](docs/algorithm_framework.md) | High-level algorithm and application workflow |

## Algorithm at a glance

```mermaid
flowchart TD
    A[Training samples] --> B[Granular-ball generation]
    B --> C[Local-density-weighted representation]
    C --> D1[First ν-twin regression subproblem]
    C --> D2[Second ν-twin regression subproblem]
    D1 --> E[Average of two predictions]
    D2 --> E
    E --> F[Regression output]
```

## Scope of this release

This repository provides **illustrative code excerpts only**. It is not a complete implementation or a reproducibility package. The full granular-ball construction procedure, parameter settings, optimization solvers, feature mapping, data preprocessing, trained models, and experiment runners are not included. The selected fragments show operations shared by the supplied development scripts and should not be interpreted as a specification of every experiment configuration.

There is no end-to-end training or evaluation entry point. The material is provided for academic reference. No open-source license is granted by this repository; applicable copyright rights are reserved.
