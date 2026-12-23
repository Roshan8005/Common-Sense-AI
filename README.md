> **Archived & Merged:** This repository has been merged into [SPECIAL-SENSE-AI](https://github.com/Roshan8005/SPECIAL-SENSE-AI) (`backend/reasoning/`). Please follow active development there.

# Common-Sense-AI

Neuro-symbolic causal reasoning framework (Special Sense AI) combining multi-modal perception, symbolic discernment, and structured safety knowledge for high-stakes systems.

[![CI](https://github.com/Roshan8005/Common-Sense-AI/actions/workflows/ci.yml/badge.svg)](https://github.com/Roshan8005/Common-Sense-AI/actions/workflows/ci.yml)
[![Security Scan](https://github.com/Roshan8005/Common-Sense-AI/actions/workflows/security.yml/badge.svg)](https://github.com/Roshan8005/Common-Sense-AI/actions/workflows/security.yml)
[![Release](https://img.shields.io/github/v/release/Roshan8005/Common-Sense-AI)](https://github.com/Roshan8005/Common-Sense-AI/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Why This Exists

Purely statistical LLMs can hallucinate plausible-sounding answers in safety-critical and medical imaging contexts. Common-Sense-AI prototypes an explicit, auditable symbolic gate that refuses or flags unsafe inferences locally before they reach a user.

## What Works Today

**Status:** Beta / Research (`v1.0.0`)

Unlike standard LLMs that rely purely on statistical token prediction, the **Special Sense** framework prototypes a three-tier neuro-symbolic logic gate:

- **Manas Layer:** Multi-modal perception (DICOM / Image / Text).
- **Buddhi-Gate:** Symbolic discernment layer applying causal rules to prevent hallucinations.
- **Chitta-Store:** Structured knowledge base of real-world scenarios and safety protocols.
- Passing `pytest` baseline suite (`tests/test_basic.py`), `ruff` linting, and GitHub Actions CI across Python 3.11–3.13.

## Quick Start

```bash
git clone https://github.com/Roshan8005/Common-Sense-AI.git
cd Common-Sense-AI
python -m pytest
```

```python
from special_sense_logic import SpecialSenseAI

engine = SpecialSenseAI()
print(engine.buddhi_gate("ball_in_street"))
```

## Tech Stack & Roadmap

- **Tech Stack:** Python 3.11+, pytest, ruff, mypy
- **Roadmap:** Expand causal rule coverage for clinical imaging triage and add structured benchmark evaluations.

## Author & License

Built by **Roshan Kumar Sah** (`@Roshan8005`) — Radiologist & Independent Open-Source Builder in Bengaluru, India.  
Portfolio: [https://roshan8005.github.io](https://roshan8005.github.io) · GitHub: [https://github.com/Roshan8005](https://github.com/Roshan8005)

Licensed under the [MIT License](LICENSE). See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md).
