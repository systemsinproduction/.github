# Systems in Production

**Zero-bloat, fail-closed open-source engineering tools and production architecture notes across cloud storage, FinOps, AppSec, data platforms, and real-time AI.**

- **Studio & Case Studies:** [systemsinproduction.dev](https://systemsinproduction.dev)
- **Writing & RSS:** [systemsinproduction.dev/writing](https://systemsinproduction.dev/writing/) · [RSS](https://systemsinproduction.dev/rss.xml)
- **Contact:** `hello@systemsinproduction.dev`

---

## Open-Source Tools (Apache-2.0)

| Tool | What It Solves | Footprint | Try It |
| --- | --- | --- | --- |
| **[`buckettrace`](https://github.com/systemsinproduction/buckettrace)** `v0.2.0` | **`strace` for AWS S3, GCS, and Cloudflare R2.** Catches hidden read-only `LIST`/`HEAD` API request storms & cross-region egress in `pytest`/CI and blocks accidental prod writes pre-wire across 14 Python storage clients, `pandas`/`pyarrow.fs`, Python child processes & `pytest-xdist` — with exact `file:line` call sites, Jupyter magics, loopback proxy, and SHA-256 Zero-Write Receipts that downgrade to `INCOMPLETE` when unmonitored engines or external binaries run. | Python `>=3.11` · **0 runtime deps** (pure stdlib) · zero telemetry | `pip install buckettrace` · [Live Demo](https://systemsinproduction.github.io/buckettrace/) · [PyPI](https://pypi.org/project/buckettrace/) · [Marketplace](https://github.com/marketplace/actions/buckettrace-s3-gcs-r2-write-guard-cost-gate) · [Case Study](https://systemsinproduction.dev/work/buckettrace/) |
| **[`vexgate`](https://github.com/systemsinproduction/vexgate)** `v0.2.0` | **Zero-server Git-native security decision memory, regression gate & VEX generator.** Sits behind Trivy, Grype, OSV-Scanner, Semgrep, Gitleaks, `npm audit`, and `pip-audit` (`2,359 / 2,359` Trivy + Grype pairs combined across 9 public images) — preserves human triage behind `CODEOWNERS`, catches silent `REGRESSED` CVEs, enforces expiry deadlines, and exports OpenVEX v0.2.0 / CycloneDX 1.5. | Python `>=3.11` · **1 runtime dep** (`PyYAML`) · zero telemetry | `pip install vexgate` · [Live Demo](https://systemsinproduction.github.io/vexgate/) · [PyPI](https://pypi.org/project/vexgate/) · [Marketplace](https://github.com/marketplace/actions/vexgate-security-regression-gate) · [Case Study](https://systemsinproduction.dev/work/vexgate/) |
| **[`parqdiff`](https://github.com/systemsinproduction/parqdiff)** `v0.1.0` | **Out-of-core semantic diff, Fisher-gated root-cause slices & CI gate for Parquet.** Catches `LEFT JOIN` fan-out, `1000×` unit flips, NULL/NaN spikes, `L∞` embedding drift, and bad days/regions across Parquet, Hive, GeoParquet, CSV, JSONL, DuckDB tables & DataFrames — plus native `git diff *.parquet`, `pytest11`, Jupyter `%parqdiff`, and zero-egress HTML What-If reports. | Python `>=3.11` · **1 runtime dep** (`duckdb>=1.3`) · zero telemetry | `pip install parqdiff` · [Live Demo](https://systemsinproduction.github.io/parqdiff/) · [PyPI](https://pypi.org/project/parqdiff/) · [Case Study](https://systemsinproduction.dev/work/parqdiff/) |

---

## Engineering Principles

Every tool released here follows the same baseline invariants:

- **Minimal dependencies:** `0–1` runtime dependencies, pure Python `>=3.11` stdlib wherever possible.
- **Fail-closed defaults:** Strict schema validation, traversal-safe normalization, atomic writes (`fsync` + `os.replace`), and honest coverage boundaries.
- **Zero telemetry & zero egress:** No phone-home analytics, no external web fonts, no CDN scripts inside generated HTML/UI reports.
- **Verifiable builds:** PyPI OIDC Trusted Publishing with PEP 740 attestations, `pytest -W error` across Python `3.11–3.14` + Windows, and `0` Bandit findings.

---

## Recent Writing

- [Why a Read-Only IAM Role Won't Stop a 13,000× S3/GCS Metadata Bill (and How to Catch It in `pytest`)](https://systemsinproduction.dev/writing/iam-wont-stop-storage-api-storms/)
- [Why Developers Ignore CI Security Scans (and How Git-Native Decision Memory Fixes It)](https://systemsinproduction.dev/writing/why-developers-ignore-ci-security-scans/)
- [Why Headline LLM Eval Averages Lie: Same ~49% Score, a Third of Safety Flags Gone](https://systemsinproduction.dev/writing/why-headline-llm-eval-averages-lie/)
- [What Breaks First in Real-Time Voice AI: CPU Autoscaling, Memory Reservations, and Empty Rooms](https://systemsinproduction.dev/writing/scaling-and-cost-traps-in-realtime-voice-agents/)
