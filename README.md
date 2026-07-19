# Multi-Model AI on Kubernetes

> 📖 **Read the full documentation/walkthrough:** [bittublog.hashnode.dev](https://bittublog.hashnode.dev/project-multi-model-ai-on-kubernetes)

A production-grade, local Kubernetes (Kind) platform designed to orchestrate, route, scale, and monitor multiple specialized AI models. The platform features an intelligent AI router, horizontal pod auto-scaling (HPA), circuit breaking, and a complete observability stack with Prometheus and Grafana.

---

## 🏗️ Architecture Overview

The system runs entirely inside a local **Kind (Kubernetes in Docker)** cluster using 1 control-plane and 2 worker nodes. The ingress traffic is managed by **NGINX Ingress Controller**, routing requests to the **AI Router**, which intelligently forwards payloads to specialized backend model services or LLM engines based on routing rules.

```
                             ┌───────────────────────────────┐
                             │    NGINX Ingress Controller   │
                             └───────────────┬───────────────┘
                                             │ /api/*
                                             ▼
                             ┌───────────────────────────────┐
                             │       AI Router Service       │
                             └──────┬────────┬────────┬──────┘
                                    │        │        │
                     ┌──────────────▼─┐  ┌───▼────┐  ┌─▼──────────────┐
                     │    Model A     │  │Model B │  │    Model C     │
                     │  General LLM   │  │Code LLM│  │Embedding Model │
                     └────────────────┘  └────────┘  └────────────────┘
```

For more details on request flows, circuit breakers, and database specifications, refer to [ARCHITECTURE.md](file:///d:/Multi-Model-AI-on-Kubernetes/ARCHITECTURE.md).

---

## ✨ Features

- **Intelligent Routing**: Automatic routing based on request payload analysis (e.g., code keyword detection, specific headers, or embeddings endpoint).
- **Circuit Breaking**: Built-in resilience on the router. Dynamically opens circuit breakers upon backend failures and falls back gracefully.
- **Horizontal Autoscaling**: Kubernetes HPAs dynamically scale pod counts based on CPU target thresholds with optimized scale-down cooldowns.
- **Full Observability**: Live dashboards track latency, request volumes, routing decisions, and health status for all models using Prometheus and Grafana.
- **Local Sandbox**: Multi-node cluster environment setup using a single `make` script with no external dependencies required.

---

## 🛠️ Port Reference

| Service | Internal Port | NodePort (Kind) | URL / Endpoint |
| :--- | :--- | :--- | :--- |
| **AI Router** | `8080` | `30080` | [http://localhost:30080](http://localhost:30080) |
| **Prometheus** | `9090` | `30090` | [http://localhost:30090](http://localhost:30090) |
| **Grafana** | `3000` | `30300` | [http://localhost:30080/grafana](http://localhost:30080/grafana) *(admin/admin)* |
| **Model A (General)** | `8001` | — | Cluster IP (Internal) |
| **Model B (Code)** | `8002` | — | Cluster IP (Internal) |
| **Model C (Embedding)**| `8003` | — | Cluster IP (Internal) |

---

## 🚀 Quickstart (3 minutes)

Follow these steps to set up the cluster, build service images, deploy workloads, and trigger observability components.

### 1. Prerequites
Make sure you have the following installed on your machine:
- **Docker** / Docker Desktop
- **Go** (for Kind installation, if not installed globally)
- **kubectl**
- **kind**
- **make**

### 2. Run Everything
Execute the core setup script to prepare the Kind cluster, build local Docker images, load them to nodes, and apply Kubernetes manifests:

```bash
make all
```

Once completed, the terminal will print:
```text
✅  Multi-Model AI cluster is ready!
```

---

## 🕹️ Running Demos

This project comes with automated validation scripts to test routing, autoscaling, and observability:

### 1. Test Intelligent Routing
Simulate different API request payloads (general chat, code inquiries, embedding requests) and inspect routing headers added by the AI Router:
```bash
make demo-routing
```

### 2. Test Horizontal Auto-Scaling (HPA)
Generate sustained traffic concurrency to trigger scaling rules and watch HPAs increase the pod replicas:
```bash
make demo-scaling
```

### 3. Open Monitoring Dashboards
Inspect live traffic stats, active requests, circuit breaker status, and pod health:
```bash
make demo-monitoring
```

---

## 🧹 Cleanup
To delete all Kubernetes deployments, services, namespaces, and remove the local Kind cluster, run:
```bash
make teardown
```

