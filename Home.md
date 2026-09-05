# Autotune Documentation Wiki

Welcome to the Autotune technical documentation wiki. Autotune is an automated phase-ordering compiler optimization framework and continuous integration performance guard for LLVM, C, and C++ workloads.

---

## Overview

Modern compilers such as Clang apply a fixed sequence of optimization passes when invoked with `-O3` or `-O2`. While these standard pipelines provide reasonable average performance across arbitrary codebases, they are inherently sub-optimal for specific computational kernels such as matrix operations, stencil computations, tensor contractions, and image filters. Certain pass orderings can inadvertently destroy loop properties before vectorization or fail to expose memory access patterns needed by downstream optimization phases.

Autotune addresses this limitation through:

1. **Phase-Ordering Exploration**: Exploring the combinatorial space of LLVM transformations using multi-fidelity genetic search and microarchitecture-aware seeds.
2. **Empirical Verification**: Directly executing candidate binaries under isolated, high-resolution timing harnesses rather than relying on analytical heuristics.
3. **Statistical Rigor**: Enforcing hypothesis testing (Mann-Whitney U test, p < 0.01) and effect size measurements (Cohen's d >= 0.8) to eliminate noise-induced false positives.
4. **Continuous Integration Performance Guarding**: Automated GitHub Action integration to detect performance regressions in pull requests before merging.

---

## Quick Navigation

- [[Architecture and Design]]: Technical internals of the pass manager, genetic algorithm, and execution harness.
- [[CLI Reference and Workflow]]: Detailed command-line interface documentation for all subcommands.
- [[LLVM Phase-Ordering Guide]]: Theoretical background on compiler optimization ordering and phase interactions.
- [[CI CD Performance Guard Action]]: Guide to configuring and running the GitHub Action in CI/CD pipelines.

---

## Installation

Autotune requires Python 3.11 or 3.12 and an LLVM toolchain with `clang` and `opt` installed (versions 14 through 22 supported).

### Install from PyPI

    pip install autotune-doctor

### Or install from source

    git clone https://github.com/youknowme19/Autotune-The-Phase-Ordering-CLI-Doctor.git
    cd Autotune-The-Phase-Ordering-CLI-Doctor
    pip install -e ".[dev]"

### Verify the local toolchain

    autotune doctor

---

## Architecture

Autotune consists of several components working together to discover, validate, and benchmark LLVM optimization pipelines.

### Core Components

- **AST & Feature Extractor**
- **LLM / Heuristic Candidate Generator**
- **LLVM Pass Validator**
- **Genetic Algorithm Engine**
- **LLVM Compiler Driver**
- **Execution and Timing Harness**
- **Statistical Validation Layer**
- **CI/CD Performance Guard**

The overall workflow is:

    Source Code
        |
        v
    AST / Feature Extraction
        |
        v
    Candidate Pass Generation
        |
        v
    Genetic Search
        |
        v
    LLVM Pass Validation
        |
        v
    Candidate Compilation
        |
        v
    Isolated Benchmark Execution
        |
        v
    Statistical Validation
        |
        v
    Best Performing Pipeline
        |
        v
    Reproducible Compiler Prescription

---

## Installation Verification

After installing Autotune, run:

    autotune doctor

The doctor command verifies that the required local compiler and LLVM tooling is available.

---

## Basic Workflow

A typical Autotune workflow consists of:

1. Providing a C or C++ workload.
2. Extracting program characteristics.
3. Generating candidate LLVM optimization pass sequences.
4. Exploring candidates using genetic search.
5. Validating generated LLVM pipelines.
6. Compiling candidate programs.
7. Executing candidate binaries in an isolated benchmark environment.
8. Measuring runtime performance.
9. Applying statistical validation.
10. Selecting the best-performing pipeline.
11. Producing a reproducible compiler prescription.

---

## Statistical Validation

Performance measurements can be affected by:

- CPU frequency scaling
- Cache state
- Background processes
- Operating-system scheduling
- Thermal throttling
- Measurement noise

Autotune therefore does not treat a single faster execution as sufficient evidence of an optimization.

Candidate improvements are evaluated using statistical validation.

The framework uses:

- **Mann-Whitney U test**
- **p < 0.01 significance threshold**
- **Cohen's d >= 0.8 effect-size requirement**

This helps reduce the probability of accepting false performance improvements caused by measurement noise.

---

## Reproducibility

Autotune is designed to make optimization experiments reproducible.

When reporting an optimization result, provide:

- Benchmark name
- Source code
- Compiler version
- LLVM version
- Target architecture
- Optimization flags
- Discovered pass sequence
- Baseline runtime
- Optimized runtime
- Number of benchmark iterations
- Statistical test results
- Effect size
- Random seed

Example:

    Benchmark: gemm
    Compiler: Clang
    LLVM: 22
    Optimization: -O3
    Target: ARM64
    Baseline: <baseline runtime>
    Autotune: <optimized runtime>
    Improvement: <percentage>
    p-value: <value>
    Cohen's d: <value>
    Seed: 42

---

## Continuous Integration Performance Guard

Autotune can be integrated into GitHub Actions to detect performance regressions in pull requests.

A typical CI workflow is:

    Pull Request
         |
         v
    GitHub Actions
         |
         v
    Build Benchmark
         |
         v
    Run Performance Guard
         |
         v
    Compare Against Baseline
         |
         +----------------------+
         |                      |
         v                      v
    No Regression          Regression
         |                      |
         v                      v
       PASS                  FAIL / WARN

This allows performance regressions to be detected before changes are merged.

---

## Documentation Pages

### Architecture and Design

See [[Architecture and Design]] for detailed technical documentation covering:

- LLVM pass management
- AST and feature extraction
- Candidate generation
- Genetic algorithm
- Multi-fidelity optimization
- Compiler driver
- Execution harness
- Benchmarking
- Statistical validation
- Result generation

### CLI Reference and Workflow

See [[CLI Reference and Workflow]] for the complete command-line interface and supported workflows.

### LLVM Phase-Ordering Guide

See [[LLVM Phase-Ordering Guide]] for theoretical background covering:

- LLVM optimization passes
- Pass ordering
- Loop transformations
- Vectorization
- Inlining
- Memory optimization
- Dead-code elimination
- Instruction combining
- Pass interactions
- Why alternative pass sequences can outperform `-O2` or `-O3`

### CI/CD Performance Guard Action

See [[CI CD Performance Guard Action]] for instructions on integrating Autotune into GitHub Actions and detecting performance regressions automatically.

---

## Contributing

Contributions to Autotune are welcome.

Before contributing:

1. Fork the repository.
2. Create a dedicated feature or bug-fix branch.
3. Implement and test your changes.
4. Run the project test suite.
5. Submit a pull request with a clear description of the changes.

For optimization-related contributions, include reproducible benchmark results whenever possible.

---

## Project Repository

GitHub Repository:

https://github.com/youknowme19/Autotune-The-Phase-Ordering-CLI-Doctor

---

## Wiki Setup

### 1. Create the Home Page

Create a GitHub Wiki page named:

    Home

Paste this entire document into the page.

### 2. Save Page

Click the green **Save Page** button at the bottom.

Once you click **Save Page**, GitHub initializes the underlying Wiki Git repository.

### 3. Sync Remaining Pages

After the Home page has been created and saved, run:

    ./scripts/sync_wiki.sh

This automatically publishes the remaining wiki pages:

- Architecture and Design
- CLI Reference and Workflow
- LLVM Phase-Ordering Guide
- CI/CD Action Guide
- Sidebar
- Footer

---

## Wiki Structure

After synchronization, the wiki should contain:

    Autotune Documentation
    |
    +-- Home
    |
    +-- Architecture and Design
    |
    +-- CLI Reference and Workflow
    |
    +-- LLVM Phase-Ordering Guide
    |
    +-- CI CD Performance Guard Action
    |
    +-- _Sidebar
    |
    +-- _Footer

---

## Status

Autotune is an actively developed compiler optimization research and engineering project.

The project focuses on:

- Automated compiler optimization
- LLVM phase ordering
- Genetic search
- Empirical performance optimization
- Statistical benchmarking
- Reproducible optimization
- CI/CD performance regression detection

---

## License

See the repository license for the applicable licensing terms.