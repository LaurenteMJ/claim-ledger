<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/LaurenteMJ/claim-ledger"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="LaurenteMJ/claim-ledger star, fork and clone history" src="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/LaurenteMJ/claim-ledger"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="LaurenteMJ/claim-ledger sponsor" src="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/LaurenteMJ/claim-ledger/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">claim-ledger</h1>

<p align="center">An auditable claim-and-evidence verification loop with immutable provenance, staged checks, bounded retrieval, and reproducible evaluation.</p>

<p align="center">
  <a href="https://github.com/LaurenteMJ/claim-ledger"><img src="https://img.shields.io/github/stars/LaurenteMJ/claim-ledger?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/LaurenteMJ/claim-ledger/commits"><img src="https://img.shields.io/github/last-commit/LaurenteMJ/claim-ledger" alt="Last commit"></a>
  <a href="https://github.com/LaurenteMJ/claim-ledger/issues"><img src="https://img.shields.io/github/issues/LaurenteMJ/claim-ledger" alt="Open issues"></a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
</p>

claim-ledger is a mirror of [FactCircuit](#provenance-and-credits). It turns claim verification from a one-shot label into a replayable evidence circuit that preserves the path from claim to decision.

## Table of contents

- [About this repository](#about-this-repository)
- [What it does](#what-it-does)
- [Features](#features)
- [The verification loop](#the-verification-loop)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## About this repository

This repository is maintained by LaurenteMJ and mirrors the upstream project `superwesleyhys-ux/factcircuit`, a Python harness released under the MIT license. The mirrored tree is pinned to the version reported by the code and docs, v0.3.2. The upstream project describes itself as a research preview.

## What it does

News verification often fails in ways that a final `true` or `false` label cannot show. FactCircuit keeps the evidence path so a reviewer can see why a decision was reached:

- immutable source versions, exact evidence spans, timestamps, and content hashes;
- decomposed claims, with staged semantic checks kept separate from lineage;
- unresolved gaps emitted as exact fetch, search, or reanalysis tasks;
- stop reasons, hashes, and resource usage recorded in machine-readable traces.

It is an adapter-driven Python harness. The standard-library core runs offline. Model-backed tracing runs through a local Codex login by default, with explicit opt-in routes for the OpenAI and Anthropic APIs.

## Features

| Area | Capability |
| --- | --- |
| Provenance | Same-URL revisions keep separate identities, exact spans, and content hashes |
| Decomposition | Every material return is decomposed before it can enter the evidence graph |
| Judgment | Evidence support and world-state judgments are assessed separately |
| Lineage | Syndicated copies are not counted as independent sources |
| Retrieval | Missing information becomes exact, bounded follow-up tasks |
| Failure handling | Invalid schemas, ungrounded spans, duplicate probes, and exhausted budgets are recorded rather than partially committed |
| Evaluation | Fixed targets, cutoff checks, gold isolation, paired comparisons, and bootstrap intervals |
| Offline mode | Trace, demo, score, and compare commands run with no API key or model SDK |
| Model tunnels | `local` (Codex CLI, default), `api` (OpenAI Responses), and `anthropic` (Anthropic Messages) |

## The verification loop

```text
Frozen claim + evidence cutoff
             |
             v
    Deterministic TargetPlan
             |
             v
retrieval -> immutable snapshot -> cutoff admission
   ^                                  |
   |                                  v
   |                    atoms -> lineage -> decomposition critic
   |                                  |
   |                                  v
   |                       atomic Python assembly
   |                                  |
   |                    +-------------+-------------+
   |                    v                           v
   |                 evidence                    world
   |                    v                           v
   |             evidence critic              world critic
   |                    +-------------+-------------+
   |                                  v
   +---- exact unresolved tasks <- decision + audit trace
                   bounded by rounds, calls, output, and time
```

## Quick start

You need Git and Python 3.11 or newer. Installation downloads build tools. The first example then runs entirely offline, with no API key, model download, or runtime dependencies.

### macOS / Linux

```bash
git clone https://github.com/LaurenteMJ/claim-ledger.git
cd claim-ledger
python3 -m venv .venv
.venv/bin/python -m pip install .
.venv/bin/python -m factcircuit --version
.venv/bin/python -m factcircuit quickstart --output runs/first-run
```

### Windows PowerShell

```powershell
git clone https://github.com/LaurenteMJ/claim-ledger.git
cd claim-ledger
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install .
.venv\Scripts\python.exe -m factcircuit --version
.venv\Scripts\python.exe -m factcircuit quickstart --output runs/first-run
```

Expected terminal output:

```text
factcircuit 0.3.2
Offline annotated example: contradicted; 3 rounds; 0 model calls.
Read runs/first-run/SUMMARY.md
```

Open `runs/first-run/SUMMARY.md`. The same directory contains `inputs.json`, `config.json`, and `trace.json`. Four fictional evidence versions pass through three retrieval rounds, including source tracing and a publisher correction. The semantic annotations are hand-authored, so this run checks the evidence loop, not model accuracy. Existing output directories are never overwritten.

See the [first-run guide](docs/QUICKSTART.md) for configuration, expected fields, troubleshooting, and running your own claims with a local model.

## Usage

### Offline commands

These run in the local Python process. Source URLs are audit metadata only and are never fetched.

```bash
# Trace supplied snapshots; text is preserved, fact status stays not_checked
python3 -m factcircuit trace examples/local_trace.json --output reports/local-trace.json

# Four material versions over three retrieval rounds with hand-authored judgments
python3 -m factcircuit trace-demo --output reports/trace-demo-local.json

# Every subcommand documents itself
python3 -m factcircuit --help

# Score fixed predictions against separate gold labels
python3 -m factcircuit score examples/evaluation_gold.json \
  examples/evaluation_predictions.json --output reports/all-metrics-local.json

# Paired comparison with event-cluster bootstrap intervals
python3 -m factcircuit compare examples/evaluation_gold.json \
  examples/comparison_baseline.json examples/comparison_candidate.json \
  --bootstrap-samples 100 --seed 0 --output reports/comparison-local.json
```

The bundled predictions are deliberately imperfect handwritten fixtures for checking arithmetic. They are not model-performance results.

### Model-backed tracing

`trace-model`, `trace-news`, `early-risk`, and `double-loop` run the same decomposition and verification adapters through one of three tunnels.

| Tunnel | Flag | Requirements |
| --- | --- | --- |
| `local` (default) | none | Installed Codex CLI with an existing login; uses `gpt-6-astra` unless `--model` or `FACTCIRCUIT_MODEL` selects another locally available model |
| `api` | `--tunnel api` | `OPENAI_API_KEY`, plus `--model` or `OPENAI_MODEL` |
| `anthropic` | `--tunnel anthropic` | `ANTHROPIC_API_KEY`, plus `--model` or `ANTHROPIC_MODEL` |

Local orchestration does not mean offline model weights; the hosted model is still reached through Codex. No tunnel falls back to another.

```bash
# Extract claims and verify facts over supplied snapshots
python3 -m factcircuit trace-model examples/model_trace.json --output reports/model-local.json
python3 -m factcircuit trace-model examples/model_trace.json --tunnel api --model YOUR_API_MODEL --output reports/model-api.json

# Fetch a live article, follow its upstream links, report origin and support per claim
python3 -m factcircuit trace-news examples/news_tracing.json --output reports/news-trace.json

# Single-pass provenance-risk assessment
python3 -m factcircuit early-risk examples/early_risk_case.json --reasoning-effort low --output reports/early-risk.json

# Double loop: model-selected follow-up retrieval from a fixed local snapshot pool
python3 -m factcircuit double-loop examples/double_loop_case.json --output reports/double-loop.json --max-model-calls 10
```

Reports record `execution.tunnel`, model settings, and measured usage for every call. Failed calls remain errors in the selected path.

Exit status:

| Code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | Audited execution failure |
| 2 | Invalid input or unavailable configuration, such as a missing Codex CLI or API key (reported before any model work starts) |

Input fields are validated by name. A missing or unknown field in `target`, a material, or a claim is rejected.

## Configuration

Configuration is documented in [docs/QUICKSTART.md](docs/QUICKSTART.md) and [docs/MODEL_TUNNELS.md](docs/MODEL_TUNNELS.md). The variables and flags referenced in the upstream README are:

| Name | Purpose |
| --- | --- |
| `FACTCIRCUIT_MODEL` | Model for the local Codex tunnel when `--model` is not given |
| `OPENAI_API_KEY` | Required for `--tunnel api` |
| `OPENAI_MODEL` | Model for `--tunnel api` when `--model` is not given |
| `ANTHROPIC_API_KEY` | Required for `--tunnel anthropic` |
| `ANTHROPIC_MODEL` | Model for `--tunnel anthropic` when `--model` is not given |
| `--max-model-calls` | Caps model calls in `double-loop` |
| `--reasoning-effort` | Passed to `early-risk` (for example `low`) |

An example run configuration is available at `examples/quickstart-config.json`.

## Project structure

Top-level layout of the tracked tree:

| Path | Contents |
| --- | --- |
| `factcircuit/` | Python package: CLI, core loop, decisions, provenance, retrieval, providers, evaluation, comparison, double loop, early risk |
| `docs/` | Specifications, adapter contract, evaluation schema, model tunnels, news tracing, roadmap, and release notes |
| `examples/` | Offline traces, evaluation gold and prediction fixtures, model and news tracing inputs |
| `experiments/` | Experiment protocols, registrations, and run scripts |
| `reports/` | Validation reports, metrics, and recorded experiment outputs |
| `integrations/` | Imported news tracing material |
| `newsverify/` | Second package in the tree; the upstream README points to a separate archive for the earlier NewsVerify milestone |
| `.github/` | CI workflow, Dependabot configuration, and a discussion template |

Key root files: `pyproject.toml`, `CHANGELOG.md`, `RELEASE_MANIFEST.json`, `SECURITY.md`, `LICENSE`.

## Development

Install the package into a virtual environment, then run the regression suite:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install .
.venv/bin/python -m unittest discover -s tests -v
```

Useful references:

- [docs/FACTCIRCUIT_SPEC.md](docs/FACTCIRCUIT_SPEC.md) for the loop specification
- [docs/ADAPTER_CONTRACT.md](docs/ADAPTER_CONTRACT.md) for adapter requirements
- [docs/EVALUATION_SCHEMA.md](docs/EVALUATION_SCHEMA.md) for evaluation file formats
- [docs/ROADMAP.md](docs/ROADMAP.md) for planned work

The CI workflow lives at `.github/workflows/ci.yml`.

## Contributing

Contributions are welcome through issues and pull requests on this repository.

```bash
# 1. Fork on GitHub, then clone your fork
git clone https://github.com/LaurenteMJ/claim

