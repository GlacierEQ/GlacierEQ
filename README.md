# Casey Barton (@GlacierEQ)

**Independent Systems Engineer — Python & TypeScript Tools for AI Agents, Orchestration, and Fail-Closed Safety Verification**

- **Canonical Portfolio & Evidence Atlas:** [casey-barton-glaciereq.vercel.app](https://casey-barton-glaciereq.vercel.app/)
- **Source-Pinned Portfolio Repository:** [`GlacierEQ/job-application`](https://github.com/GlacierEQ/job-application)

---

## What I Build

I design software where agent actions, external tool calls, CI workflows, and evidentiary records are governed by deterministic, testable boundaries rather than prompt-only conventions:

1. **Runtime Verification & Provenance Boundaries** — keeping caller-supplied claims separate from authenticated receipts, quarantining secret-bearing inputs with redacted allowlisted envelopes, and failing closed when authority is absent.
2. **Least-Privilege Orchestration & CI Isolation** — separating unprivileged workload verification from OIDC/token minting and credentialed publication across multi-job workflows and worker queues.
3. **Deterministic Failure-Mode Simulations** — bounded, reproducible Python/TypeScript/Rust/Go harnesses modeling distributed systems, inference scheduling, and admission gates.

---

## Featured Repositories (Start Here)

Each repository below states **what it does**, **what is demonstrated in-repo vs. simulated/deployment-dependent**, and **how to reproduce a bounded check locally**.

### 1. [`GlacierEQ/AKOS`](https://github.com/GlacierEQ/AKOS) — Governance & Provenance Kernel
- **What it does:** Python verification surfaces and a Node.js 24 TypeScript runtime (`@glaciereq/akos-runtime`) enforcing recursive secret scanning, redacted quarantine envelopes, authenticated source/receipt verification before promotion, contradiction graph detection, and PostgreSQL schema invariants.
- **Demonstrated vs. simulated:** Demonstrates deterministic unit/HTTP verification, negative tests for forged verification assertions/invented pointers, and container builds in CI. External court/cloud source adapters are pluggable interfaces unless wired to a live backend.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/AKOS.git && cd AKOS
  npm ci --ignore-scripts && npm run ci
  python3 -m pip install -e ".[dev]" && pytest -q
  ```

### 2. [`GlacierEQ/apex-control-plane`](https://github.com/GlacierEQ/apex-control-plane) — Worker Registry & Read-Only Session Dispatch
- **What it does:** Python control-plane router and Supabase Edge Function workers coordinating bounded connector operations, session-verified read receipts, lexical read-only SQL contracts, and explicit internal worker authentication.
- **Demonstrated vs. simulated:** Demonstrates local Python control-plane dispatch, receipt hash verification, negative SQL mutation/function rejection, and worker authentication checks in automated tests. Live Supabase/GitHub edge execution depends on private project credentials not included in the public repo.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/apex-control-plane.git && cd apex-control-plane
  python3 -m pip install pytest && PYTHONPATH=src:. python3 -m pytest -q tests/
  ```

### 3. [`GlacierEQ/public-actions-runner-host`](https://github.com/GlacierEQ/public-actions-runner-host) — Credential-Separated GitHub Actions Relay
- **What it does:** GitHub-hosted (`ubuntu-latest`) CI and verification relay separating unprivileged workload execution from OIDC token exchange and post-execution credentialed publication, with SHA-pinned actions and digest-verified tool downloads.
- **Demonstrated vs. simulated:** Demonstrates job-boundary isolation, SHA-bound plan validation, bounded artifact guards, and Git Data API publication contracts under `pytest`. Live OIDC token exchange requires the private Keymaster broker endpoint.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/public-actions-runner-host.git && cd public-actions-runner-host
  python3 -m pip install pytest pyyaml && pytest -q
  ```

### 4. [`GlacierEQ/job-application`](https://github.com/GlacierEQ/job-application) — Source-Pinned Engineering Portfolio
- **What it does:** Static + edge-routed portfolio surface ([casey-barton-glaciereq.vercel.app](https://casey-barton-glaciereq.vercel.app/)) compiled from commit-pinned manifests (`portfolio-source.json`) with non-writing drift validators separating HTML generation from verification.
- **Demonstrated vs. simulated:** Demonstrates deterministic source-SHA projection, link/route contract verification, and explicit claim ceilings distinguishing repository-verified code from simulation studies. No affiliation with any referenced external company is claimed.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/job-application.git && cd job-application
  npm test
  ```

### 5. [`GlacierEQ/Genius-Verification`](https://github.com/GlacierEQ/Genius-Verification) — Verification Discipline (`MIT`)
- **What it does:** Open-source (`MIT`) verification engineering toolkit and challenge suite covering property-based testing, differential testing, state-machine invariants, and reproducible proof receipts.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/Genius-Verification.git && cd Genius-Verification
  python3 -m pip install -e ".[dev]" && pytest -q
  ```

### 6. [`GlacierEQ/Ai-Personalization_Kernel`](https://github.com/GlacierEQ/Ai-Personalization_Kernel) — Policy & Memory Adaptation (`Apache-2.0`)
- **What it does:** Open-source (`Apache-2.0`) personalization control plane modeling cross-session user preferences, retrieval grounding, policy adaptation, and regression gates.
- **Reproduce locally:**
  ```bash
  git clone https://github.com/GlacierEQ/Ai-Personalization_Kernel.git && cd Ai-Personalization_Kernel
  python3 -m pip install -e ".[dev]" && pytest -q
  ```

---

## Repository Organization & Licensing

- **Original Work vs. Forks:** This account retains upstream open-source forks alongside ~210 non-fork repositories for dependency auditing, reference comparison, and reproducible builds. Use the pinned repositories above or filter by **`Sources`** on the [Repositories tab](https://github.com/GlacierEQ?tab=repositories&type=source) to browse non-fork projects directly.
- **Simulation & Non-Affiliation Boundary:** Company- or hardware-themed repositories (e.g., KV-cache quantization, cluster circuit breakers, thermal/mesh arithmetic) are independent deterministic simulations and architecture studies. None claim vendor affiliation, proprietary access, or production deployment at external organizations.
- **Licensing:**
  - Open-source reusable libraries and benchmarks explicitly carry **`MIT`** or **`Apache-2.0`** licenses in their root `LICENSE` file.
  - Portfolio flagships and evaluation surfaces carry the **GlacierEQ Proprietary License v1.1** (source-available for technical inspection, hiring diligence, and local verification; commercial redistribution reserved) while preserving all upstream open-source notices where applicable.
