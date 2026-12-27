# Triple Quantum Well Layer Qubit — 27 December 2026

**Referee reproduction package**  
**Authors:** Lucas Bezerra de Oliveira Leite and Raimundo Nonato Costa Filho  
**Release date:** 27 December 2026  
**ZIP filename:** `triple quantum well layer qubit 2026-12-27.zip`

This is a deliberately curated code-and-data package for checking the calculations associated with the triple-quantum-well layer-qubit study. It keeps the active production routes and the post-review numerical checks, while removing historical copies, intermediate scripts, debugging branches, and unrelated exploratory calculations.

## Scope and important limitation

The physical system is a single electron in a triple quantum well. The layer basis is \(|1\rangle, |2\rangle, |3\rangle\), and the logical qubit is encoded in the outer layers, \(|0\rangle\equiv|1\rangle\) and \(|1\rangle\equiv|3\rangle\). The package includes both the free-packet spatial calculation and the harmonically confined comparison.

**The current post-V3 manuscript and final Supplemental Material are not included in the supplied source archive.** Accordingly, this ZIP is a code/data reproduction package, not a self-contained copy of the paper and not a claim that every final manuscript table or page can be rebuilt from this ZIP alone. The manuscript and final Supplemental Material should accompany it as separate files when sent to referees.

## What was retained

There are **21 Python scripts** in this curated release.

| Scientific task | Essential source files | What a referee can check |
|---|---|---|
| Homogeneous coherent dynamics | `simulations/coherent/coherent_layer_qubit_dynamics.py`; `figures/fig02_coherent_dynamics/fig02_coherent_full3x3_vs_effective2x2.py` | Full 3×3 evolution, effective 2×2 comparison, and coherent reference figure. |
| Gate robustness and effective model | `figures/fig04_x_gate_detuning/fig04_x_gate_detuning_robustness.py`; `figures/fig04_effective_model/effective_model_validity_vs_U2_Delta.py` | Dependence on detuning and validity of the effective description. |
| Universal control sequence | `figures/fig06-07_universal_control/xz_control_sequence.py` | Z–X–Z control profiles and the generated control report. |
| Tomography | `simulations/tomography/solve_fig03_fig11_tomography.py`; `figures/fig03-11_tomography/render_fig03_fig11_tomography.py` | Homogeneous and perturbed tomography datasets and their visual reconstruction. |
| Free spatial wavepacket | `simulations/perturbation/a7_sweep_x0_10000nm.py`; `simulations/perturbation/export_individual_x0_runs.py`; `figure_rebuilds/render_fig08_coherence_from_a7_raw.py`; plotting helper `figures/fig09_coherence/coherence_phase_dispersion_reference.py` | Full 3×3 layer propagation, spatially induced dephasing/coherence, and the archived 10 μm reference trace. |
| Harmonic confinement | `simulations/confined/trilayer_harmonic_control.py`; `figures/fig10_confinement/plot_fig10_confined_recovery.py` | Perturbed and homogeneous confined runs, plus comparison of their reduced-layer coherence and purity. |
| Corrected full-3×3 eta sweep | `figures/fig08_corrected_full3x3/Figure8_full_3x3_purity_revtex_matched.py`; `figures/fig08_corrected_full3x3/Figure8_plotter_revtex_matched.py` | Complete reduced 3×3 density matrix and \(\mathrm{Tr}(\rho_{\rm layer}^2)\); the outer 2×2 block is diagnostic only. |
| Extended eta diagnostic | `figures/fig08_perturbation/eta_saturation_test.py` | Extended eta scan retained as a supplementary check. It is not a substitute for the corrected production calculation above. |
| Post-review A4 and timing checks | `validation/post_review/eta_valley/A4_PhysicaE_eta_valley.py`; `validation/post_review/eta_valley/a4_temporal_corrected_both_centers.py`; `validation/post_review/temporal_gate_diagnostics/verificacao_tpi_exato.py`; `validation/post_review/temporal_gate_diagnostics/diagnostico_FX_ciclo_41fs.py`; `validation/implementation_checks/eta4_effective_propagator_equivalence.py` | A4 eta-valley scan, temporal sensitivity, nominal versus exact spectral pi time, fast-cycle sampling, and analytic/spectral effective-propagator equivalence. |

