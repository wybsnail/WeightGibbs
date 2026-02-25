# Advanced Gibbs Sampling Benchmarks

A comprehensive MATLAB toolbox for benchmarking advanced Gibbs sampling strategies and MCMC variants. This repository implements and compares state-of-the-art sampling methods across various probabilistic models, including Gaussian distributions, Markov Random Fields (MRF), and Latent Dirichlet Allocation (LDA).

## 🚀 Key Features

### 1. Sampling Methods
- **WGibbs (Weighted Gibbs)**: Prioritizes coordinates with higher local energy variance to accelerate convergence.
- **SSGibbs (Systematic Scan)**: Standard raster/deterministic scan.
- **USGibbs (Uniform Random Scan)**: Standard random scan without replacement.
- **Adaptive-Gibbs (AMCMC)**: Uses Robbins-Monro style adaptation to learn optimal scan probabilities.
- **Split-Gibbs (SK-ROCK variant)**: A continuous relaxation approach using stabilized Langevin dynamics (SK-ROCK) for categorical/discrete targets.
- **WGibbs+**: An enhanced sampler combining checkerboard parallel updates with Swendsen-Wang cluster flips for rapid mixing in discrete models.

### 2. Probabilistic Models & Benchmarks
- **Toy Experiments**: Benchmarking sampling efficiency on high-dimensional Gaussian targets with varied correlation structures.
- **MRF Image Denoising**: Applying Gibbs variants to Ising/Potts models for structured image restoration.
- **LDA (Topic Modeling)**: Collapsed Gibbs sampling for document topic discovery.
- **GMM (Gaussian Mixture Models)**: Clustering and parameter estimation via latent variable sampling.

### 3. Comprehensive Analytics
- **Convergence Metrics**: KL Divergence, Hellinger Distance, and Mean RMSE vs. Iterations/Time.
- **Efficiency Metrics**: Effective Sample Size (ESS) per second and per update.
- **Visualization**: Heatmaps of learned scan weights, denoising visual results, and 2D/3D sample distribution plots.

## 🛠 Directory Structure

- `methods/`: Core sampling algorithm implementations.
- `experiments/`: Main entry point scripts for benchmarking.
- `modules/`: External dependencies and submodules (AMCMC, LS-MCMC).
- `data/`: Datasets and resource files.
- `assets/`: Representative result images and visual documentation.

## 🏃 Usage

1. **Setup**: Add the repository and submodules to your MATLAB path.
   ```matlab
   addpath(genpath('.'));
   ```
2. **Run Experiments**:
   - `experiments/Toyexperiment.m`: Comparative study on Gaussian targets.
   - `experiments/mrf_demo.m`: Image denoising benchmark.
   - `experiments/lda_demo.m`: Topic modeling evaluation.
   - `experiments/efficiency_experiment.m`: Detailed performance analysis (ESS, time).

---
*This repository is designed for researchers and practitioners interested in MCMC acceleration and adaptive sampling strategies.*
