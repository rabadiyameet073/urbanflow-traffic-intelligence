<div align="center">

<img src="packages/web/public/favicon.svg" alt="UrbanFlow AI Logo" width="64" height="64" />

# UrbanFlow AI

### Open-Source Adaptive Traffic Intelligence, Zero-Trust Emergency Preemption & Invariant-Enforced Signal Control

**AI advises. Telemetry observes. Only the Deterministic Safety Kernel actuates.**

[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](tsconfig.base.json)
[![Node.js](https://img.shields.io/badge/Node.js-20%20%7C%2024-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](.nvmrc)
[![Cloudflare Workers](https://img.shields.io/badge/Edge-Cloudflare_Workers_%2B_DO-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](packages/edge/wrangler.toml)
[![MongoDB](https://img.shields.io/badge/Operational_Store-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](db/README.md)
[![Kafka + PySpark](https://img.shields.io/badge/Big_Data-Kafka_%2B_PySpark_%2B_Parquet-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)](pipeline/README.md)
[![Meta AI](https://img.shields.io/badge/Meta_AI-Muse_Spark_%2B_Llama_3.1-0668E1?style=for-the-badge&logo=meta&logoColor=white)](docs/muse-prompts/README.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

[**Watch Demo Video (2:43)**](https://github.com/rabadiyameet073/urbanflow-traffic-intelligence/releases/download/v1.0.0-demo/UrbanFlow-AI-Walkthrough-720p.mp4) · [**Launch Post (LinkedIn)**](https://www.linkedin.com/posts/meet-rabadiya-073-rmdu_metaai-metaglobalaihackathon-artificialintelligence-ugcPost-7523954334313922560-b4JE/) · [**Product Showcase (LinkedIn)**](https://lnkd.in/p/dbr4g4Ek) · [**Architecture Guide**](docs/design/ARCHITECTURE.md) · [**Safety Case**](docs/validation/SAFETY_CASE.md) · [**Benchmark Ledger**](docs/validation/RESULTS.md) · [**API Contract**](docs/design/API.md) · [**Limitations**](docs/validation/LIMITATIONS.md)

</div>

<br />

<div align="center">

### Live Platform Walkthrough & Emergency Preemption Demo

<a href="https://github.com/rabadiyameet073/urbanflow-traffic-intelligence/releases/download/v1.0.0-demo/UrbanFlow-AI-Walkthrough-720p.mp4" title="Click to stream or download the full 2:43 UrbanFlow AI walkthrough with audio">
  <img src="docs/assets/demo-preview.gif" alt="UrbanFlow AI — Full 0:00 to 2:43 Adaptive Traffic Intelligence & Emergency Preemption Demo Preview" width="880" />
</a>

<br />

[![Watch Full 2:43 Walkthrough With Audio (MP4)](https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_Watch_Full_Demo_With_Audio_(2%3A43_MP4)-0EA5E9?style=for-the-badge)](https://github.com/rabadiyameet073/urbanflow-traffic-intelligence/releases/download/v1.0.0-demo/UrbanFlow-AI-Walkthrough-720p.mp4)
[![Watch on LinkedIn (With Audio)](https://img.shields.io/badge/LinkedIn-Watch_Full_Video_Post-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/posts/meet-rabadiya-073-rmdu_metaai-metaglobalaihackathon-artificialintelligence-ugcPost-7523954334313922560-b4JE/)
[![LinkedIn Showcase](https://img.shields.io/badge/LinkedIn-Showcase_Link-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://lnkd.in/p/dbr4g4Ek)

<p><em>Above is a silent full-arc GIF preview starting from <code>0:00</code> (GitHub README strips audio from inline previews).<br />
<strong>Watch with full audio &amp; full <code>0:00–2:43</code> HD playback:</strong>
<a href="https://www.linkedin.com/posts/meet-rabadiya-073-rmdu_metaai-metaglobalaihackathon-artificialintelligence-ugcPost-7523954334313922560-b4JE/">LinkedIn Video Launch Post</a> ·
<a href="https://lnkd.in/p/dbr4g4Ek">LinkedIn Showcase (<code>lnkd.in/p/dbr4g4Ek</code>)</a> ·
<a href="https://github.com/rabadiyameet073/urbanflow-traffic-intelligence/releases/download/v1.0.0-demo/UrbanFlow-AI-Walkthrough-720p.mp4">Full HD MP4 with Stereo Audio (<code>v1.0.0-demo</code>)</a></em></p>

</div>

> [!IMPORTANT]
> **Research Simulator & Decision-Support Platform:** UrbanFlow AI runs in browser Web Workers and headless Node isolates. It is **not** connected to physical 170/2070/ATC signal cabinets, is **not** certified for field traffic safety, and makes no claim of live municipal deployment. Read [docs/validation/LIMITATIONS.md](docs/validation/LIMITATIONS.md) and [docs/validation/SAFETY_CASE.md](docs/validation/SAFETY_CASE.md) before citing any metric.

---

## Executive Summary & Product Thesis

Every day, commuters lose hours idling at blind, fixed-time traffic relays while emergency vehicles lose critical minutes trapped behind red lights and empty cross-streets. Yet cities hesitate to hand physical intersections over to neural networks or black-box optimization loops—because in cyber-physical infrastructure, an ungrounded model output or conflicting green indication is not a bad text completion; it is a physical collision risk.

**UrbanFlow AI** resolves this tension with a strict architectural separation of concerns:

1. **Deterministic Simulation & Safety Core (`@urbanflow/core`)** — A zero-dependency (Zod-only), bit-reproducible microscopic traffic engine and **Single-Writer Safety Kernel** that enforces physical clearance and conflict invariants (`I1–I6`) on every `100 ms` tick.
2. **Real-Time Dual-Twin Operator Control Room (`@urbanflow/web`)** — A framework-light vanilla TypeScript dashboard running a side-by-side **Fixed-Time vs. Adaptive Digital Twin** inside a dedicated Web Worker with zero-copy transferable `Float32Array`/`Uint8Array` frame buffers.
3. **Zero-Trust V2X Emergency Preemption & Edge Gateway (`@urbanflow/edge`)** — A Cloudflare Worker + SQLite Durable Object gateway verifying inbound Emergency Vehicle Preemption (EVP) beacons across a **6-barrier cryptographic & physical defense pipeline**.
4. **Hallucination-Guarded Meta AI Copilot (`packages/edge/src/copilot`)** — An advisory-only intelligence layer (`Muse Spark 1.3 → Workers AI Llama 3.1 8B → Deterministic Template`) backed by Zod structured contracts, read-only snapshot tool calling, circuit breakers, micro-USD budget enforcement, and a mechanical **`verifySemanticNumbers`** provenance gate.
5. **Dual-Tier Big Data & Operational Persistence (`pipeline/` & `@urbanflow/db`)** — A Kafka (KRaft) → PySpark Structured Streaming → Snappy Parquet analytical lake (with a zero-Docker TypeScript Lite twin) paired with a lock-free MongoDB operational time-series store.
6. **Honest Empirical Verification (`@urbanflow/bench` & `evals/`)** — Paired-seed statistical benchmarking with 95% bootstrap confidence intervals, automated architecture fitness gates (`pnpm fitness`), and CI-style documentation drift detection (`pnpm docs:check`).

---

## Visual Architecture & Founder Showcase

- **Full-Length Walkthrough Video (Hosted on GitHub Releases):** [UrbanFlow-AI-Walkthrough-720p.mp4 (`v1.0.0-demo`)](https://github.com/rabadiyameet073/urbanflow-traffic-intelligence/releases/download/v1.0.0-demo/UrbanFlow-AI-Walkthrough-720p.mp4) · *(Local 4K 60fps master when present: [UrbanFlow AI — Adaptive Traffic Intelligence & Emergency Preemption.mp4](./UrbanFlow%20AI%20%E2%80%94%20Adaptive%20Traffic%20Intelligence%20%26%20Emergency%20Preemption.mp4), excluded from Git via [`.gitignore`](.gitignore))*
- **Featured LinkedIn Launch Post (Meta Global AI Hackathon):** [Meet Rabadiya — UrbanFlow AI Launch & Technical Walkthrough](https://www.linkedin.com/posts/meet-rabadiya-073-rmdu_metaai-metaglobalaihackathon-artificialintelligence-ugcPost-7523954334313922560-b4JE/)
- **LinkedIn Showcase & Distribution Kit:** [https://lnkd.in/p/dbr4g4Ek](https://lnkd.in/p/dbr4g4Ek) · [`LINKEDIN_POST.md`](LINKEDIN_POST.md)

| Live 4-Way 8-Lane Intersection Twin | End-to-End Platform Architecture |
| :---: | :---: |
| <img src="docs/assets/junction.png" alt="UrbanFlow 4-way 8-lane intersection geometry" width="100%" /> | <img src="docs/assets/architecture.png" alt="UrbanFlow AI full-stack architecture diagram" width="100%" /> |
| *Right-hand 4-way, 8-lane geometry (`NB/SB/EB/WB` Thru/Right & Protected Lefts) with stop lines, 18 m/22 m intersection box clearance, and multi-class IDM kinematics.* | *Strict separation between browser Web Worker twins, Cloudflare Edge + Durable Objects, Meta AI advisory copilot, MongoDB operational store, and Kafka/PySpark lake.* |

---

## Table of Contents

1. [What You Can Do With UrbanFlow AI](#what-you-can-do-with-urbanflow-ai)
2. [How It Works: Core Algorithms & Mathematical Model](#how-it-works-core-algorithms--mathematical-model)
3. [System Architecture & Technology Stack](#system-architecture--technology-stack)
4. [Zero-Trust Security & Deterministic Safety Kernel](#zero-trust-security--deterministic-safety-kernel)
5. [Meta AI Copilot & Semantic Provenance Guard](#meta-ai-copilot--semantic-provenance-guard)
6. [Big Data Pipeline & Operational Persistence (Kafka, PySpark, Parquet & MongoDB)](#big-data-pipeline--operational-persistence-kafka-pyspark-parquet--mongodb)
7. [Empirical Benchmark Results (Honest Statistical Ledger)](#empirical-benchmark-results-honest-statistical-ledger)
8. [Deep Usage Guide: Running Every Subsystem](#deep-usage-guide-running-every-subsystem)
9. [Repository Map & Documentation Index](#repository-map--documentation-index)
10. [Known Boundaries, Governance & Licence](#known-boundaries-governance--licence)

---

## What You Can Do With UrbanFlow AI

UrbanFlow AI is built as a modular platform for **traffic engineers, distributed systems architects, AI safety researchers, and smart-city operators**. Beyond running a single web UI, here is everything you can execute, inspect, and test inside the platform:

| Capability | What You Can Do | How It Works Under the Hood | Entry Point |
| :--- | :--- | :--- | :--- |
| **1. Paired Digital-Twin Simulation** | Run Fixed-Time (`90 s` cycle) and Adaptive control side by side on **exact identical vehicle arrivals**, scrubbing/stepping from `0.5×` to `20×` speed across 8 realistic demand scenarios. | [`TwinWorld`](packages/core/src/worker/twin.ts) drives two `SimEngine` instances inside `sim.worker.ts` with isolated per-lane `Mulberry32` PRNG streams (`splitRng`) and zero-copy `Float32Array` buffer pooling. | [`packages/web/index.html`](packages/web/index.html) (`pnpm dev:web`) |
| **2. Guided 90s Executive & Judge Tour** | Launch an automated, interruptible 6-stage walkthrough (`?judge=1`) demonstrating queue clearing, ambulance preemption, incident injection, safety kernel rejections, and CI readouts. | [`JudgeTourController`](packages/web/src/ui/judge/tour.ts) orchestrates deterministic scenario transitions with Pause/Resume/Skip controls and `prefers-reduced-motion` support. | `http://localhost:5173/?judge=1` |
| **3. Authenticated Emergency Preemption (EVP)** | Dispatch emergency vehicles (Ambulance / Fire Engine alias) on any approach, test replay/tamper attacks, and watch the `IDLE → PRECLEAR → EMS_GREEN → RECOVERY` state machine execute. | [`EvpManager`](packages/core/src/control/evp.ts) computes ETA vs. `19.5 s` required lead time (`OK` vs. `TIGHT` shortfall), while [`packages/edge`](packages/edge/src/security/index.ts) gates requests with HMAC-SHA256 & Durable Object nonces. | `POST /api/evp` & Header Action |
| **4. Digital-Twin "What-If" Policy Sandbox** | Propose new adaptive controller weights (`alpha`, `beta`, `gamma`, `RATIO`, `FLOOR`, `GAP_S`, `G_MIN_EFFICIENT_S`) and run a 5-minute paired A/B twin validation before applying them. | [`evaluateProposalWhatIf`](packages/core/src/control/what_if.ts) validates Zod bounds, rejects forbidden safety keys (`YELLOW_S`, `ALL_RED_S`, etc.), and requires `> 3%` person-delay gain + `0` violations to approve. | UI Policy Tuning & Core API |
| **5. AI Incident Diagnosis & Grounded Chat** | Ask the Meta AI Copilot to diagnose bottlenecks, explain signal switches, draft public VMS advisories, or answer operator Q&A using live run snapshots. | [`CopilotRouter`](packages/edge/src/copilot/router.ts) chains `Muse Spark 1.3 → Workers AI Llama 3.1 → Template`, runs 5 read-only snapshot tools, and discards ungrounded numbers via `verifySemanticNumbers`. | `/api/copilot/{diagnose,explain,chat,advisory}` |
| **6. Multi-Page Platform Explorer** | Inspect interactive system diagrams, file-by-file module architecture, UI component tokens, dynamic data workflows, and evaluation rubrics directly inside the web app. | 7 multi-page Vite entrypoints sharing [`buildGlobalNav`](packages/web/src/ui/nav.ts) and WCAG 2.2 AA design tokens (`tokens.css`). | `/architecture.html`, `/structure.html`, `/components.html`, `/workflows.html`, `/presentation.html`, `/system.html` |
| **7. Deterministic Replay & Debug Bundles** | Share a live simulation state via URL `#` fragment input log, or export a JSON debug bundle and verify bit-identical FNV-1a state hashes from the CLI. | [`share-codec.ts`](packages/core/src/helpers/share-codec.ts), [`debug-bundle.ts`](packages/core/src/helpers/debug-bundle.ts), and [`repro.ts`](packages/bench/src/repro.ts) reconstruct `TwinWorld` tick-for-tick from recorded operator actions. | `pnpm repro <bundle.json>` |
| **8. Big Data Streaming & Time-Series Storage** | Stream 10-second lane telemetry into Kafka (KRaft) → PySpark → Snappy Parquet + SQL views, run the zero-Docker Lite processor, or query live runs from MongoDB. | [`urbanflow_stream.py`](pipeline/spark/urbanflow_stream.py), [`urbanflow_lite.ts`](pipeline/lite/urbanflow_lite.ts), and [`@urbanflow/db`](db/src/repository.ts) compute rolling 10 s windows, EWMA anomalies, and idempotent BSON upserts. | `pipeline/Makefile`, `/api/db/*` |
| **9. Statistical Benchmarking & AI Evals** | Re-run all 8 scenarios + 3 EVP distance sweeps with 10,000 bootstrap resamples, evaluate AI copilot accuracy on 30 fault-injected incidents, and enforce 7 architecture fitness gates. | [`runner.ts`](packages/bench/src/runner.ts), [`evals/replay.mjs`](evals/replay.mjs), [`scripts/fitness.mjs`](scripts/fitness.mjs), and [`scripts/docs-check.mjs`](scripts/docs-check.mjs). | `pnpm bench`, `pnpm eval:replay`, `pnpm verify` |

---

## How It Works: Core Algorithms & Mathematical Model

### 1. Microscopic Traffic Physics & Struct-of-Arrays Engine (`packages/core/src/sim/`)

Every simulated vehicle moves at a fixed discrete step `TIMING.SIM_DT_S = 0.1 s` using the **Intelligent Driver Model (IDM)** car-following kinematics stored in cache-friendly **Struct-of-Arrays (SoA)** typed buffers (`pos`, `vel`, `typ`, `wait`, `stops`, `flags`, `order` in [`lane.ts`](packages/core/src/sim/lane.ts)) with zero per-tick heap allocations (see [ADR-0015](docs/adr/0015-struct-of-arrays-vehicle-storage.md)).

Each intersection models **4 coarse phases across 8 right-hand-traffic approach lanes** (`NB-TR`, `NB-L`, `SB-TR`, `SB-L`, `EB-TR`, `EB-L`, `WB-TR`, `WB-L`) and **5 heterogeneous vehicle classes** with occupancy (`pax`) and CO₂ emission assumptions ([`contracts.ts`](packages/core/src/contracts.ts)):

| Vehicle Class | Length (m) | Max Speed | Max Accel / Decel | Occupancy (`pax`) | Priority Weight ($W_v$) | Fuel Type |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `BIKE` | `1.8 m` | `7.0 m/s` (`25.2 km/h`) | `3.0 / 2.5 m/s²` | `1.0` | `1.0` | `none` |
| `CAR` | `4.5 m` | `13.9 m/s` (`50.0 km/h`) | `2.5 / 2.0 m/s²` | `1.4` | `1.2` | `gasoline` (`2.31 kg/L`) |
| `BUS` | `12.0 m` | `11.1 m/s` (`40.0 km/h`) | `1.2 / 1.5 m/s²` | `45.0` | `8.5` | `diesel` (`2.68 kg/L`) |
| `TRUCK` | `16.5 m` | `11.1 m/s` (`40.0 km/h`) | `0.8 / 1.2 m/s²` | `1.0` | `2.0` | `diesel` (`2.68 kg/L`) |
| `AMBULANCE` (`FIRE_ENGINE` alias) | `6.5 m` | `15.0 m/s` (`54.0 km/h`) | `3.5 / 2.5 m/s²` | `2.0` | `1000.0` | `diesel` (`2.68 kg/L`) |

### 2. Switching-Cost-Aware Dynamic Pressure Control (`packages/core/src/control/pressure.ts` & `adaptive.ts`)

Unlike naive greedy controllers that thrash phases on minor queue fluctuations (wasting `5.5 s` per switch in yellow + all-red clearance), UrbanFlow's adaptive controller combines **multi-modal lane pressure** with explicit **switching-cost guards**:

$$\text{Pressure}(\text{lane}) = \alpha \cdot N_{\text{veh}} + \beta \cdot \frac{\sum W_v \cdot \text{wait}_v}{10} + \gamma \cdot 10 \cdot \frac{L_{\text{queue}}}{L_{\text{lane}}}$$

$$\text{Pressure}(\text{phase}) = \sum_{\text{lane} \in \text{phase}} \text{Pressure}(\text{lane})$$

At each `10.0 s` planning cadence (`TIMING.PLANNING_WINDOW_S`), [`AdaptiveController.decide()`](packages/core/src/control/adaptive.ts) evaluates transitions in strict priority order using frozen tuned parameters ([`params.tuned.json`](packages/core/src/control/params.tuned.json), tuned exclusively on training seeds `1–100` per [ADR-016](docs/adr/0016-tune-train-seeds-held-out-reporting.md)):

1. **Safety Hold (`G_MIN_S = 7.0 s`)**: Never switch before the mandatory minimum green.
2. **Rest on No Competing Demand**: If all other phases have zero vehicles, stay green rather than cycling empty approaches.
3. **Max Green Cap (`G_MAX_S = 65.0 s`)**: Yield when the active phase reaches maximum green and another phase has demand.
4. **Efficiency Hold (`G_MIN_EFFICIENT_S = 25.0 s`)**: Prevent rapid phase oscillation that wastes clearance intervals.
5. **Gap-Out (`GAP_S = 3.0 s`)**: Switch early when the active phase empties for `3.0 s` while another phase waits.
6. **Ratio & Floor Switching Guard**: Switch only when competing pressure decisively beats current pressure:
   $$P_{\text{best}} > \text{RATIO} \cdot P_{\text{current}} + \text{FLOOR} \quad (\text{defaults: } \text{RATIO} = 3.0,\; \text{FLOOR} = 8.0)$$

### 3. Vision Perception & Camera Mode (`packages/core/src/vision/camera_mode.ts`)

For vision-based queue estimation without requiring a live GPU during browser evaluation, [`camera_mode.ts`](packages/core/src/vision/camera_mode.ts) parses offline **SAM 3.1** segmentation masks (`asphalt`, `vehicle`, `stop_line`) into 8-lane vehicle counts and queue lengths, and executes deterministic **perception-noise robustness sweeps** (`0%–50%` sensor perturbation using an integer-safe triangle wave to preserve cross-engine bit determinism).

---

## System Architecture & Technology Stack

### High-Level Data & Control Flow

```
  ┌─────────────────────────────────────────────────────────────────────────┐
  │  BROWSER OPERATOR CONTROL ROOM (@urbanflow/web — 7 Multi-Page Views)    │
  │  Vanilla TS · Canvas 2D (60 FPS interpolation) · Custom SVG · Tokens    │
  │  Main thread handles UI/rendering only; owns no simulation ticks        │
  └──────────────────────────┬──────────────────────────────┬───────────────┘
             Zero-Copy       │                              │ HTTPS JSON
             Transferable    ▼                              ▼ (Zod-validated)
  ┌───────────────────────────────┐        ┌────────────────────────────────┐
  │  DEDICATED WEB WORKER         │        │  CLOUDFLARE EDGE GATEWAY       │
  │  (sim.worker.ts)              │        │  (@urbanflow/edge)             │
  │  • TwinWorld (Fixed vs Adapt) │        │  • 6-Barrier EVP Auth & Nonce  │
  │  • 8-Lane Mulberry32 Streams  │        │  • SQLite Durable Object Room  │
  │  • Single-Writer SafetyKernel │        │  • Meta AI Copilot & Guard     │
  │  • NTCIP-1202 Bitmask Mapper  │        │  • Micro-USD Budget Guard      │
  └──────────────┬────────────────┘        └───────────┬────────────────────┘
                 │                                     │
                 │ 10s Windowed Telemetry              │ Operational CRUD
                 ▼                                     ▼
  ┌───────────────────────────────┐        ┌────────────────────────────────┐
  │  BIG DATA STREAMING PLANE     │        │  OPERATIONAL TIME-SERIES STORE │
  │  (pipeline/)                  │        │  (@urbanflow/db — MongoDB)     │
  │  • Kafka (KRaft) 3.8.0        │        │  • WiredTiger Lock-Free Writes │
  │  • PySpark 3.5.2 Streaming    │        │  • Idempotent _id Keys         │
  │  • Parquet Lake + SQL Views   │        │  • Automatic Memory Fallback   │
  │  • TS Lite Runner (No JVM)    │        └────────────────────────────────┘
  └───────────────────────────────┘
```

### Strict Package Dependency Law (Enforced by `scripts/fitness.mjs`)

`@urbanflow/core` depends **only on `zod`**—zero Node/DOM globals, zero `Math.random()`, zero `Date.now()`, zero `performance.now()`. `@urbanflow/db` depends only on `core` and `mongodb`. `edge`, `web`, and `bench` depend on `core` (with `edge` also consuming `db`). Nothing may import `web`, and circular imports fail the build automatically.

### Verified Technology Stack & Pinned Versions

| Layer | Technologies Used | Version / Pin | Where Configured |
| :--- | :--- | :--- | :--- |
| **Language & Runtime** | TypeScript, Node.js, pnpm Workspaces | TS `5.9.3` (lockfile), Node `20` / `24`, pnpm lockfile `9.0` | [`tsconfig.base.json`](tsconfig.base.json), [`.nvmrc`](.nvmrc), [`pnpm-workspace.yaml`](pnpm-workspace.yaml) |
| **Schema & Contracts** | Zod (wire contracts + `z.toJSONSchema`) | `3.25.76` | [`packages/core/src/contracts.ts`](packages/core/src/contracts.ts) |
| **Frontend & Rendering** | Vanilla TypeScript, Canvas 2D, Web Workers, Vite | Vite `5.4.21`, zero UI frameworks | [`packages/web/vite.config.ts`](packages/web/vite.config.ts) |
| **Edge & Distributed State** | Cloudflare Workers, SQLite Durable Objects, Web Crypto | Wrangler (`compatibility_date`) | [`packages/edge/wrangler.toml`](packages/edge/wrangler.toml) |
| **AI Copilot Chain** | Meta Model API (`muse-spark-1.3`), Workers AI (`@cf/meta/llama-3.1-8b-instruct`), Template | Versioned `*.v1` prompts | [`packages/edge/src/copilot/`](packages/edge/src/copilot/router.ts) |
| **Operational NoSQL Store** | MongoDB (`mongodb` Node driver + `pymongo` mirror) | Local / Atlas + in-memory fallback | [`db/package.json`](db/package.json) |
| **Big Data Pipeline** | Python, Apache Kafka (KRaft), PySpark, PyArrow, SQL | Python `3.11.9`, Kafka `3.8.0`, PySpark `3.5.2`, PyArrow `16.1.0` | [`pipeline/docker-compose.yml`](pipeline/docker-compose.yml), [`pipeline/README.md`](pipeline/README.md) |
| **Testing & Verification** | Vitest, fast-check (property tests), pytest, ruff, mypy, custom fitness gates | Vitest `2.1.9` | [`vitest.config.ts`](vitest.config.ts), [`scripts/fitness.mjs`](scripts/fitness.mjs) |
| **Deployment Targets** | Cloudflare Pages + Workers, Vercel SPA config | Static SPA + Edge Worker | [`vercel.json`](vercel.json), [`docs/runbooks/DEPLOY.md`](docs/runbooks/DEPLOY.md) |

---

## Zero-Trust Security & Deterministic Safety Kernel

UrbanFlow treats all external packets, AI outputs, and even main-thread worker messages as untrusted input. Actuation authority is isolated behind a **6-Barrier Defense-in-Depth Pipeline**:

```
  Inbound V2X / API Request
     │
     ├─► [1. Edge HTTP & Origin Gate]      Method/Content-Type/Body Cap (4 KB EVP) + Strict CORS Allowlist
     ├─► [2. Timestamp Skew Window]        Rejects stale or future-dated EVP beacons outside ±30 s
     ├─► [3. Constant-Time HMAC-SHA256]    crypto.subtle.verify over canonical sorted-key JSON (no timing leaks)
     ├─► [4. Atomic Nonce Replay Store]    Durable Object SQLite `INSERT OR IGNORE` rejects replayed packets (409)
     ├─► [5. Storm Guard Rate Limiter]     > 20 req / 10 s triggers automated 30 s junction lockout (429 + Retry-After)
     └─► [6. Single-Writer Safety Kernel]  Only component permitted to construct `SignalState` (Enforces I1–I6)
            │
            └─► [Software Watchdog]        Heartbeat loss trips `FLASH_RED` within 1 tick (100 ms); recovers via `ALL_RED`
```

### The Six Safety Kernel Invariants (`I1–I6`)

| ID | Invariant | Enforcement Mechanism | Verification Status ([`SAFETY_CASE.md`](docs/validation/SAFETY_CASE.md)) |
| :---: | :--- | :--- | :--- |
| **I1** | **No Conflicting Non-Red Indications** ($\text{Phase}(a) \neq \text{Phase}(b) \implies \neg(\text{NonRed}(a) \land \text{NonRed}(b))$) | Conflict monitor inside [`SafetyKernel`](packages/core/src/control/kernel.ts); conflict forces `failSafe()` | **Tested** (`core.test.ts`) & `0` conflicts across all benchmark runs |
| **I2** | **Mandatory Clearance Intervals** (`YELLOW = 3.5 s`, `ALL_RED = 2.0 s` on every phase switch) | Hard state-machine transition constraint | **Tested** (`core.test.ts`) |
| **I3** | **Bounded Normal Green** ($G_{\min} = 7.0\,\text{s}$, $G_{\max} = 65.0\,\text{s}$; up to `90.0 s` under EVP hold) | Parameter clamping inside controller & kernel | Code-reviewed; no standalone green-bound test yet (disclosed in `SAFETY_CASE.md`) |
| **I4** | **Anti-Starvation Bound** (`MAX_RED_WAIT_S = 120.0 s`, $+60\,\text{s}$ post-EVP grace) | Continuous per-phase red-wait tracker | Code-reviewed; automated 120 s starvation test open (`QA-03`) |
| **I5** | **Unbypassable Clearance Under Preemption** (no caller or ambulance can shorten yellow/all-red) | **Structural type-level guarantee:** `ControlAction` and `EvpDirective` carry no duration-override fields | Type-level + I2 test coverage |
| **I6** | **Fail-Safe `FLASH_RED` & Gated Recovery** | `FLASH_RED` entered only via `failSafe()`; recovery mandates full `2.0 s` `ALL_RED` before baseline green | **Tested** (`core.test.ts` + 4 watchdog tests in `system_design.test.ts`) |

*See [docs/design/DISTRIBUTED_AND_SECURITY_GUIDE.md](docs/design/DISTRIBUTED_AND_SECURITY_GUIDE.md) for direct line-by-line code references across `kernel.ts`, `evp.ts`, `watchdog.ts`, `hmac.ts`, `security/index.ts`, and `Room.ts`.*

---

## Meta AI Copilot & Semantic Provenance Guard

In UrbanFlow AI, the LLM layer **never touches signal state**. There is no API route or worker message capable of converting a language model response into a signal phase command. Instead, the copilot serves four bounded operator workflows:

- **`POST /api/copilot/diagnose`** — Structured root-cause analysis (`BLOCKED_LANE`, `CAPACITY_DROP`, `DEMAND_SURGE`, `SIGNAL_FAULT`, `BUS_BUNCHING`, `EMS_OBSTRUCTED`, `NORMAL_VARIATION`) with spillback risk and bounded `ADJUST_PARAMS` proposals.
- **`POST /api/copilot/explain`** — Plain-English narrative explaining why the controller switched or held a phase from a decision log.
- **`POST /api/copilot/chat`** — Grounded operator Q&A equipped with **5 read-only snapshot tools** (`getLaneMetrics`, `getSignalHistory`, `getEvpTimeline`, `getScenarioResults`, `getAnomalies`) and explicit command-override refusal.
- **`POST /api/copilot/advisory`** — Public dispatch & Variable Message Sign (VMS) text strictly validated to `[A-Z0-9 .,:!/-]{0,24}` per line.

### Resilience Chain & Hallucination Gate (`verifySemanticNumbers`)

```
  Operator Request ──► [ Response Cache (TTL) & Daily Budget Guard (AI_DAILY_CAP) ]
                                 │
          ┌──────────────────────┼──────────────────────┐
          ▼                      ▼                      ▼
   [1. Meta Muse Spark]   [2. Workers AI Llama]  [3. Deterministic Template]
    muse-spark-1.3         llama-3.1-8b-instruct  Zero-key, zero-latency fallback
    Circuit Breaker (3×)   Edge AI Binding        Always succeeds
          │                      │
          └──────────┬───────────┘
                     ▼
        [ Zod DiagnosisV1Schema + verifySemanticNumbers(diagnosis, rawInput) ]
                     │
           ┌─────────┴─────────┐
         PASS                FAIL (Ungrounded / hallucinated metric)
           │                   │
           ▼                   ▼
   [ Return Advisory ]  [ Discard & Fall Back to Next Rung / Template ]
```

[`verifySemanticNumbers`](packages/edge/src/copilot/schemas.ts#L46-L73) parses every numeric token inside `evidence[]` and verifies it exists in the raw serialized telemetry input (within `±0.6` rounding tolerance). If a model invents a queue length or wait time not present in sensor data, the response is rejected before reaching the operator.

---

## Big Data Pipeline & Operational Persistence (Kafka, PySpark, Parquet & MongoDB)

UrbanFlow separates **hot operational state** from **columnar analytical history** and provides a **zero-Docker Lite mode** for local evaluation:

1. **High-Velocity Streaming Ingestion (`pipeline/`)**:
   - **Kafka (KRaft mode, `apache/kafka:3.8.0`)** hosts six frozen topics (`lane-telemetry`, `signal-state`, `lane-metrics`, `anomalies`, `emergency-events`, `dlq`) without ZooKeeper.
   - **PySpark 3.5.2 Structured Streaming** ([`urbanflow_stream.py`](pipeline/spark/urbanflow_stream.py)) validates finite telemetry, computes **10-second sliding lane health windows** (vehicle count, weighted delay, max queue, speed, pressure index), runs **EWMA + Z-score + blockage anomaly detection**, and writes **Snappy-compressed Parquet** partitioned by `batch=<id>` for idempotent checkpoint restarts.
   - **Zero-Docker Lite Mode** ([`pipeline/lite/urbanflow_lite.ts`](pipeline/lite/urbanflow_lite.ts)) implements the exact same 10 s windowing, EWMA, and anomaly rules directly in Node/TypeScript with no JVM required.
2. **Operational NoSQL Serving Store (`@urbanflow/db` — MongoDB)**:
   - Built on MongoDB's WiredTiger engine via [`MongoManager`](db/src/client.ts) and [`SimulationRepository`](db/src/repository.ts) (consolidated in [ADR-0021](docs/adr/0021-shared-db-package.md)).
   - Uses deterministic compound keys (`_id = run_id | lane | window_start_ms`) for idempotent upserts across `runs`, `lane_telemetry`, `evp_events`, `signal_states`, and `anomalies`.
   - **Graceful Resilience:** If `mongod` is offline or unconfigured, `MongoManager` transparently buffers writes in memory (`fallback_mode`) so the control loop never stalls.

---

## Empirical Benchmark Results (Honest Statistical Ledger)

All benchmark numbers below are generated by `pnpm bench` from [`packages/bench/out/results.json`](packages/bench/out/results.json) and [`packages/bench/out/ems-sweep.json`](packages/bench/out/ems-sweep.json) and automatically drift-checked on every run by [`scripts/docs-check.mjs`](scripts/docs-check.mjs).

### 1. Paired-Seed Scenario Benchmark (`personDelayS`)

- **Method:** 5 held-out seeds (`1001–1005`, never used for parameter tuning), `600 s` simulated per run (`dt = 0.1 s`), paired Fixed-Time vs. Adaptive on identical arrivals, 95% seeded percentile bootstrap CI over per-seed relative differences (`relPct`). Positive `Δ` / `relPct` means Adaptive produced less person-delay.

| Scenario | Fixed | Adaptive | Δ | 95 % CI | CI excludes 0 |
|---|---|---|---|---|---|
| Balanced Parity | 98.50 s | 79.38 s | +18.9 % | [−1.5, +39.2] | no |
| Balanced High Traffic | 128.60 s | 117.05 s | +9.0 % | [+0.4, +17.7] | **yes** |
| Near Saturation | 141.13 s | 145.55 s | −4.8 % | [−19.9, +8.8] | no |
| Light Night Traffic | 59.14 s | 40.07 s | +24.8 % | [+4.2, +48.9] | **yes** |
| North–South Heavy Tide | 106.70 s | 80.28 s | +24.8 % | [+18.0, +31.6] | **yes** |
| Stadium Surge Dump | 86.69 s | 92.70 s | −12.3 % | [−36.7, +7.2] | no |
| Mixed Uneven | 101.24 s | 91.21 s | +9.0 % | [−2.3, +20.3] | no |
| Blocked Lane Incident | 107.43 s | 84.10 s | +20.7 % | [+2.0, +39.3] | **yes** |

> [!NOTE]
> **What the data supports:** On this held-out seed set, Adaptive is never statistically worse than Fixed-Time and is significantly better in **4 of 8 scenarios** (`Balanced High Traffic`, `Light Night Traffic`, `North–South Heavy Tide`, `Blocked Lane Incident`). In `Near Saturation` and `Stadium Surge Dump`, point estimates favor Fixed-Time while intervals span zero. Safety Kernel conflicts: **0** across every run; vehicle conservation (`arrivals = exited + inSystem + denied`): **true** in every run. See [docs/validation/RESULTS.md](docs/validation/RESULTS.md) for full details.

### 2. Throughput & Approach Denial Comparison

`personDelayS` only measures vehicles that completed transit; under heavy demand, turning vehicles away at the entry boundary artificially lowers delay. UrbanFlow therefore reports raw throughput and entry-denial rates side by side:

| Scenario | Throughput Fixed → Adaptive (veh/h) | Exited Fixed → Adaptive | Denied Fixed → Adaptive |
|---|---:|---:|---:|
| Balanced Parity | 1,028 → **1,753** | 857 → **1,461** | 11.64 % → **0.05 %** |
| Balanced High Traffic | 1,105 → **2,008** | 921 → **1,673** | 30.80 % → **12.30 %** |
| Near Saturation | 1,268 → **2,233** | 1,057 → **1,861** | 43.94 % → **29.43 %** |
| Light Night Traffic | 666 → **877** | 555 → **731** | 0.00 % → **0.00 %** |
| North–South Heavy Tide | 1,157 → **1,661** | 964 → **1,384** | 19.55 % → **4.74 %** |
| Stadium Surge Dump | 896 → **1,672** | 747 → **1,393** | 39.47 % → **23.57 %** |
| Mixed Uneven | 998 → **1,626** | 832 → **1,355** | 21.45 % → **7.81 %** |
| Blocked Lane Incident | 1,032 → **1,794** | 860 → **1,495** | 14.66 % → **0.77 %** |

Adaptive discharged more vehicles in **8 of 8 scenarios** and denied fewer entries in **6 of 8** (the remaining 2 had `0.00 %` denial under both controllers).

### 3. Emergency Vehicle Preemption (EVP) Detection-Distance Sweep

Measured across seeds `42–46` (`60 s` warm-up + `180 s` measurement window; [`packages/bench/out/ems-sweep.json`](packages/bench/out/ems-sweep.json)):

| Detection distance | Approach | Fixed EMS delay | Adaptive EMS delay | Paired Δ (fixed − adaptive) | 95 % CI | Plan status |
|---|---|---|---|---|---|---|
| 150 m | 300 m | 13.90 s | 13.43 s | +0.47 s | [−13.96, +20.60] | **TIGHT — 5/5 runs (9.5 s shortfall)** |
| 300 m | 360 m | 42.57 s | 56.67 s | −14.10 s | [−44.52, +25.64] | OK — 5/5 runs |
| 500 m | 560 m | 76.18 s | 76.18 s | 0.00 s | [−6.20, +10.10] | OK — 5/5 runs |

> **Honest Interpretation:** This sweep precisely identifies the **`19.5 s` physical lead-time boundary** (`3.5 s yellow + 2.0 s all-red + 8.0 s preclearance + 6.0 s queue flush`). At `150 m` (`10.0 s` ETA at `15 m/s`), the Safety Kernel refuses to shorten yellow/all-red clearance (Invariants `I2`/`I5`) and logs a `TIGHT` plan with a `9.5 s` shortfall. All three paired EMS delay intervals span zero because the binding constraint in saturated queues is the physical queue ahead of the ambulance, not the signal phase alone.

---

## Deep Usage Guide: Running Every Subsystem

### Prerequisites

- **Node.js** `^20.18.0` or `^24.0.0` ([`.nvmrc`](.nvmrc)) & **pnpm** `^9.0.0`
- **Optional:** **MongoDB** on `127.0.0.1:27017` (edge degrades cleanly to in-memory fallback if absent)
- **Optional:** **Docker + Python 3.11+** (only needed for the Kafka + PySpark streaming cluster; the TS Lite pipeline and Vitest suites need no Docker)
- **Optional:** **`META_API_KEY`** in `.env` (copes gracefully via deterministic template fallback when absent)

### 1. Boot the Interactive Control Room & Edge Gateway

```bash
# Install workspace dependencies
pnpm install

# Copy environment contract (all variables optional; safe local defaults included)
cp .env.example .env

# Terminal 1: Launch Vite web dashboard (http://localhost:5173/)
pnpm dev:web

# Terminal 2: Launch Edge Gateway with .env variables (http://localhost:8787/)
pnpm dev:edge
```

Once running, explore:
- **`http://localhost:5173/`** — Live Fixed vs. Adaptive Digital Twin Control Room
- **`http://localhost:5173/?judge=1`** — Auto-starting 90-second Guided Tour
- **`http://localhost:5173/architecture.html`** · **`/structure.html`** · **`/components.html`** · **`/workflows.html`** · **`/presentation.html`** · **`/system.html`** — Interactive system explorer & evaluation views
- **`http://localhost:8787/api/health`** & **`http://localhost:8787/api/db/status`** — Gateway liveness, AI cost ledger, and MongoDB connection status

### 2. Run the Full Engineering Verification Chain

```bash
# Master verification gate: typecheck + unit/property tests + docs:check + build + meta tags + 7 fitness gates
pnpm verify

# Run the gated benchmark regression suite (8 tests)
pnpm test:regression

# Run individual security, safety, and protocol test suites
npx vitest run packages/core/test/core.test.ts packages/core/test/system_design.test.ts
npx vitest run packages/edge/test/edge.test.ts packages/edge/test/copilot.test.ts

# Run the 7 automated architectural fitness gates individually
# (purity, deps, cycles, single-writer, 350 KiB gz JS budget, secrets, static headers)
node scripts/fitness.mjs
```

### 3. Benchmark Reproduction & Debug-Bundle Forensics

```bash
# Regenerate paired-seed scenario benchmarks + EVP distance sweep (results.json & ems-sweep.json)
pnpm bench

# Verify a deterministic replay or exported debug bundle hash from CLI
pnpm repro
pnpm repro path/to/debug-bundle.json

# Verify README.md and RESULTS.md match generated JSON artefacts (Rule 00)
pnpm docs:check

# Generate and drift-check machine-readable JSON Schemas from Zod contracts
pnpm build && pnpm api:gen && pnpm api:check
```

### 4. AI Copilot Evaluation Harness (`evals/`)

Test the copilot against **30 fault-injected, labelled traffic incidents** across three baselines (`heuristic`, `llama-fallback`, `muse-spark`):

```bash
# Build workspace dists first
pnpm build

# Generate / regenerate the 30-incident benchmark fixture dataset
pnpm eval:gen

# Run deterministic key-free replay evaluation against evals/floor.json
pnpm eval:replay

# (Optional, requires META_API_KEY) Record live Muse Spark responses on 5 smoke incidents
pnpm eval:live
```

### 5. MongoDB Operational Store & Big Data Streaming (`db/` & `pipeline/`)

```bash
# Seed local MongoDB with idempotent indexes & sample run data
pnpm --filter @urbanflow/db seed

# Run the zero-Docker TypeScript Lite streaming aggregator
npx tsx pipeline/lite/urbanflow_lite.ts

# Run Python pipeline unit & golden fixture tests (no Docker/JVM required)
cd pipeline && python -m pytest

# (With Docker) Launch Kafka (KRaft) + PySpark Structured Streaming -> Parquet lake
cd pipeline && make up && make demo
```

### 6. Deployment (Cloudflare Workers + Pages or Vercel)

- **Edge Gateway (Cloudflare Workers + SQLite Durable Object):**
  ```bash
  cd packages/edge
  wrangler secret put META_API_KEY
  wrangler secret put EVP_HMAC_SECRET
  wrangler deploy
  ```
- **Web Dashboard (Cloudflare Pages or Vercel):**
  - Cloudflare Pages: `pnpm --filter @urbanflow/web build` → `npx wrangler pages deploy packages/web/dist --project-name=urbanflow-ai`
  - Vercel (static SPA via [`vercel.json`](vercel.json)): `npx vercel --prod` (point `VITE_API_BASE` or `<meta name="urbanflow-api-base">` at your deployed Worker URL and update `ALLOWED_ORIGINS`)
  - Live smoke verification: `bash scripts/smoke-live.sh --url https://<deployment> --api`
  - Full instructions & incident runbooks: [`docs/runbooks/DEPLOY.md`](docs/runbooks/DEPLOY.md)

---

## Repository Map & Documentation Index

```text
urbanflow-traffic-intelligence/
├── packages/
│   ├── core/                    # Pure deterministic TS engine, IDM physics, Safety Kernel (I1–I6), EVP, pressure control, Zod contracts
│   ├── edge/                    # Cloudflare Worker gateway, HMAC-SHA256 auth, SQLite Durable Object, Meta AI Copilot & provenance gate
│   ├── web/                     # Framework-light 7-page Vite dashboard, Canvas 2D renderer, Web Worker transferable pool, Judge Tour
│   └── bench/                   # Paired-seed benchmark runner, bootstrap CI stats, EVP sweep, CLI debug-bundle repro
├── db/                          # @urbanflow/db shared MongoDB persistence layer, idempotent repository & memory fallback
├── pipeline/                    # Kafka (KRaft) + PySpark Structured Streaming -> Parquet lake, SQL analytics & TS Lite runner
├── evals/                       # 30-incident AI copilot evaluation harness (replay, live smoke, regression floor)
├── scripts/                     # Architectural fitness gates (fitness.mjs), docs-check.mjs, api schema gen, smoke-live.sh
└── docs/                        # Comprehensive engineering documentation
    ├── design/                  # ARCHITECTURE.md, API.md, DATA_DICTIONARY.md, DISTRIBUTED_AND_SECURITY_GUIDE.md
    ├── validation/              # SAFETY_CASE.md, RESULTS.md, TEST_REPORT.md, LIMITATIONS.md, ACCESSIBILITY.md, AUDIT_LOG.md
    ├── adr/                     # 21 Architecture Decision Records (ADR-0001 through ADR-0021)
    ├── runbooks/                # DEPLOY.md + 7 operational incident runbooks (01–07)
    ├── presentation/            # 13-slide Big Data deck (.md, .pptx, generate_pptx.py)
    ├── muse-prompts/            # Versioned Muse Spark / Meta AI system prompts (01–06)
    ├── assets/                  # architecture.png, junction.png
    └── specs/instruction/       # Full modular engineering specification pack (Modules 01–64)
```

### Curated Documentation Entry Points

| Document | Audience & Focus |
| :--- | :--- |
| [**docs/README.md**](docs/README.md) | Master documentation index organized by design, validation, ADRs, and runbooks |
| [**docs/design/ARCHITECTURE.md**](docs/design/ARCHITECTURE.md) | Component boundaries, dependency law, determinism rules, and pinned tool versions |
| [**docs/design/API.md**](docs/design/API.md) | Full HTTP & WebSocket (`/ws/:room`) specification, error envelopes, and size caps |
| [**docs/design/DISTRIBUTED_AND_SECURITY_GUIDE.md**](docs/design/DISTRIBUTED_AND_SECURITY_GUIDE.md) | Line-by-line code guide to Web Workers, Durable Objects, HMAC auth, and Safety Kernel |
| [**docs/validation/SAFETY_CASE.md**](docs/validation/SAFETY_CASE.md) | Formal invariants `I1–I6`, watchdog timing, and explicit gaps in the safety argument |
| [**docs/validation/TEST_REPORT.md**](docs/validation/TEST_REPORT.md) | Master QA matrix (42 rows graded `PASS` / `PARTIAL` / `NOT RUN` against real test evidence) |
| [**docs/validation/LIMITATIONS.md**](docs/validation/LIMITATIONS.md) | 37 transparent engineering disclosures, spec deviations, and unverified surfaces |
| [**docs/presentation/BIGDATA_PRESENTATION.md**](docs/presentation/BIGDATA_PRESENTATION.md) | Complete 13-slide technical narrative & speaker notes ([`.pptx`](docs/presentation/UrbanFlow_BigData_Presentation.pptx)) |
| [**CHANGELOG.md**](CHANGELOG.md) & [**SECURITY.md**](SECURITY.md) | Chronological change history and vulnerability disclosure policy |

---

## Known Boundaries, Governance & Licence

In accordance with **Rule 00 (Empirical Honesty)**, UrbanFlow AI documents what is **not** verified alongside what passes (see [`docs/validation/LIMITATIONS.md`](docs/validation/LIMITATIONS.md) and [`docs/validation/TEST_REPORT.md`](docs/validation/TEST_REPORT.md)):

- **Simulation Boundary:** Models a single 4-way, 8-lane right-hand-traffic intersection; multi-junction arterial coordination, pedestrian phases, and hardware CMU/MMU cabinets are out of scope.
- **Pipeline Integration Scope:** The PySpark/Kafka streaming job (`51` Python unit/golden tests) and Docker Compose stack are verified at the pure-logic/schema level; live Kafka-to-Spark integration requires a local Docker daemon (`make test-integration` intentionally exits non-zero when no producer exists).
- **Pre-Submission Browser Gates:** Axe accessibility audits, Lighthouse frame-p95 sweeps, cross-browser Node-vs-Browser hash parity, and `gitleaks` history scans remain open manual gates listed in [`TEST_REPORT.md`](docs/validation/TEST_REPORT.md).

### Author & Community Links

- **Creator:** Meet Rabadiya
- **GitHub Repository:** [rabadiyameet073/urbanflow-traffic-intelligence](https://github.com/rabadiyameet073/urbanflow-traffic-intelligence)
- **LinkedIn Launch Post:** [Meta Global AI Hackathon Showcase](https://www.linkedin.com/posts/meet-rabadiya-073-rmdu_metaai-metaglobalaihackathon-artificialintelligence-ugcPost-7523954334313922560-b4JE/)
- **LinkedIn Featured Link:** [https://lnkd.in/p/dbr4g4Ek](https://lnkd.in/p/dbr4g4Ek)

### Licence

Released under the **MIT License** — see [LICENSE](LICENSE).