The `data/` directory contains only reference inputs and compact outputs needed by the retained plotters or useful for direct numerical comparison. It is not a duplicate of the full development archive.

## Installation

Use Python 3.10 or newer. From this directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Dependencies: NumPy, SciPy, Matplotlib, and pandas. The RevTeX-matched Figure 8 renderer and the extended eta plotting routine use Matplotlib's `text.usetex=True`; those particular figure-generation commands also require a working LaTeX installation with `amsmath` and Computer Modern fonts.

## Quick integrity and software checks

Run from the package root:

```bash
python -m compileall -q simulations figures figure_rebuilds validation
python validation/post_review/eta_valley/A4_PhysicaE_eta_valley.py --self-test
python validation/post_review/temporal_gate_diagnostics/verificacao_tpi_exato.py
python figures/fig08_corrected_full3x3/Figure8_full_3x3_purity_revtex_matched.py \
  --quick --outdir reproduction_output/fig08_quick
```

The `--quick` Figure 8 run is only a software smoke test. It is not publication data and must not be used to replace the production CSV.

## Reproduction routes

All commands below are run from the package root. Use new output folders under `reproduction_output/` so that the archived reference data remain unchanged.

### 1. Homogeneous coherent dynamics

```bash
python simulations/coherent/coherent_layer_qubit_dynamics.py
python figures/fig02_coherent_dynamics/fig02_coherent_full3x3_vs_effective2x2.py \
  --data simulations/coherent/coherent_layer_qubit_dynamics_data.npz \
  --output-dir reproduction_output/fig02
```

### 2. Gate robustness, effective model, and universal control

```bash
python figures/fig04_x_gate_detuning/fig04_x_gate_detuning_robustness.py
python figures/fig04_effective_model/effective_model_validity_vs_U2_Delta.py
python figures/fig06-07_universal_control/xz_control_sequence.py
```

These scripts write their results into their respective source subdirectories. Keep those generated output folders separate from the distributed source tree when comparing multiple runs.

### 3. Tomography

```bash
python simulations/tomography/solve_fig03_fig11_tomography.py \
  --outdir reproduction_output/tomography_data
python figures/fig03-11_tomography/render_fig03_fig11_tomography.py \
  --fig3-input reproduction_output/tomography_data/fig03_unperturbed_tomography_3x3.npz \
  --fig11-input reproduction_output/tomography_data/fig11_10000nm_tomography.npz \
  --output-dir reproduction_output/tomography_figures
```

The archived inputs are also supplied in `data/tomography/`; the renderer defaults to those files when no input paths are provided.

### 4. Free spatial wavepacket and coherence

Production reference settings for the long-box calculation are \(V_0=5\) meV, \(x_0=40\) nm, \(w=10\) nm, \(\sigma=15\) nm, \(L_x=10\,000\) nm, \(N_x=3200\), \(\Delta t=0.5\) fs, and a 20 ps observation window:

```bash
python simulations/perturbation/a7_sweep_x0_10000nm.py \
  --x0-list 40 --v0 5 --width 10 --sigma 15 \
  --nx 3200 --lx 10000 --dt 0.5 --tmax-ps 20 \
  --outdir reproduction_output/a7_x0_40

python simulations/perturbation/export_individual_x0_runs.py \
  reproduction_output/a7_x0_40/a7_x0_sweep_data.npz \
  reproduction_output/a7_x0_40/individual
```

The renderer `figure_rebuilds/render_fig08_coherence_from_a7_raw.py` uses the archived 10 μm reference NPZ in `data/manuscript_figures/`. It validates the grid and stored RMSE before drawing. To render the new run instead, first place the exported `x0_40nm/a7_x0_raw.npz` at a separate copy of the renderer's expected input path or adapt the `RAW` path in a working copy; do not overwrite the archived reference input.

This 2D-to-1D reduction is exact only for the stated separable initial packet, x-only potential, and layer-independent separable kinetic operator. It is not claimed for arbitrary y-dependent or nonseparable setups.

