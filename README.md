# agentic-smart-factory

# Agentic AI Orchestration for a Smart Factory

**Multi-agent orchestration · NVIDIA NIM · NeMo · Nemotron · OpenUSD / Omniverse digital twin**

![tests](https://github.com/YOUR-USERNAME/YOUR-REPO/actions/workflows/ci.yml/badge.svg)
![python](https://img.shields.io/badge/python-3.10%2B-blue)
![dependencies](https://img.shields.io/badge/runtime%20dependencies-none-brightgreen)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

A working multi-agent system that monitors a simulated production line, predicts equipment failure, decides on a corrective action, asks a human to approve anything risky, executes through connected systems, and mirrors the result into an OpenUSD digital twin that opens in NVIDIA Omniverse.

Built for the *Internship Technical Challenge: Building an Agentic AI Orchestration System using NVIDIA Infrastructure & Omniverse*.

**Demo video:** [[`docs/demo_walkthrough.mp4`](docs/demo_walkthrough.mp4)](https://github.com/the-arjun-thakur/agentic-smart-factory/blob/main/demo_walkthrough.mp4) (2 min 10 s)

![Dashboard](docs/dashboard_screenshot.png)

---

## Contents
- [The four agents](#the-four-agents)
- [Quick start](#quick-start)
- [Workflow](#workflow)
- [Architecture](#architecture)
- [NVIDIA technology mapping](#nvidia-technology-mapping)
- [Omniverse digital twin](#omniverse-digital-twin)
- [Using real NVIDIA services](#using-real-nvidia-services-optional)
- [Challenge requirement checklist](#challenge-requirement-checklist)
- [Notes for reviewers](#notes-for-reviewers)
- [Project layout](#project-layout)

## The four agents

| # | Agent | Responsibility |
|---|---|---|
| 1 | **Monitoring** | Learns sensor baselines; detects statistical drift and limit violations |
| 2 | **Predictive Intelligence** | Failure mode, minutes-to-critical, runbook retrieval (RAG), memory recall, explanation |
| 3 | **Decision-Making** | Business rules + cost model; optional Nemotron choice restricted to rule-allowed actions |
| 4 | **Execution & Orchestration** | Routes messages, correlates incidents, human-approval gate, executes via PLC / CMMS / MES adapters, updates the twin |

## Quick start

Requires Python 3.10+. No packages to install.

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO

python run_demo.py                          # full workflow in the terminal
python run_demo.py --scenario cascade       # downstream quality drift linked to the root cause
python run_demo.py --approval ask           # you act as the shift supervisor (y/n)
python run_demo.py --scenario coolant_failure --approval reject-first

python run_dashboard.py                     # live control room -> http://localhost:8000

python -m unittest discover -s tests -v     # 14 tests
```

In the dashboard: pick a scenario, press **Inject fault**, watch the agents hand off, then **Approve** or **Reject** the controlled stop.

Run `python run_demo.py --keep-memory` twice: the second run's Predictive agent cites the first run's incident (episodic memory).

## Workflow

```mermaid
sequenceDiagram
    participant S as Machine simulator
    participant M as Monitoring
    participant O as Orchestrator
    participant P as Predictive
    participant D as Decision
    participant H as Supervisor
    S->>M: telemetry stream
    M->>O: anomaly.detected
    O->>P: analyse.request
    P->>O: prediction.ready (mode, time-to-critical)
    O->>D: decide.request
    D->>O: decision.proposed (rule R3: derate, auto)
    O->>S: derate + work order
    D->>O: decision.proposed (rule R1: stop, needs approval)
    O->>H: approval.request
    H->>O: approve
    O->>S: controlled stop + urgent work order
```

Full diagram: [`docs/workflow.png`](docs/workflow.png)

| Rule | Condition | Action | Approval |
|---|---|---|---|
| R1 / R2 | ≤ 20 min to critical, or critical limit crossed | Controlled stop + dispatch crew | **Required** |
| R3 | ≤ 90 min | Derate to 60 % + high-priority work order | Automatic |
| R4 | ≤ 240 min | Schedule inspection | Automatic |
| Q1 | Downstream defects linked to an open upstream incident | Quarantine suspect batch | Automatic |

## Architecture

![Architecture](docs/architecture.png)

Agents never call each other. They exchange typed messages (`messaging.py`) through the orchestrator, so any agent can be scaled or replaced. Telemetry (data plane) is separate from audited control messages (control plane). Details: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## NVIDIA technology mapping

| Technology | Role | Status |
|---|---|---|
| NVIDIA NIM | Serves Nemotron + embedding models through an OpenAI-compatible API (hosted or self-hosted) | Client built, mock-tested |
| NeMo (Agent Toolkit, Guardrails, Retriever, Evaluator) | Orchestration tracing, action rails, retrieval, evaluation | Designed |
| Nemotron | Explanation + choice among rule-allowed actions (never executes) | Call path built, rule fallback |
| Embedding models | RAG over runbooks and incident memory | Client built, local TF-IDF fallback |
| Omniverse | Digital twin runtime | Stage built, live sync script provided |
| OpenUSD | Scene + interchange contract (`live_state` overlay over `factory_base`) | Built, validated with `pxr` |
| Isaac Sim | What-if validation of robot actions | Designed (optional) |

Full rationale: [`docs/TECHNOLOGY_MAPPING.md`](docs/TECHNOLOGY_MAPPING.md).

## Omniverse digital twin

```text
omniverse/factory_scene.usda   open this in Omniverse USD Composer
omniverse/live_state.usda      written by the agents on every change (strongest layer)
omniverse/factory_base.usda    static geometry (python tools/generate_factory_usd.py)
omniverse/kit_live_sync.py     paste into the Script Editor to update a running session live
```

Machines change colour (grey normal, amber warning/derated, red critical, blue maintenance), alert beacons light up, and `factory:*` attributes carry the alert, recommended action, incident id and remaining life. Without Omniverse, `python run_demo.py --render` writes preview images of the same scene.

![Twin](docs/twin_incident_awaiting_approval.png)

## Using real NVIDIA services (optional)

```bash
export NVIDIA_API_KEY=nvapi-...                  # hosted NIM (build.nvidia.com)
# or a self-hosted NIM container:
export NIM_BASE_URL=http://localhost:8000/v1
export NEMOTRON_MODEL=nvidia/llama-3.3-nemotron-super-49b-v1.5   # any Nemotron your endpoint serves
python run_demo.py   # header should show: reasoning: nvidia-nim-nemotron
```

Without keys everything runs offline with rule-based reasoning. See [`.env.example`](.env.example).

## Challenge requirement checklist

| Requirement | Where |
|---|---|
| ≥ 4 specialised agents | `smart_factory/agents/` |
| Workflow steps 1-6 | `run_demo.py`, dashboard, `test_full_pipeline_order` |
| Human approval for critical decisions | `test_stop_requires_human_approval` |
| NVIDIA technology mapping | [`docs/TECHNOLOGY_MAPPING.md`](docs/TECHNOLOGY_MAPPING.md) |
| Bonus: Omniverse representation | `omniverse/` |
| Architecture + workflow diagrams | `docs/architecture.png`, `docs/workflow.png` |
| Demo video | `docs/demo_walkthrough.mp4`, script in [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md) |
| Optional: memory, external knowledge, collaboration, human intervention | [`docs/EVOLUTION.md`](docs/EVOLUTION.md) |

## Notes for reviewers

- **Simulated plant.** Machines, sensor physics, costs and limits are simulated and illustrative.
- **Prediction method.** Remaining life is a short-window linear trend extrapolation, not a trained model. It is optimistic on accelerating faults. The production path is a model served as a NIM or Triton endpoint, trained on historian data.
- **NVIDIA services not run live.** The NIM chat and embedding clients are tested against a local mock of the OpenAI-compatible API. They have not been run against a live NVIDIA endpoint. Model names are configurable because catalog availability changes.
- **Omniverse not run live.** The USD stage composes correctly with the OpenUSD library, but `kit_live_sync.py` has not been executed inside Omniverse.
- **LLM safety boundary.** Nemotron can only explain and choose among actions the rules allow. Invalid output or an unreachable endpoint falls back to rules. Stopping a machine always needs human approval.
- **Connectors are mocks** (PLC, CMMS, MES, notifications) with production-shaped interfaces.
- **Demo video is silent and captioned.** A narration script is in `docs/DEMO_SCRIPT.md`.

## Project layout

```text
smart_factory/   config, simulator, messaging bus, knowledge (RAG + memory), llm, twin (USD), connectors, system, agents/
data/            business_rules.json, knowledge/*.md (runbooks, OEM bulletin, policies)
dashboard/       single-page control room
omniverse/       OpenUSD stage + Kit sync script
docs/            diagrams, technology mapping, architecture, evolution, demo script
tests/           unit + integration tests (including a fake NIM server)
tools/           diagram + USD generation, demo recorder
```

## License

MIT, see [`LICENSE`](LICENSE).
