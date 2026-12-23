# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Changed

- **The `"Z-score"` mode of the MAD observers computes the Z-score of the
  paper** (Equation 8 of "When BGP Goes MAD"). `compute_Z_score` returns
  `(w - mean) / max(std, H_stats_dampening)`, signed, with the sample standard
  deviation (`ddof=1`). It used to return `(w - mean)**2 / max(var,
  H_stats_dampening)` with the population variance. `MADObserver`,
  `MADStaticObserver` and `MADStarObserver` share the function, so all three
  are affected.

## 0.1.0

First release.
