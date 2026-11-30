# TensorGate

**Status: early scaffold.** An ASP.NET Core and YARP reverse proxy that reads the
prompt out of OpenAI-compatible requests, streams responses through, and can block or
forward each request via a pluggable classifier. The shipped classifier allows
everything. The classification model and every latency figure in this README are
planned, not built: see [Planned design](#planned-design-not-built).

[![CI](https://github.com/TensorGateLabs/TensorGate/actions/workflows/ci.yml/badge.svg)](https://github.com/TensorGateLabs/TensorGate/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-10.0-purple.svg)](https://dotnet.microsoft.com/)
[![NIST AI RMF](https://img.shields.io/badge/NIST-AI%20600--1%20RMF-green.svg)](https://www.nist.gov/artificial-intelligence)

---

## Project Status

Sprint 1 scaffolding is in progress. Sprints 2 and 3 have not started.

| Area | State |
|:-----|:------|
| YARP proxy for `/v1/*` to a configurable OpenAI-compatible upstream | Built |
| `/health` endpoint for orchestration probes | Built |
| Prompt extraction from request JSON (`messages[].content`, `prompt`) | Built |
| Classification seam (`IPromptClassifier`, blocks with HTTP 403 on `Block`) | Built |
| Shipped classifier | Placeholder: `AllowAllPromptClassifier` allows every prompt |
| Server-sent event (`text/event-stream`) pass-through | Built |
| Tokenizer, model inference, hot reload | Not built (Sprint 2 and 3) |
| Latency or memory measurements | None taken |

The solution builds and its xUnit suite runs in CI.

## Overview

TensorGate is a reverse proxy meant to sit between an application and an upstream
Large Language Model (LLM) provider. Today it does the plumbing:

1. **Network interception.** YARP forwards `/v1/*` to the configured upstream. Routes
   opt into inspection with the `TensorGate.Classify` route metadata flag.
2. **Prompt extraction.** For JSON request bodies, a `Utf8JsonReader` state machine
   over `ReadOnlySpan<byte>` copies the prompt text (`messages[].content` or `prompt`)
   into a buffer.
3. **Decision gate.** The extracted bytes go to `IPromptClassifier.Classify`. On
   `Block`, the proxy answers HTTP 403 with a JSON error (tested with a stub classifier).
   On `Allow`, the original body is forwarded unchanged.
4. **Response streaming.** `text/event-stream` responses are passed through with
   `Cache-Control: no-cache` and `X-Accel-Buffering: no`, and response buffering is off
   in the cluster config.

The shipped classifier returns `Allow` for every prompt, so nothing is blocked yet. The
proxy transform also buffers the whole request body into a byte array before
extraction, so the hot path is not allocation-free today.

### Current request path

```text
┌─────────────┐     ┌───────────────────────────────────────────────┐     ┌──────────────┐
│ Application │────▶│                  TensorGate                   │────▶│ LLM Provider │
│             │◀────│                                               │◀────│  (Upstream)  │
└─────────────┘     │  ┌───────┐   ┌──────────────┐   ┌───────────┐ │     └──────────────┘
                    │  │ YARP  │──▶│ Utf8Json     │──▶│ IPrompt-  │ │
                    │  │ Proxy │   │ prompt       │   │ Classifier│ │
                    │  │       │   │ extractor    │   │ (allow-all│ │
                    │  │       │   │              │   │  today)   │ │
                    │  └───────┘   └──────────────┘   └───────────┘ │
                    └───────────────────────────────────────────────┘
```

## Technology Stack (built)

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| Reverse Proxy | [YARP](https://github.com/microsoft/reverse-proxy) | Traffic interception and SSE stream forwarding |
| JSON Processing | `Utf8JsonReader` | Span-based prompt extraction |
| Tests | xUnit, `Microsoft.AspNetCore.Mvc.Testing` | Unit and in-process proxy integration tests |

## Planned design (not built)

Everything in this section is design intent for Sprints 2 and 3. None of it is in the
code yet, and none of the numbers below has been measured.

- **Classifier.** Replace `AllowAllPromptClassifier` with local INT8-quantized ONNX
  classification (`all-MiniLM-L6-v2`) on CPU, behind the same `IPromptClassifier` seam.
- **Latency budget.** Goal: sub-50ms end to end, with 8–12ms model inference via AVX-512
  VNNI. These are design targets, not results from this repo.
- **Allocation-free hot path.** Goal: no managed heap allocations from request bytes to
  tensor, using `Span<T>`, `ArrayPool<T>` and `Utf8JsonReader`/`Utf8JsonWriter`.
- **Tokenization.** `Microsoft.ML.Tokenizers` (BertTokenizer/WordPiece) over
  `ReadOnlySpan<char>`.
- **Tensor binding.** `ArrayPool<long>` leased buffers pinned and bound with
  `OrtValue.CreateTensorValueFromMemory`.
- **Hot reload.** Swap model weights without downtime using a reference-counted
  `RefCountDisposable` pattern.
- **Validation.** Adversarial evaluation with [HarmBench](https://github.com/centerforaisafety/HarmBench).
- **NIST AI RMF mapping.** Map the design to the Govern, Map, Measure and Manage
  functions of NIST AI 600-1.

### Planned request path

```text
┌─────────────┐     ┌──────────────────────────────────────────┐     ┌──────────────┐
│ Application │────▶│            TensorGate (planned)          │────▶│ LLM Provider │
│             │◀────│                                          │◀────│  (Upstream)  │
└─────────────┘     │  ┌────────┐  ┌───────────┐  ┌─────────┐  │     └──────────────┘
                    │  │  YARP  │─▶│ Tokenizer │─▶│  ONNX   │  │
                    │  │ Proxy  │  │           │  │ Runtime │  │
                    │  │        │  │           │  │ (INT8)  │  │
                    │  └────────┘  └───────────┘  └─────────┘  │
                    └──────────────────────────────────────────┘
```

### Planned stack

| Layer | Technology | Purpose |
|:------|:-----------|:--------|
| Tokenization | [Microsoft.ML.Tokenizers](https://github.com/dotnet/machinelearning) | WordPiece encoding |
| Inference | [ONNX Runtime](https://github.com/microsoft/onnxruntime) | INT8 quantized CPU inference |
| Model | [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) | Sequence classification (22.7M params) |
| Concurrency | `Interlocked` / `Volatile` / CAS loops | Lock-free reference counting |
| Validation | [HarmBench](https://github.com/centerforaisafety/HarmBench) | Adversarial red-team evaluation |

### Performance targets (not measured)

| Metric | Target | Planned mechanism |
|:-------|:-------|:------------------|
| End-to-end latency | < 50ms | INT8 quantization + AVX-512 VNNI |
| Inference latency | 8–12ms | Static quantization, L3 cache residency |
| Heap allocations | 0 bytes on hot path | `Span<T>`, `ArrayPool<T>`, `Utf8JsonReader` |
| Model memory | ~23 MB | INT8 weight compression |
| Model hot-reload | Zero downtime | Atomic `RefCountDisposable` double buffering |

### Planned sprints

| Sprint | Focus | State |
|:-------|:------|:------|
| Sprint 1 | Foundational Scaffolding & Proxy Mechanics | In progress |
| Sprint 2 | Memory Optimization & Inference Engines | Not started |
| Sprint 3 | Concurrency, Hot-Swapping & Validation | Not started |

### Design references

- [System architecture](docs/architecture.md) (topology, data flow, component map) and the
  [Architecture Decision Records](docs/adr/README.md) on why YARP, `Utf8JsonReader`,
  INT8 ONNX and `RefCountDisposable` were chosen. The ADRs record decisions, not
  shipped code.
- [ONNX Runtime C# API](https://onnxruntime.ai/docs/get-started/with-csharp.html)
- [HarmBench: A Standardized Evaluation Framework for Automated Red Teaming](https://github.com/centerforaisafety/HarmBench)
- [NIST AI 600-1 Risk Management Framework](https://www.nist.gov/artificial-intelligence)

Track progress on the [TensorGate Project Board](https://github.com/orgs/TensorGateLabs/projects/1).

## Getting Started

> **Prerequisites:** .NET 10.0 SDK (LTS), Docker (optional for sidecar deployment)
>
> **Language policy:** TensorGate tracks the latest stable C# language version via central build settings.

```bash
# Clone the repository
git clone https://github.com/TensorGateLabs/TensorGate.git
cd TensorGate

# Build
dotnet build

# Run tests
dotnet test

# Local smoke test: mock upstream on :9090, proxy on :8080
./scripts/setup-local-dev.sh
./scripts/smoke-yarp.sh

# Run the proxy
dotnet run --project src/TensorGate.Proxy
```

## Contributing

Contributions are welcome. Please read the [Contributing Guidelines](CONTRIBUTING.md) before submitting a pull request.

Engineering runbooks in this repository:

- [Operating Pipeline](docs/operating-pipeline.md) — issue/PR flow and quality gates
- [Phase 2 Intelligent Orchestration](docs/phase2-intelligent-orchestration.md) — issue/PR workflow design
- [Agentic Shipping Research and Playbook](docs/agentic-shipping-research-and-playbook.md) — local-first shipping practices
- [Phase 2.3 Traceability and Evidence](docs/phase2-3-traceability-and-evidence.md) — requirement-to-merge automation
- [Agentic Development Research 2026](docs/agentic-development-research-2026.md) — maturity recommendations
- [Workflow Cost Optimization Policy](docs/workflow-cost-optimization.md) — CI minute policy
- [Repository Organization](docs/repository-organization.md) — org board and automation

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## References

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [Microsoft YARP Documentation](https://microsoft.github.io/reverse-proxy/)
