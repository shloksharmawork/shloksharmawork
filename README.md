# Hi, I'm Shlok Sharma 👋

Software Engineering Intern at **RayTrace-Inc** · **OpenTelemetry Python** contributor (CNCF Individual CLA signed)  
Focused on **Rust & C++20 systems tooling, AI agent evaluations, observability, kernel-level sandboxes, and Python/TypeScript reliability**.

---

### Highlights

- **RayTrace-Inc (SWE Intern):** Built & hardened gVisor/E2B/Modal evidence collection, retention watermarks, Windows SQLite/process-tree fixes, Claude Code Stop-hook delivery, and claim-verification tooling (`#990`, `#1001`, `#1004`, `#1016`, `#1017`, `#1018`, `#1019`, `#1024`, open `#1034`), plus internal eval adjudication CLI and timestamp/lifecycle fixes.
- **OpenTelemetry (`opentelemetry-python` & `-contrib`) & Jaeger:**
  - Merged fix: `to_json()` crash on `bytes` attributes ([#6137](https://github.com/open-telemetry/opentelemetry-python/issues/6137) → PR [#6142](https://github.com/open-telemetry/opentelemetry-python/pull/6142))
  - Open PRs: FastAPI `cloudpickle` compatibility ([#5558](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/5558)), `LoggingHandler.emit()` error routing ([#5576](https://github.com/open-telemetry/opentelemetry-python-contrib/pull/5576))
  - Technical code reviews: [`opentelemetry-python#6193`](https://github.com/open-telemetry/opentelemetry-python/pull/6193), [`#6192`](https://github.com/open-telemetry/opentelemetry-python/pull/6192), [`#6089`](https://github.com/open-telemetry/opentelemetry-python/pull/6089), [`jaeger-ui#5185`](https://github.com/jaegertracing/jaeger-ui/pull/5185)
  - Verified bug reports & minimal repros: `#6168`, `#6171`, `#6173`, `#6182`, `#6183`, `#6184`, `#6185`, `#5584`, `#5585`, [`jaeger-ui#4950`](https://github.com/jaegertracing/jaeger-ui/issues/4950)
- **Public Repro Gists:** Minimal reproduction scripts for OpenTelemetry Python bugs on [my Gists page](https://gist.github.com/shloksharmawork).

---

### Tech Stack

`Rust` · `C++20` · `Python` · `TypeScript` · `Node.js` · `OpenTelemetry` · `FastAPI` · `SQLite` · `gVisor` · `E2B` · `Modal` · `GitHub Actions`

---

### Selected Projects

- **[misdecode](https://github.com/shloksharmawork/misdecode)** ([v0.2.0](https://github.com/shloksharmawork/misdecode/releases/tag/v0.2.0)) [![CI](https://github.com/shloksharmawork/misdecode/actions/workflows/ci.yml/badge.svg)](https://github.com/shloksharmawork/misdecode/actions/workflows/ci.yml) — Zero-dependency, zero-`unsafe` Rust CLI that finds concrete wrong-value byte witnesses for `postcard` and `bincode` schema changes and cross-codec migrations (exact over modelled integers, bounded over containers)
- **[linebounce](https://github.com/shloksharmawork/linebounce)** ([v0.1.0](https://github.com/shloksharmawork/linebounce/releases/tag/v0.1.0)) [![CI](https://github.com/shloksharmawork/linebounce/actions/workflows/ci.yml/badge.svg)](https://github.com/shloksharmawork/linebounce/actions/workflows/ci.yml) — Deterministic C++20 unit tests for cache-line ownership transfers, true/false sharing, and counterfactual layout replay (Clang TSan runtime replacement)
- **[otel-lint](https://github.com/shloksharmawork/otel-lint)** ([v0.1.0](https://github.com/shloksharmawork/otel-lint/releases/tag/v0.1.0)) [![CI](https://github.com/shloksharmawork/otel-lint/actions/workflows/ci.yml/badge.svg)](https://github.com/shloksharmawork/otel-lint/actions/workflows/ci.yml) — Zero-dependency linter that catches real OpenTelemetry Python bugs before they silently drop traces, metrics, or logs
- **[kavach-grid](https://github.com/shloksharmawork/kavach-grid)** — Air-Gapped Zero-Trust Network Micro-Segmentation & Cryptographic Canary Engine
- **[pawboost](https://github.com/shloksharmawork/pawboost)** — Digital fundraising system for animal shelters

---

### GitHub Stats

[![GitScore](https://gitscore.live/api/badge/shloksharmawork)](https://gitscore.live/shloksharmawork)

---

📫 Connect: [X / Twitter (@shlokworks)](https://x.com/shlokworks) · [GitHub](https://github.com/shloksharmawork)
