# TensorGate Architecture

TensorGate is a [YARP](https://github.com/microsoft/reverse-proxy) reverse proxy
meant to run as a **sidecar** between an application and its upstream Large Language
Model (LLM) provider, so it can inspect and gate LLM traffic.

**Status: early scaffold.** The proxy, prompt extraction, the classification seam and
SSE pass-through are built and tested. The shipped classifier,
`AllowAllPromptClassifier`, allows every prompt, so nothing is blocked today. The
classification model, response inspection, model hot reload and every latency or
memory figure are planned, not built: see [Planned design](#planned-design-not-built).
No latency or memory has been measured.

This document describes what the code does today, then the planned design. The
rationale behind the major choices is recorded as
[Architecture Decision Records](adr/README.md).

## Deployment topology (current)

The intended deployment is next to the workload it protects (same pod or same host),
with outbound LLM traffic routed through the proxy. Today only routes that carry the
`TensorGate.Classify` metadata flag go through the classification seam; the sample
`appsettings.json` sets it on `/v1/*`.

```mermaid
flowchart LR
    App["Application<br/>(internal)"]
    subgraph Sidecar["TensorGate proxy"]
        direction LR
        Y["YARP proxy<br/>request/response transforms"]
        J["Utf8JsonReader prompt extractor"]
        C["IPromptClassifier<br/>AllowAllPromptClassifier (placeholder)"]
        S["SSE pass-through<br/>(headers only, no inspection)"]
        Y --> J --> C
        Y --- S
    end
    Up["Upstream LLM provider<br/>(OpenAI-compatible)"]

    App -->|outbound request| Y
    C -->|allow| Up
    C -.->|"block 403 (seam tested with a stub; placeholder never blocks)"| App
    Up -->|"response / text/event-stream"| S
    S -->|stream through| App
```

If Mermaid is not rendered, the equivalent topology:

```text
┌──────────────┐   request    ┌────────────────────────────────────────────────┐   allow    ┌───────────────┐
│  Application │ ───────────▶ │                TensorGate proxy                │ ────────▶  │  LLM provider │
│  (internal)  │ ◀─────────── │                                                │ ◀────────  │  (upstream)   │
└──────────────┘  block (403) │  ┌────────┐   ┌────────────┐   ┌─────────────┐ │  response  └───────────────┘
                              │  │  YARP  │──▶│ Utf8Json   │──▶│ IPrompt-    │ │
                              │  │  proxy │   │ prompt     │   │ Classifier  │ │
                              │  │        │   │ extractor  │   │ (allow-all) │ │
                              │  └────────┘   └────────────┘   └─────────────┘ │
                              │       │  response: SSE headers set, streamed   │
                              └────────────────────────────────────────────────┘
```

## Components (current)

| Component | Project | Responsibility | State |
|:----------|:--------|:---------------|:------|
| Reverse proxy | `TensorGate.Proxy` | YARP host; routing, request/response transforms, `/health`. Config-driven via `appsettings.json`. | Built |
| Prompt extraction | `TensorGate.Core` (`Json/`) | `Utf8JsonReader` state machine that copies the prompt bytes (`messages[].content` or `prompt`) into an `IBufferWriter<byte>`, with no JSON DOM and no intermediate strings ([ADR-0002](adr/0002-zero-allocation-utf8jsonreader.md)). | Built |
| Classification seam | `TensorGate.Core` (`Classification/`) | `IPromptClassifier` over `ReadOnlySpan<byte>`. `Program.cs` registers `AllowAllPromptClassifier`, which returns `Allow` for every prompt. | Seam built; classifier is a placeholder |
| SSE pass-through | `TensorGate.Proxy` (`Streaming/`) | Detects `text/event-stream`, sets `Cache-Control: no-cache`, `Connection: keep-alive` and `X-Accel-Buffering: no`; response buffering is off in the cluster config. | Built |
| SSE rolling window | `TensorGate.Core` (`Streaming/`) | `SseRollingWindow`, a fixed-size forward-only peek buffer, with unit tests. Not wired into the proxy yet. | Class built; not used |
| Mock upstream | `TensorGate.MockUpstream` | Test double standing in for an OpenAI-compatible provider (echo + SSE endpoints). | Built |
| Tests | `TensorGate.Tests` | Unit and in-process integration tests across the proxy, extractor and streaming paths. | Built |

The solution targets **.NET 10** with the latest stable C# language version,
configured centrally via `Directory.Build.props`.

## Request path (current, synchronous gate)

1. **Interception.** YARP matches the inbound request to a route. The prompt
   classification request transform attaches only to routes carrying the
   `TensorGate.Classify` metadata flag; other routes pass through untouched
   ([ADR-0001](adr/0001-yarp-reverse-proxy.md)).
2. **Body capture.** On a classified route with a JSON body, the request body is
   copied into a `MemoryStream` and then into a byte array. This allocates per
   request, so the request path is not allocation-free today.
3. **Prompt extraction.** The `Utf8JsonReader` state machine reads the buffered UTF-8
   and writes the prompt bytes into an `ArrayBufferWriter<byte>`
   ([ADR-0002](adr/0002-zero-allocation-utf8jsonreader.md)).
4. **Classification.** `IPromptClassifier.Classify(ReadOnlySpan<byte>)` returns
   `Allow` or `Block`. The shipped `AllowAllPromptClassifier` always returns `Allow`.
5. **Decision gate:**
   - **Block** → the transform writes a structured `403` response and does not
     forward. This path is covered by tests that use a stub classifier.
   - **Allow** → the buffered body is put back on `HttpContext.Request.Body` and
     YARP forwards the original payload upstream byte-for-byte.

## Response path (current, streaming)

For `text/event-stream` (SSE) responses, a response transform sets the streaming
headers above, Kestrel's minimum response data rate is disabled for long-lived
streams, and the cluster config sets `AllowResponseBuffering: false`, so tokens are
forwarded as they arrive. Response content is not inspected today.

## Planned design (not built)

Everything in this section is design intent for Sprints 2 and 3. None of it is in
the code yet, and none of the numbers below has been measured.

### Classifier

Replace `AllowAllPromptClassifier` with local INT8 ONNX MiniLM inference on CPU,
behind the same `IPromptClassifier` seam
([ADR-0003](adr/0003-int8-onnx-cpu-inference.md)). This needs a tokenizer and the
ONNX Runtime package, neither of which is referenced yet.

### Response inspection

Wire `SseRollingWindow` into the response transform so streamed content is inspected
over a sliding window instead of accumulating the whole body.

### Model lifecycle (Sprint 3)

Hot-swap the classification model with zero downtime. Session lifetime would be
managed by a lock-free reference-counting disposal pattern (`RefCountDisposable`) so
an old `InferenceSession` is reclaimed only after the last in-flight request releases
it ([ADR-0004](adr/0004-refcountdisposable-model-lifecycle.md)). No
`RefCountDisposable` type exists in the code yet.

### Performance targets (not measured)

| Metric | Target | Planned mechanism |
|:-------|:-------|:------------------|
| End-to-end latency | < 50 ms | INT8 quantization + AVX-512 VNNI |
| Inference latency | 8–12 ms | Static quantization, L3-resident weights |
| Heap allocations (hot path) | 0 bytes | `Span<T>`, `ArrayPool<T>`, `Utf8JsonReader`; today the request body is buffered into a byte array |
| Model memory | ~23 MB | INT8 weight compression |
| Model hot-reload | Zero downtime | Atomic `RefCountDisposable` double buffering |

### NIST AI RMF alignment (planned)

The planned design maps to the four functions of [NIST AI 600-1](https://www.nist.gov/artificial-intelligence):

- **Govern** — policy-as-code in the classification gate; all LLM traffic on
  classified routes inspected regardless of source.
- **Map** — prompt extraction and classification identify adversarial inputs in context.
- **Measure** — adversarial validation (HarmBench) and benchmark gates quantify recall
  and latency. Neither runs today.
- **Manage** — synchronous blocking and deterministic resource management contain risk
  before traffic reaches upstream providers.

### Sprint roadmap

| Sprint | Focus | State |
|:-------|:------|:------|
| Sprint 1 | Foundational scaffolding & proxy mechanics (YARP, span-based prompt extractor, SSE pass-through, classification seam) | In progress |
| Sprint 2 | Memory optimization & inference engines (tokenizer, INT8 ONNX MiniLM) | Not started |
| Sprint 3 | Concurrency, hot-swapping & adversarial validation (`RefCountDisposable`, HarmBench) | Not started |

See the [project board](https://github.com/orgs/TensorGateLabs/projects/1) for live status.
