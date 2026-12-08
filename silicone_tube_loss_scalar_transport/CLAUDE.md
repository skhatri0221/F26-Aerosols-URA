# CLAUDE.md: silicone tube RTD / front-smearing study

> **Repo copy, for context only.** This file is copied from the author's local project folder
> `~/projects/silicone_tube_loss_scalar_transport/`. The study folders named under
> "Where things are" exist only on that machine, not in this repo. In this repo, the
> write-up and the runnable zips are in `../docs/` (`docs/index.html`, `docs/downloads/`).

Claude Code reads this file automatically when a session starts in this folder.
It sums up what has been established so it doesn't need re-deriving. Each study
folder has its own README with the full numbers; read it before rerunning anything.

## Scope
- Only the D = 0 residence-time-distribution (RTD) and front-smearing work is current.
- All particle-diffusion studies (10–300 nm runs, Gormley-Kennedy comparisons, early
  tube-loss meshes) were deleted on 2026-12-07. Older READMEs may still name those
  folders.
- Do not start new simulations unless the user asks.

## Environment
- OpenFOAM 9 in WSL. Source `/opt/openfoam9/etc/bashrc` before any OpenFOAM command.
- Plots: gnuplot only (no matplotlib).
- Zipping: `python3 -m zipfile -c/-e` (there is no `zip`). Zip extraction may drop
  execute bits, so call scripts with `bash script.sh`.
- Solver: `CFD_code/scalarTransportFoamEffGeneric/` (same equation as the
  published charger model).

## Physics and definitions
- Laminar tube, D = 0. Analytical RTD: E = τ²/(2t³) for t ≥ τ/2, so the front is at
  τ/2 with peak height 4/τ. τ = πR²L/Q.
- Tubes (both 4.9 mm ID, 0.3 L/min, U = 0.2652 m/s):
  - 960 mm: τ = 3.620 s. Used for the first-order (Euler) work.
  - 300 mm: τ = 1.131445 s, τ/2 = 0.565722 s. Used for everything since 2026-11-24.
- Outlet metric: flow-weighted sum(phi·T)/sum(phi), not areaIntegrate.
- L1 = ∫|E − E_an| dt over 0–2 s, with gap-smoothed E (`smooth_E.sh`, a window of
  one radial arrival gap). TVx measures post-front wiggles. "Rise" and "peak" are
  the front timing errors.

## Ring model (C)
- `rtd_schemes.c` solves each radial ring as an independent 1-D advection problem
  with OpenFOAM's discretisation (ddt, limiter, nCorr).
- It matches OpenFOAM to 2.8e-5 in F, and runs in about 2 min instead of hours.
  Use it to predict a setup before any OpenFOAM run.

## Main conclusions
- Euler: smearing σ = √(dt·t); the div scheme is irrelevant. Smooth (no ring
  staircase) when Nr·√dt ≥ 1.7. Even dt 1e-5 only reaches L1 0.0068 (83 h in
  OpenFOAM).
- backward + vanLeer, 1 corrector: second order, but needs Nx and Nr ∝ 1/dt.
- backward + SuperBee, 0 correctors: the best cost/accuracy. Stability cliff at
  Co ≈ 0.27; post-front terracing drops steeply with Co.
- RECOMMENDED (OpenFOAM verified, 300 mm):
  - backward + Gauss SuperBee, nNonOrthogonalCorrectors 0
  - dt 5e-5, Co_max 0.085
  - 962 uniform axial × 1000 radial cells, pow-2 arrival-time grading
  - L1 0.0023, TVx 0.047, rise −1.2 ms, peak +3.4 ms
  - 40 min flow + 1.7 h scalar run on 6 cores
- pow-2 radial grading: t_k/τ = 0.5 + 1.312 (k/990)², at radius
  r = R√(1 − τ/(2t_k)), plus 10 uniform wall cells from r/R 0.851.
  This grading is for D = 0 only; it has no wall layer.
- Scaling to another tube D or L: keep Co_max = 2U·dt·Nx/L ≈ 0.085, dt/τ = 4.42e-5,
  Nx = 962, and Nr = 1000 with the same grading in t/τ. Re and entry length matter
  only for a solved flow; the Péclet number only if D > 0.
- Solved plug-inlet flow (instead of imposed Poiseuille) delays the front by 8.6 ms,
  giving L1 0.061 (a physical effect, 26× the numerical error).
- OpenFOAM run time ≈ 2.73e-9 · steps · cells^1.3 s on 6 cores.

## Where things are
- `RTD_findings_website/`: summary page (`index.html`, `img/`), plus
  `packages/*.zip`, runnable ring-model and OpenFOAM cases for the recommended setup.
- Published copy: https://skhatri0221.github.io/F26-Aerosols-URA/ (repo
  `~/projects/F26-Aerosols-URA`, folder `docs/`; push to `main` to update).
- Key studies (each has a README):
  - `OpenFOAM_SuperBee_noWiggle_Co0.085_dt5e-5_962x1000_4p9mm_300mm/`: the
    recommended-setup OpenFOAM run
  - `ring_model_SuperBee_no_oscillations_under_2h_4p9mm_300mm/`: how Co 0.085 was found
  - `ring_model_cheapest_setup_for_dt1e-5_accuracy_4p9mm_300mm/`: SuperBee dt 2.5e-5
  - `ring_model_2nd_order_schemes_4p9mm_300mm_dt5e-4/`: scheme screening
  - `ring_model_radial_grading_fewer_cells_backward_vanLeer_4p9mm_300mm/`: pow-2
    grading and gap-smoothed E
  - `scheme_comparison_best_Euler_vanLeer_SuperBee_4p9mm_300mm/`,
    `summary_plots_SuperBee_vs_vanLeer_4p9mm_300mm/`: comparison plots
  - `RTD_rampup_figures_0p3Lpm_4p9mm_960mm/`, `D0_RTD_dt_refinement_cyclic_inlet/`,
    `Nr_vs_dt_oscillation_relationship/`: the 960 mm Euler work
  - `OpenFOAM_solved_flow_plug_inlet_vs_Poiseuille_SuperBee_Co0.085_962x1000_4p9mm_300mm/`

## User preferences
- One clearly named folder per study (case, tube, scheme in the name), each with a
  README giving the question, the answer and the numbers.
- Give honest, quantified answers; say what was not tested.
