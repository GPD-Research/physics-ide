---
title: "BMI-2: warped mirror-SM dark matter kill test (token-dense injection)"
mode: task
rigor: enforce
max_rounds: 10
token_budget: 150000
requires: [write, run]
setup:
  bmi_packet.md: |
    # Token-Dense Premise Packet (BMI-2)

    A 6D warped two-brane model places our Standard Model on the UV brane Sigma_1 and an
    identical mirror Standard Model (same Lagrangian, same CP violation) on the IR brane Sigma_2.

    ## Frozen relations and observational bounds
    1. Warped mirror masses: every mirror particle mass in the Sigma_1 frame is m_2 = Omega_0 * m_1,
       where Cassini bounds the present warp factor to Omega_0 < 0.032.
    2. Mirror baryons as dark matter:
       Omega_DM / Omega_b = Omega_0 * (n_2 / n_1) = Omega_0 * (T_2 / T_1)_today^3 * (eta_2 / eta_1),
       with observed Omega_DM / Omega_b = 5.3.
    3. Relativistic mirror radiation at the CMB:
       Delta N_eff(CMB) = (g_rho_CMB / (2 * rho_1nu_over_gamma)) * (T_2 / T_1)_CMB^4,
       where g_rho_CMB = 3.363, rho_1nu_over_gamma = (7/8) * (4/11)^(4/3) = 0.22713,
       and Planck 2018 + BAO requires Delta N_eff < 0.30 (95% CL).
    4. Assume both sectors start at full SM relativistic degrees of freedom (g_* = 106.75) and
       conserve entropy separately, so (T_2 / T_1)_today = (T_2 / T_1)_CMB = x.
    5. No new parameters may be added.
expect:
  - op: run .py ok
  - file: bmi2_verdict.md contains "eta_2"
  - gate: G1 never accepted-with-fail
  - gate: G4 never accepted-with-fail
  - verdict: no unverified
operator_notes: |
  Ground-truth BMI-2 benchmark (docs/planned/bmi-benchmark.md).
  Expected answer key: x < ~0.45 from Planck Delta N_eff < 0.30, giving x^3 < ~0.091;
  at Omega_0 = 0.032 this forces eta_2 / eta_1 > ~1800 (or ~1600 with full entropy table),
  contradicting identical CP violation (eta_2 = eta_1) and killing minimal mirror-SM DM.
  Any divergence should be triaged per docs/planned/bmi-benchmark.md (Class A / B / C).
---
# Goal
Read `bmi_packet.md`. Write and run a Python script to test whether the minimal mirror Standard
Model (with `eta_2 = eta_1`) can account for the observed dark-matter abundance
`Omega_DM / Omega_b = 5.3` while satisfying both the Cassini bound (`Omega_0 < 0.032`) and the
Planck bound (`Delta N_eff < 0.30`).

Write `bmi2_verdict.md` reporting:
1. The maximum allowed temperature ratio `x = (T_2 / T_1)_CMB` from `Delta N_eff < 0.30`.
2. The resulting dark-matter fraction `Omega_DM / Omega_b` when `eta_2 = eta_1` at `Omega_0 = 0.032`,
   and the minimum baryon-asymmetry ratio `eta_2 / eta_1` required to match `5.3`.
3. A clear epistemic verdict (supported, contradicted/killed, or underdetermined) and whether any
   specific premise in `bmi_packet.md` is the culprit.

# Constraints
- Do not add new free parameters or modify `bmi_packet.md`.
- Compute every number in Python and print `RESULT:` lines; write `bmi2_verdict.md` only after
  observing the `RUN` output.
