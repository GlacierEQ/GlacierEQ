# Casey Barton (@GlacierEQ)

**Independent Systems Engineer — Python & TypeScript Tools for Scientific Computing, AI Agent Runtime Safety, Retrieval Engines, and Fail-Closed Verification**

- **Canonical Portfolio & Evidence Atlas:** [casey-barton-glaciereq.vercel.app](https://casey-barton-glaciereq.vercel.app/)
- **Source-Pinned Portfolio Repository:** [`GlacierEQ/job-application`](https://github.com/GlacierEQ/job-application)

---

## What I Build

I design verifiable Python and TypeScript systems governed by real governing equations, strict type/lint/complexity gates, SHA-pinned CI, and fail-closed runtime boundaries rather than prompt-only conventions:

1. **Zero-Dependency Scientific & Numerical Engines** — orbital mechanics (Keplerian elements, Hohmann/bi-elliptic transfers, $J_2$ secular drift, Vallado Lambert BVP), adaptive RK45 & L-stable Rosenbrock(2,3) stiff ODE solvers, GRI-Mech 3.0 NASA-7 combustion thermodynamics, exact rational ionic/redox stoichiometry, and IAPWS-IF97 + IAPWS-2008/2011 thermal hydraulics.
2. **Fail-Closed Runtime Verification & Financial Risk Controls** — single-use HMAC-signed order approvals with nonce replay prevention, persistent fail-closed kill switches, institutional tail-risk analytics (Sharpe/Sortino/Calmar/VaR/CVaR), recursive secret quarantine, and authenticated receipt ledgers.
3. **Local-First Hybrid Retrieval & Agent Orchestration** — SQLite WAL vector + inverted BM25+ + weighted RRF + MMR diversity re-ranking + Personalized PageRank knowledge-graph memory, plus least-privilege MCP bridges and OIDC-isolated CI relays.

---

## Featured Repositories (Verified & Reproducible)

Each repository below states **what it does**, **what is demonstrated in-repo vs. deployment-dependent**, and **how to reproduce locally**. All flagship default branches enforce GitHub branch protection (`allow_force_pushes=false`, `allow_deletions=false`) and run SHA-pinned CI.

### 1. [`GlacierEQ/apex-runtime`](https://github.com/GlacierEQ/apex-runtime) — Scientific Computing & Sovereign Runtime (`MIT`)
- **What it does:** Zero-dependency Python 3.11+ scientific and runtime library (`mypy --strict`, McCabe $\le 15$ AST gate, 113 tests, 89%+ branch coverage) covering `brentq`, LU/Cholesky/QR linear algebra, Dormand-Prince RK45, Keplerian `rv2coe`/`coe2rv`, Hohmann/bi-elliptic/$J_2$/Vallado Lambert transfers, GRI-Mech 3.0 NASA-7 adiabatic flame temperature, exact rational redox stoichiometry, L-stable Rosenbrock(2,3) stiff chemical kinetics, bi-temporal SQLite memory, and an OWASP-hardened HTTP compute API.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/apex-runtime.git && cd apex-runtime
  uv sync --frozen && uv run pytest -q
  ```

### 2. [`GlacierEQ/xai-colossus-cooling-alpha`](https://github.com/GlacierEQ/xai-colossus-cooling-alpha) — IAPWS-IF97 & IAPWS-2008/2011 Thermal-Hydraulics Evaluator
- **What it does:** Deterministic liquid-cooling steady-state physics evaluator combining IAPWS-IF97 Region 1 pure liquid-water thermodynamics, IAPWS-2008 pressure-coupled dynamic viscosity, IAPWS-2011 water thermal conductivity, implicit Colebrook-White Darcy-Weisbach friction, Gnielinski internal-pipe Nusselt heat transfer, and $\varepsilon$-NTU counterflow heat-exchanger closure (83 tests + public truth gate).
- **Demonstrated vs. simulated:** Independent local thermodynamic and hydraulic model; performs zero hardware actuation and claims no external facility affiliation.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/xai-colossus-cooling-alpha.git && cd xai-colossus-cooling-alpha
  python3 -m pip install -e ".[physics]" pytest && pytest -q && python3 scripts/verify_public_core.py
  ```

### 3. [`GlacierEQ/apex-memory-sdk`](https://github.com/GlacierEQ/apex-memory-sdk) — Local Hybrid BM25+, Vector, MMR & Knowledge-Graph Memory SDK (`Apache-2.0`)
- **What it does:** Zero-dependency local SQLite WAL memory engine combining inverted-postings Okapi BM25 / BM25+, weighted multi-signal Reciprocal Rank Fusion, Maximal Marginal Relevance diversity re-ranking, Dijkstra weighted shortest path, Personalized PageRank graph retrieval, SHA-256 hash-verified episodic shards, and an MCP stdio/HTTP server.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/apex-memory-sdk.git && cd apex-memory-sdk
  python3 -m pip install -e ".[test]" && pytest -v
  ```

### 4. [`GlacierEQ/coinbase-trading-agent`](https://github.com/GlacierEQ/coinbase-trading-agent) — Fail-Closed Quantitative Risk & Execution Engine (`Aurum`)
- **What it does:** Event-driven paper/live trading framework with `Decimal` technical indicators, annualized Sharpe/Sortino/Calmar/VaR/CVaR analytics, fractional-Kelly & volatility-targeted sizing, empirical Pearson correlation risk limits, single-use nonce HMAC order approvals, and persistent fail-closed kill switches (210 tests).
- **Demonstrated vs. simulated:** Full deterministic paper backtesting, risk-gate, and live-safety invariant suites run locally; live exchange execution requires explicit `--confirm-real-money` and operator API credentials.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/coinbase-trading-agent.git && cd coinbase-trading-agent
  python3 -m pip install -e ".[dev]" && pytest -q
  ```

### 5. [`GlacierEQ/agentic-phd`](https://github.com/GlacierEQ/agentic-phd) — Pure-Python Mathematical & ML Foundations Curriculum
- **What it does:** Tested pure-Python implementations across concentration inequalities (Hoeffding/Chernoff/McDiarmid/Bernstein), information theory (KL/JSD/Blahut-Arimoto), Jacobi eigendecomposition & rank-deficient-safe SVD, BFGS/CG/Augmented Lagrangian optimization, DPLL SAT & mixed Nash, Bayes-Ball causal DAGs & 2SLS IV, analytical/empirical ReLU NTK & ridgeless double descent, CAVI Bayesian GMM, VC shattering & Rademacher bounds, and tabular MDP Value Iteration / Q-learning / TD($\lambda$) / PPO (43 tests + 4 executable labs, `mypy --strict`).
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/agentic-phd.git && cd agentic-phd
  python3 -m unittest discover -s tests -p 'test_*.py' -v
  ```

### 6. [`GlacierEQ/colossus-gateway`](https://github.com/GlacierEQ/colossus-gateway) & [`GlacierEQ/omh-intelligent-ops-harness`](https://github.com/GlacierEQ/omh-intelligent-ops-harness) — MCP Bridge & Epistemic Ops Harness
- **`colossus-gateway` (TypeScript):** Universal MCP bridge with 98 Vitest tests, `npm run audit:prod` **0 vulnerabilities**, and 3 SHA-pinned CI/truth workflows.
- **`omh-intelligent-ops-harness` (Python):** Locked `uv` operations harness with 21 real non-mocked receipt-tamper, symlink-defense, and CLI E2E security tests and SHA-pinned CI.

### 7. [`GlacierEQ/apex-control-plane`](https://github.com/GlacierEQ/apex-control-plane) & [`GlacierEQ/AKOS`](https://github.com/GlacierEQ/AKOS) — Orchestration & Provenance Governance
- **`apex-control-plane`:** Worker registry, read-only SQL contract enforcement, and session-verified receipt dispatch (1,077 passing Python tests).
- **`AKOS`:** Python + TypeScript governance kernel for recursive secret quarantine, contradiction detection, and verification gates (372 passing Python tests + TypeScript runtime suite).

---

## Repository Organization & Licensing

- **Original Work vs. Reference Forks:** Filter by **`Sources`** on the [Repositories tab](https://github.com/GlacierEQ?tab=repositories&type=source) to browse non-fork repositories directly. Battle-hardened open-source reference functions are transcribed with full license attribution in each repository's `THIRD_PARTY_NOTICES.md`.
- **Simulation & Non-Affiliation Boundary:** Company- or hardware-themed repositories are independent deterministic engineering models and architecture studies. None claim external vendor affiliation or proprietary facility access.
- **Licensing:** Reusable libraries explicitly carry **`MIT`** or **`Apache-2.0`** licenses in their root `LICENSE`; selected evaluation surfaces carry the **GlacierEQ Proprietary License v1.1** while preserving all upstream open-source notices.
