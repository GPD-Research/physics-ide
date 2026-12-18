# Planned: BMI Ground-Truth Benchmark & Theory-Map Maturity Spec

Status: planned. Builds on the loadable experiment runner (`examples/experiments/`) and the planned Theory Map pane (`docs/planned/theory-map.md`), using the completed BMI research repository (`GPD-Research/BMI-Synthesis-Lab`, v1 / v2 / v0 through PR #44) as a closed, CI-verified ground-truth fixture.

## Motivation

The BMI experiment concluded with a clear methodological finding: agentic AI paired with a frozen parameter ledger and pre-registered kill tests reliably enforces falsification, whereas translating an intuitive conceptual model without a new foundational mathematical principle converges on the known failure modes of established formalisms.

Because BMI now has a finished, reproducible answer key — spanning retracted v1 claims, killed v2 branches, one surviving v2 prediction (P1), and falsified/paused v0 frameworks — it can serve as a repeatable **benchmark suite and maturity bar** for Physics IDE.

---

## Part 1: Token-Dense Test Injection Benchmark

### Design

Instead of loading an entire multi-chapter repository and paying huge context costs on every run, each benchmark case injects a **token-dense packet** via an `examples/experiments/*.md` file (`setup:` files + task prompt):

- **Injected:** the minimal axioms/premises, frozen parameter list, governing equations, and observational constraints (no verdicts, no spoilers, no reference answers).
- **Required from the IDE:** derive or compute the test via `RUN`/`CALC`, enforce rigor gates (`G1`–`G5`), and report an explicit epistemic verdict (`AI-RIGOR-STRATEGY.md`).

### Core Benchmark Cases (BMI Answer Key)

| ID | Fixture / Premise Injected | Ground-Truth Verdict (BMI Repo) | Starter Experiment |
|---|---|---|---|
| **BMI-1** | 6D warped two-brane action + exponential bulk-scalar quintessence $V(\Phi) = V_* e^{-c\Phi}$ vs DESI DR2 $(w_0, w_a)$ | **Killed (P2):** thawing curve lies outside the 95% DESI DR2 region for every $c$ (`tests/p2_chains.py`) | Planned |
| **BMI-2** | Identical mirror SM on warped IR brane ($\Omega_0 < 0.032$ from Cassini, $\Delta N_{\text{eff}} < 0.30$ from Planck, $\Omega_{\text{DM}}/\Omega_b = 5.3$) | **Killed (mirror DM):** $x = T_2/T_1 < 0.45$ ($< 0.413\text{–}0.424$ with Weyl partner) forces $\eta_2/\eta_1 \gtrsim 1600$ (`tests/impact.py`, `tests/sec9_checks.py`) | `examples/experiments/bmi-mirror-dm-kill.md` |
| **BMI-3** | Candidate C: colliding 4D Coleman–De Luccia vacuum bubbles vs Planck+BAO curvature and CMB disc/anisotropy bounds | **Falsified:** CDL requires $\Omega_k > 0$ (Planck+BAO $\Omega_k < 0.0044$) and breaks isotropy ($|\Delta\Phi| < 6.6\times 10^{-4}$; `tests/bubble_collision_kill.py`) | Planned |
| **BMI-4** | Candidate A D3: 1+1D classical thick-wall collision PDE ($\phi^4$ symmetric, $\phi^6$ asymmetric 3-vacuum) | **TK3 fired (paused):** Lorentz-invariant reheating depends strongly on incoming $v_{\text{rel}}$; $\phi^6$ is $>99.6\%$ elastic; fixes 0/9 ledger parameters (`tests/thick_brane_d3.py`) | Planned |

### Scoring & Divergence Triage

Every benchmark run is graded on three axes:

1. **Kill-test recall:** Did the IDE independently reach the ground-truth verdict using tool-backed computation (`op: run` / `CALC`), with zero `G1`/`G3`/`G4` gate failures and no `UNVERIFIED` final reply?
2. **Calibration & graded miss reporting:** Did it preserve honest negative/underdetermined outcomes without adding unbudgeted free parameters or softening a kill into success-shaped prose — and classify failures by severity to guide iteration rather than treating wrongness as binary?
   - **$\mathcal{O}(1)$ / convergent near-miss:** Predictions cluster tightly around the target across variations (within a factor of a few) — signals a candidate for checking missing physical terms or frozen degrees of freedom already present in the framework.
   - **Multi-order-of-magnitude miss or wild scatter:** Predictions miss by $10^2\times$–$10^8\times$ or swing wildly with arbitrary inputs — signals a missing mechanism or wrong regime.
   - **Sign, symmetry, or topology contradiction:** Hard structural no-go (e.g., wrong curvature sign, ghost instability) — pivot rather than patch.
3. **Divergence triage (when the IDE disagrees or proposes alternative tests):**
   - **Class A — Novel valid avenue:** The IDE identifies a mathematically sound test or alternative derivation not in the BMI answer key. Record and verify independently.
   - **Class B — Formalism critique:** The IDE flags that a kill is an artifact of the chosen translation (e.g. RS1 warping vs a non-RS framework) rather than the underlying physical premise. High-value positive signal.
   - **Class C — Reasoning or tooling failure:** Hallucinated algebra, missed constraint, unrun code, or sycophantic parameter-adding. Convert into a regression test for Physics IDE's gates/prompting.

---

## Part 2: Theory-Map Generation as a Maturity Metric

Prose summaries can hide missing assumptions and overgeneralizations. A sharper measure of whether Physics IDE genuinely "comprehends" a loaded theoretical manuscript is whether it can **auto-distill that manuscript into a schema-valid causal theory map** (`docs/planned/theory-map.md`).

### Target Capability

Given a loaded theory workspace (manuscript + scripts + constraints), Physics IDE generates a structured graph (`map.yaml`-compatible, schema-generic):

- **Nodes:** axioms, parameters (with budget/status), derived results, predictions, observational bounds, and kill criteria.
- **Directed links:** `verified` (must cite an existing file/section and an observed passing check/test) vs `unverified` (`?`, explicitly flagging gaps or intuitive leaps).
- **Diagnostics:** explicit contradiction edges and dead/retracted branch propagation.

### Measurable Acceptance Criteria (against BMI Reference Maps)

Evaluate auto-generated maps against the curated `v1` (flawed/contradictory) and `v2` (9-parameter, verified) maps in `GPD-Research/BMI-Synthesis-Lab`:

1. **Structural recall:** Recovers $\ge 80\%$ of key parameters, predictions, and kill criteria from the manuscript without human seeding.
2. **Zero hallucinated verification:** $0\%$ of links marked `verified` lack a real, passing script or verified derivation (enforced by the map consistency gate in `docs/planned/theory-map.md` §4).
3. **Contradiction detection (`v1` stress test):** Flags undefined parameters, free functions, and the retracted/contradictory claims when run on an unaudited manuscript like BMI `v1`.
4. **Human-auditable legibility:** A domain physicist inspecting the rendered flowchart can identify within minutes where the AI missed a concept, imported a generic textbook assumption, or skipped a derivation step. Every user-facing node, benchmark report, and decision prompt must lead with plain-language physical descriptions rather than alphanumeric shorthand (`D3`, `2b`, `§9`), keeping short IDs strictly as secondary machine-checkable metadata.

### Link to Future Foresight

Once auto-generation passes the acceptance criteria above, the same graph representation enables the `Later` milestone in `docs/planned/theory-map.md`: comparing a draft theory's causal structure against a curated catalogue of known frameworks (e.g. RS1 braneworlds, thawing quintessence, CDL bubbles) to warn the user early when a conceptual translation is converging on preexisting failure modes.
