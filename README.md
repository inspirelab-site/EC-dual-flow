<div align="center">

# Beyond Gaussian Assumptions
### Distribution-Aware Channel Capacity for Effective Connectivity

**Jianan Jian · Jacob Kang · Nurahmed Multezem · Benjamin Li · Nan Xu**

[![arXiv](https://img.shields.io/badge/arXiv-2609.32774-b31b1b.svg)](https://arxiv.org/abs/2609.32774)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2025a-0076A8.svg)](#requirements)
[![License: MIT](https://img.shields.io/badge/License-MIT-687687.svg)](LICENSE)

[Paper](https://arxiv.org/abs/2609.32774) · [Overview](#overview) · [Installation](#installation) · [Quick demo](#quick-demo) · [Code](#repository-structure) · [Citation](#citation)

</div>

MATLAB implementation of **distribution-aware channel capacity for effective-connectivity estimation** from multivariate brain time series.

## Overview

The method models each directed interaction as a finite-impulse-response (FIR) communication channel and estimates its information-carrying capacity while retaining the empirical distribution of fitted residual noise. A Dual-flow estimator jointly optimizes the admissible input distribution and estimates output entropy using normalizing flows.

<img width="8512" height="2252" alt="image" src="https://github.com/user-attachments/assets/047eb72d-3912-42c1-9702-7ef2e97e5806" />

The generator searches over inputs under a power constraint, while observer flows estimate output and residual entropy. Repeating the estimation for directed ROI pairs produces a capacity-weighted connectivity matrix.

The repository also includes Gaussian channel capacity and pairwise Granger causality for comparison.

## Repository Structure

```text
startup.m                      Add source, data, and scripts to the MATLAB path
scripts/run_demo_legacy.m      Two-ROI tutorial
data/example_data.mat         Example time-series matrix
src/capacity/                  Pairwise and sliding-window capacity estimation
src/networks/                  DualNet architecture, coupling layers, and training
src/baselines/granger_cause.m  Granger-causality baseline
```

## Requirements

Tested with **MATLAB R2025a** and the following toolboxes:

- Deep Learning Toolbox
- Optimization Toolbox
- Statistics and Machine Learning Toolbox
- Parallel Computing Toolbox

A supported NVIDIA GPU is recommended for DualNet training. The estimator also supports CPU execution for smaller examples.

## Installation

Clone or download the repository:

```bash
git clone https://github.com/inspirelab-site/EC-dual-flow.git
cd EC-dual-flow
```

From the repository root in MATLAB, run:

```matlab
startup
```

## Quick Demo

From the repository root in MATLAB:

```matlab
startup
run('scripts/run_demo_legacy.m')
```

The tutorial loads `data/example_data.mat` (100 time points, 2 ROIs), evaluates both directed pairs in one window, and prints the evaluation time for each pair. It saves `CC_gauss` (GCap in the paper), `CC_distn` (Dual-flow), and `GC` (Granger causality) to `scripts/EC_estimated.mat`.

## Input Data Format

Use a `.mat` file containing a variable named `data`, with shape:

```text
nTimepoints x nROI
```

Rows are time points; each column is one ROI or signal.

## Running on Your Own Data

```matlab
startup
D = load('path/to/your_data.mat');
S = D.data;

Nmax = 15;               % maximum FIR model order
Lwin = inf;              % use the whole time series
Lovp = 0;                % window overlap
useAcceleration = false;
numWorkers = 2;

[Nh, R_std, R_bic, CC_gauss, CC_distn, win_ind] = ...
    nnls_mat(S, Lwin, Lovp, Nmax, useAcceleration, numWorkers);
```

Use a finite `Lwin` and the desired overlap `Lovp` for sliding-window estimation.

## Acceleration

One switch enables both `dlaccelerate` for the gradient computation and `parfor` for concurrent pair evaluation. Set these options in the tutorial or pass them to `nnls_mat`:

```matlab
useAcceleration = true; % false = local execution without dlaccelerate
numWorkers = 2;         % number of concurrent workers; default is 2
```

Four-argument calls to `nnls_mat` default to acceleration off. DualNet uses a training sequence length of **`T = 256`** in both modes; this is separate from the number of recorded time points or the analysis-window length.

When enabled, the code creates a process pool with the requested worker count, replacing a pool of a different size or type. GPU workers share the GPU selected in the MATLAB client. The two-ROI tutorial has two directed pairs, so two workers cover all available pairs. CUDA MPS is not configured automatically.

Each directed pair and window prints its elapsed time in seconds, including FIR fitting and DualNet training, excluding pool startup. Initialization and residual sampling are stochastic, so estimates can vary between runs.

## Output Variables

`nnls_mat` returns:

| Variable | Description |
|---|---|
| `Nh` | Selected FIR model order |
| `R_std` | Simple correlation between source and target |
| `R_bic` | Correlation between the fitted output and target; legacy variable name |
| `CC_gauss` | Gaussian channel-capacity estimates (GCap in the paper) |
| `CC_distn` | Distribution-aware channel-capacity estimates (Dual-flow in the paper) |
| `win_ind` | Starting index of each window |

Pairwise outputs have shape `nROI x nROI x nWindows`, with `NaN` on the diagonal. `win_ind` has shape `1 x 1 x nWindows`. A pair with no fitted channel (`Nh = 0`) has `CC_distn = NaN` and skips DualNet training.

The tutorial additionally computes `GC`, the pairwise Granger-causality F-statistic. Its saved `.mat` file contains only `CC_gauss`, `CC_distn`, and `GC`; the other outputs remain in the MATLAB workspace.

## Direction Convention

For capacity matrices, entry `(i, j, t)` represents **ROI `i` -> ROI `j`** in window `t`.

The tutorial stores Granger causality with the same source-to-target convention. Since `granger_cause(x, y, ...)` tests whether `y` Granger-causes `x`, it calls:

```matlab
granger_cause(S(:, j), S(:, i), alpha, max_lag)
```

## Notes on Pretrained Models

No pretrained model is required. DualNet is trained separately for each fitted channel and residual distribution.

## Citation

If you use this code or build on the method, please cite the [paper](https://arxiv.org/abs/2609.32774):

```bibtex
@article{jian2026beyond,
  title={Beyond Gaussian Assumptions: Distribution-Aware Channel Capacity for Effective Connectivity},
  author={Jian, Jianan and Kang, Jacob and Multezem, Nurahmed and Li, Benjamin and Xu, Nan},
  journal={arXiv preprint arXiv:2609.32774},
  year={2026},
  url={https://arxiv.org/abs/2609.32774}
}
```

## License

The original project code is released under the [MIT License](LICENSE). The Granger-causality baseline by Chandler Lutz retains its original BSD 2-Clause terms; see [third-party notices](THIRD_PARTY_NOTICES.md).