### 5. Harmonic confinement

The following pair reproduces the stored perturbed/control comparison with identical trap and spatial parameters:

```bash
python simulations/confined/trilayer_harmonic_control.py \
  --hwo 2.5 --V0 5 --x0 40 --width 10 --L 800 --N 512 \
  --dt 0.5 --tmax 20 --stride 10 \
  --outdir reproduction_output/confined/perturbed --tag perturbed

python simulations/confined/trilayer_harmonic_control.py \
  --hwo 2.5 --V0 0 --x0 40 --width 10 --L 800 --N 512 \
  --dt 0.5 --tmax 20 --stride 10 \
  --outdir reproduction_output/confined/control --tag control

python figures/fig10_confinement/plot_fig10_confined_recovery.py \
  --perturbed reproduction_output/confined/perturbed/results/perturbed.npz \
  --control reproduction_output/confined/control/results/control.npz \
  --outdir reproduction_output/confined/figures
```

The distributed `data/confined/` NPZ files are reference runs and can be plotted directly without repeating propagation.

### 6. Corrected full-3×3 eta sweep

```bash
python figures/fig08_corrected_full3x3/Figure8_full_3x3_purity_revtex_matched.py \
  --outdir reproduction_output/fig08_full3x3
```

To recreate only the figure from the archived, corrected CSV:

```bash
python figures/fig08_corrected_full3x3/Figure8_plotter_revtex_matched.py \
  --csv data/post_review/figure8_full3x3/figure8_eta_sweep_full_3x3.csv \
  --outdir reproduction_output/fig08_from_reference
```

The reported purity is calculated from the complete reduced 3×3 layer density matrix. The unnormalized outer-layer 2×2 block is retained only as a diagnostic.

### 7. A4 eta valley and temporal sensitivity

```bash
python validation/post_review/eta_valley/A4_PhysicaE_eta_valley.py \
  --out reproduction_output/A4_eta_valley

python validation/post_review/eta_valley/a4_temporal_corrected_both_centers.py \
  --outdir reproduction_output/A4_temporal
```

The archived temporal summary and report are in `data/post_review/a4_temporal_sensitivity/`. The report's one-fast-cycle averages refer to the initial state \(|1\rangle\), with \(F_X(t)=P_3(t)\); they are not Haar-averaged or state-averaged gate fidelities. The A4 scan covers the five documented parameter cases and does not establish a universal value of the valley location.

### 8. Timing and effective-propagator checks

```bash
python validation/post_review/temporal_gate_diagnostics/verificacao_tpi_exato.py
python validation/post_review/temporal_gate_diagnostics/diagnostico_FX_ciclo_41fs.py \
  --points 4001 --output-dir reproduction_output/FX_cycle_41fs
python validation/implementation_checks/eta4_effective_propagator_equivalence.py \
  --outdir reproduction_output/implementation_validation_eta4
```

The temporal diagnostics use the homogeneous coherent benchmark; they are not perturbed spatial simulations. The analytic/spectral equivalence test uses the separable x-only setup stated in its source docstring.

## Deliberately excluded from this minimal release

The following were removed from the original development ZIP because they are not needed for the selected production routes: duplicate copies of active scripts; the September 2026 baseline and intermediate historical scripts; source snapshots and patch/diff files; exploratory echo/inversion branches; local-freezing and flux sweeps; debugging/implementation variants superseded by the selected solver; the older static figure PDFs; build artifacts; and intermediate raw audit checkpoints.

The extended eta-saturation script and its reference CSVs are retained as an optional diagnostic. The post-review corrected full-3×3 Figure 8 calculation remains the preferred production route for the main eta/purity result.

## Integrity, provenance, and reuse

`MANIFEST_SHA256SUMS.txt` contains SHA-256 hashes for all distributed files except the manifest itself. Verify from this directory with:

```bash
sha256sum -c MANIFEST_SHA256SUMS.txt
```

`PROVENANCE.md` describes the source archive and curation. `CITATION.cff` supplies citation metadata. No software license has been approved for this release; see `LICENSE_STATUS.md` before redistribution or reuse.
