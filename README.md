# ShadowGuard AI — Enterprise AI Operations & Autonomous Governance Agent

[![Mitigata CyberForge](https://img.shields.io/badge/Hackathon-Mitigata%20CyberForge%20Achievement-blueviolet.svg)](https://github.com/srikhyathi/Enterprise-AI-Operations-Agent)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Production%20Ready-teal.svg)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED.svg)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Manifests-326CE5.svg)](https://kubernetes.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Hackathon Achievement**: Developed as **ShadowGuard AI** during **Mitigata's CyberForge Hackathon** — an autonomous enterprise governance and AIOps engine featuring human-in-the-loop approvals, real-time anomaly detection, automated root-cause correlation, and safe policy-guided remediation.

---

## Overview
A complete software-only AIOps and enterprise governance portfolio project.

A complete software-only AIOps portfolio project.

## Included

Monitoring, anomaly detection, application-log analysis, evidence correlation, optional LLM reasoning, root-cause analysis, incident lifecycle, approval workflow, safe remediation simulation, verification, web dashboard, API-key protection, Prometheus endpoint/config, Docker/Compose, Kubernetes starter, CI tests and documentation.

## Local Windows run

```cmd
C:\Users\Kailash\venv\Scripts\activate
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

Open `http://127.0.0.1:8000`.

Swagger: `http://127.0.0.1:8000/docs`

## Demo

The included application log intentionally contains a simulated database/payment incident. In the dashboard click:

1. Create Incident
2. Approve
3. Run Safe Remediation
4. Verify

The remediation step is a safe simulation and does not execute arbitrary OS commands.

## LLM

Set `LLM_API_KEY` (or `OPENAI_API_KEY`) and optional `LLM_BASE_URL`/`LLM_MODEL`. Without a key, the project runs using its deterministic fallback.

## Docker

```cmd
docker compose up --build
```

Dashboard: `http://127.0.0.1:8000`
Prometheus: `http://127.0.0.1:9090`

## Tests

```cmd
pytest -q
```
