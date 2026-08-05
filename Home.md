<p align="center">
  <img src="https://raw.githubusercontent.com/mg5amcnlo/pyamplicol/main/docs/assets/pyamplicol_logo.png" alt="pyAmpliCol" width="680">
</p>

<p align="center">
  <a href="https://pypi.org/project/pyamplicol/"><img src="https://img.shields.io/pypi/v/pyamplicol.svg" alt="PyPI"></a>
  <a href="https://pypi.org/project/pyamplicol/"><img src="https://img.shields.io/pypi/pyversions/pyamplicol.svg" alt="Python versions"></a>
  <a href="https://github.com/mg5amcnlo/pyamplicol/actions/workflows/tests.yml"><img src="https://github.com/mg5amcnlo/pyamplicol/actions/workflows/tests.yml/badge.svg" alt="Tests"></a>
  <a href="https://github.com/mg5amcnlo/pyamplicol/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue.svg" alt="License: 0BSD"></a>
</p>

<p align="center"><strong>Fast color-ordered scattering amplitudes from Python and native APIs.</strong></p>

pyAmpliCol generates portable process artifacts from built-in, JSON, and UFO
models, then evaluates them through a fast Rust runtime. It supports a typed
Python API and CLI, runtime helicity and color-flow selection, and generated
Python, C11, C++17, Fortran 2008, and Rust 2021 interfaces.

## Start here

| I want to… | Read |
| --- | --- |
| install pyAmpliCol and verify it | [Installation](Installation) |
| generate and evaluate my first process | [Quick Start](Quick-Start) |
| choose a model, process, color approximation, or evaluator | [Configuration](Configuration) and [Models and Processes](Models-and-Processes) |
| call pyAmpliCol from Python | [Python API](Python-API) |
| use C, C++, Fortran, Rust, or generated Python drivers | [Native APIs](Native-APIs) |
| benchmark or reproduce the performance report | [Profiling and Benchmarking](Profiling-and-Benchmarking) and [Profiling Campaigns](Profiling-Campaigns) |
| diagnose an error | [Troubleshooting](Troubleshooting) |

## Install and try it

```console
python -m venv .venv
. .venv/bin/activate
python -m pip install pyamplicol
pyamplicol self-test
```

Generate a small built-in Standard Model process and inspect the artifact:

```console
pyamplicol generate "d d~ > z" ./artifacts/ddbar_z \
  --model built-in-sm
pyamplicol inspect ./artifacts/ddbar_z
```

The generated process appears in the inspection table as:

```text
+---------+-------------+------------------+-------+--------------+---------------+
| default | stable ID   | concrete process | color | helicities  | color outputs |
+---------+-------------+------------------+-------+--------------+---------------+
|    *    | d_dbar_to_z | d d~ > z         | lc    | 12 (6 eval.) | 1             |
+---------+-------------+------------------+-------+--------------+---------------+
```

The CLI uses color automatically on an interactive terminal; the plain capture
above remains readable in logs and documentation.

## One artifact, several interfaces

```mermaid
flowchart LR
    A["Model + process request"] --> B["Generated process artifact"]
    B --> C["Python Runtime"]
    B --> D["C / C++ / Fortran / Rust APIs"]
    B --> E["Selectors and arbitrary precision"]
    B --> F["Benchmarking and profiling"]
```

Python evaluation uses the same runtime as the native interfaces:

```python
import math

from pyamplicol import Runtime

runtime = Runtime.load("artifacts/ddbar_z", process="d d~ > z")
energy = 91.188 / 2.0
momenta = [[
    [energy, 0.0, 0.0, energy],
    [energy, 0.0, 0.0, -energy],
    [2.0 * energy, 0.0, 0.0, 0.0],
]]
value = runtime.evaluate(momenta)
resolved = runtime.evaluate_resolved(momenta)
for optimized, explicit in zip(value, resolved.total(), strict=True):
    assert math.isclose(optimized.real, explicit.real, rel_tol=1e-12, abs_tol=1e-15)
    assert math.isclose(optimized.imag, explicit.imag, rel_tol=1e-12, abs_tol=1e-15)
```

Process expressions may reorder particles within the incoming side or within
the outgoing side. pyAmpliCol consistently permutes momenta, helicities, color
flows, and resolved metadata; particles never cross the `>` boundary. See
[Process Selection and Permutations](Process-Selection-and-Permutations).

## Explore the documentation

- **Using pyAmpliCol:** [Examples Gallery](Examples-Gallery), [Command-Line Interface](Command-Line-Interface), [Runtime and Selectors](Runtime-and-Selectors)
- **Generation:** [Models and Processes](Models-and-Processes), [Generation Modes and Evaluators](Generation-Modes-and-Evaluators)
- **Deployment:** [Artifacts and Portability](Artifacts-and-Portability), [Release and Platform Support](Release-and-Support)
- **Background:** [Architecture Overview](Architecture-Overview), [Symbolica and Licensing](Symbolica-and-Licensing)

The Wiki is an approachable guide to the current `main` branch. Exact release
and platform evidence remains in the repository's
[release-status document](https://github.com/mg5amcnlo/pyamplicol/blob/main/docs/user/release-status.md),
while public API stability is defined by the
[API contract](https://github.com/mg5amcnlo/pyamplicol/blob/main/docs/development/API_CONTRACT.md).
