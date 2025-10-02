# NeuraDi

![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)
![Azure](https://img.shields.io/badge/cloud-Azure-0078D4?logo=microsoftazure&logoColor=white)
![Security](https://img.shields.io/badge/focus-AI%20Security-red)
![Build](https://img.shields.io/badge/build-passing-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> Diana personal **AI Security & Engineering Lab**  
> Build, break, and defend machine learning systems end-to-end.

---

## 🚀 Overview

**NeuraDi** is my hands-on workspace for exploring the full lifecycle of AI/ML systems — from model development to secure deployment.

I use it to:

- Design and train machine learning models (tabular, deep learning, LLMs).
- Harden ML pipelines against supply-chain attacks, data poisoning, and model theft.
- Experiment with adversarial attacks, prompt injections, and jailbreak detection.
- Build monitoring and response frameworks integrated with enterprise SIEM tooling.
- Document repeatable security and MLOps patterns for production-ready AI.

---

## 🧩 Features

- **Infrastructure as Code** — Azure (Terraform/Bicep) for reproducible environments.
- **Secure MLOps** — private registries, signed containers, RBAC, and network isolation.
- **Model Development** — PyTorch / Scikit-learn / Hugging Face pipelines.
- **Adversarial Testing** — FGSM, PGD, prompt injection & jailbreak evaluation.
- **Monitoring & Detection** — SIEM (Splunk) integration, drift and abuse analytics.
- **Governance** — model cards, provenance, FAIR-style AI risk register.

---

## 📂 Repo Structure

```plaintext
.
├── data/                # Versioned training/evaluation datasets
├── notebooks/           # Experiments & prototypes
├── src/                 # Core training / inference code
│   ├── models/          # Model definitions
│   ├── pipelines/       # Data prep & feature engineering
│   └── security/        # Hardening & adversarial testing
├── infra/               # IaC (Terraform/ARM/Bicep)
├── monitoring/          # Splunk dashboards, drift checks
└── docs/                # Model cards, risk assessments
