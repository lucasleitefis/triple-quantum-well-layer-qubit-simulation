# Layer-qubit simulations in a triple quantum well

**Base package:** 10 December 2026 · **numerical addenda:** 21–27 December 2026 · **documentation:** 27 December 2026  
**Authors:** L. B. O. Leite and R. N. Costa Filho  
**Historical repository name:** `trilayer-2deg-qubit-simulation`

This repository preserves the computational package prepared on 10 December 2026 and adds the diagnostic and reproduction scripts used in the subsequent checks from 21–27 December. The latest scientific framing of the paper is **a single electron in a triple quantum well**, with the logical qubit encoded in the outer layers. The older repository name is retained for source-lineage continuity.

> **Important scope note.** The ZIP inspected for this update does not contain a `manuscript/` directory, the REVTeX source, the paper PDF, or the final Supplemental Material. Earlier figure PDFs are retained under `paper_assets/figures/`, but they do not replace the updated manuscript. This is therefore a source-code and data archive — not a self-contained distribution of the current paper and not a package that should be described as fully rebuilding the final manuscript.

## Contents

- **10 December historical base:** solvers and reference data for the full 3×3 model, coherent dynamics, spatial propagation, tomography, harmonic confinement, figures, and the T1–T11 audit. The original 23 September 2026 ZIP is preserved in `archive/baseline_2026-09-23/`.
- **21–27 December additions:** six diagnostic/reproduction scripts listed in `docs/POST_REVIEW_ADDITIONS_2026-12-27.md` and summarized below.
- **Recent data:** reference results for the corrected full-3×3 Figure 8 purity and A4 temporal sensitivity under `data/post_review/`.
- **Documentation:** provenance, data catalog, SHA-256 manifests, reproduction maps, and audit reports.
- **Historical static figures:** PDFs under `paper_assets/figures/`. They belong to the earlier package and must be checked against the current manuscript before editorial use.

## Physical model

The layer states are \(|1\rangle, |2\rangle, |3\rangle\), and the logical states are \(|0\rangle\equiv|1\rangle\) and \(|1\rangle\equiv|3\rangle\). The central layer is detuned and mediates the effective coupling. In the perturbed propagation, the spatial potential acts on layer 1 and the full local Hamiltonian is retained:

\[
H_{\mathrm{layer}}(x)=\begin{pmatrix}
U_1+V(x)&\Delta_{12}&0\\
\Delta_{12}&U_2&\Delta_{23}\\
0&\Delta_{23}&U_3
\end{pmatrix},\qquad
V(x)=V_0\exp\!\left[-\frac{(x-x_0)^2}{2w^2}\right].
\]

A reference point used in several diagnostics is \(\Delta_{12}=\Delta_{23}=5\,\mathrm{meV}\), \(U_2=100\,\mathrm{meV}\), \(U_1=U_3=0\), \(\Delta_{13}=0\), and \(m^*=0.067m_e\), for which \(|J|=\Delta^2/U_2=0.25\,\mathrm{meV}\).

## Numerical additions after 21 December

| File | Purpose |
|---|---|
| `validation/post_review/temporal_gate_diagnostics/verificacao_tpi_exato.py` | Compares the nominal gate time with the exact spectral \(\pi\)-time while reusing the canonical coherent solver. The solver path is repository-relative. |
| `validation/post_review/temporal_gate_diagnostics/diagnostico_FX_ciclo_41fs.py` | Densely samples \(F_X(t)=P_3(t)\) around the approximately 41 fs fast cycle without redefining the canonical Hamiltonian or propagator. |
| `validation/post_review/eta_valley/A4_PhysicaE_eta_valley.py` | Standalone A4 implementation: full 3×3 Hamiltonian, exact 2D→1D factorization for the stated separable geometry, five cases, and local refinement of the \(\eta\) minimum. Includes `--self-test`. |
| `validation/post_review/eta_valley/a4_temporal_corrected_both_centers.py` | A4 temporal sensitivity for the five parameter sets using symmetric Strang propagation; calculates the one-cycle mean centered on nominal \(t_X\) and, as a check, the mean centered on the exact \(\pi\)-time. The output directory is configurable with `--outdir`. |
| `figures/fig08_corrected_full3x3/Figure8_full_3x3_purity_revtex_matched.py` | Recalculates the Figure 8 sweep using the complete 3×3 reduced layer density matrix and purity \(\mathrm{Tr}(\rho_{\mathrm{layer}}^2)\). The outer 2×2-block purity is retained only as a diagnostic. |
| `figures/fig08_corrected_full3x3/Figure8_plotter_revtex_matched.py` | Recreates the paper-matched PDF/PNG typography and geometry from the validated CSV; it does not rerun the dynamics. |

Supporting reports and reference data for these checks are stored under `data/post_review/` and `validation/post_review/`. File-level provenance is documented in `docs/POST_REVIEW_ADDITIONS_2026-12-27.md`.

### Interpretation limits

- The A4 scan supports the qualitative persistence of a valley in the five tested parameter sets; it does not establish a universal value of \(\eta_{\min}\) or, by itself, identify a unique microscopic mechanism.
- The A4 temporal mean is computed for the initial preparation \(|1\rangle\), with \(F_X(t)=P_3(t)\). It is not an average gate fidelity over all logical states. The report retains the average centered on nominal \(t_X\) as the primary A4 convention; the exact-\(\pi\)-centered mean is an additional check.
- The 2D→1D reduction used in the new scripts is exact only under the stated assumptions: an x-only potential, a separable initial packet, and identical kinetic terms in all three layers.
- The gate-time diagnostics use the homogeneous benchmark of the coherent solver. They must not be confused with a perturbed simulation or an average gate fidelity.

## Installation

Use Python 3.10 or newer. Install the declared dependencies with:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

`NumPy` is required. `SciPy` accelerates some FFT operations; `Matplotlib` is required for plots; `pandas` is used by the standalone Figure 8 renderer. The RevTeX-matched Figure 8 renderer sets `text.usetex=True` and therefore also requires a working LaTeX installation with `amsmath` and Computer Modern fonts.

## Quick tests and reproduction

Run the following commands from the repository root:

```bash
# Internal test of the optimized A4 propagator
python validation/post_review/eta_valley/A4_PhysicaE_eta_valley.py --self-test

# Nominal versus exact spectral gate-time check
python validation/post_review/temporal_gate_diagnostics/verificacao_tpi_exato.py

# Dense sampling around the fast (~41 fs) cycle
python validation/post_review/temporal_gate_diagnostics/diagnostico_FX_ciclo_41fs.py \
  --points 4001 --output-dir reproduction_output/FX_cycle_41fs

# Reduced Figure 8 software test (not publication data)
python figures/fig08_corrected_full3x3/Figure8_full_3x3_purity_revtex_matched.py \
  --quick --outdir reproduction_output/fig08_quick
```

The full A4 and Figure 8 reproductions are more computationally demanding. Use separate output directories to preserve the included reference data:

```bash
python validation/post_review/eta_valley/A4_PhysicaE_eta_valley.py \
  --out reproduction_output/A4_eta_valley

python validation/post_review/eta_valley/a4_temporal_corrected_both_centers.py \
  --outdir reproduction_output/A4_temporal

python figures/fig08_corrected_full3x3/Figure8_full_3x3_purity_revtex_matched.py \
  --outdir reproduction_output/fig08_full3x3
```

To rebuild only the paper-matched figure from an existing CSV:

```bash
python figures/fig08_corrected_full3x3/Figure8_plotter_revtex_matched.py \
  --csv reproduction_output/fig08_full3x3/figure8_eta_sweep_full_3x3.csv \
  --outdir reproduction_output/fig08_plot
```

See `docs/REPRODUCTION_WORKFLOWS.md` and the maps under `docs/` for the historical 10 December workflows. Instructions requiring `manuscript/` cannot be run with this ZIP because that directory is not present.

## Not included

- The REVTeX source and PDF of the paper updated after Referee Report V3.
- The source and PDF of the final Supplemental Material.
- A new standalone script to reconstruct Tables S1/S2 of the final Supplemental Material. The box-size/boundary diagnostics retained there belong to the project's earlier computational history.
- Phase 2 exploratory calculations (two-dimensional asymmetry sweeps, \((d,q)\) maps, etc.) that were not incorporated into the current paper's claims.

`A4_eta_valley_reproduction_report.md` records the five-case reproduction made with the earlier A3 solver; it is kept as a results record and must not be presented as output generated by the newly included standalone script. The temporal-sensitivity report and CSV, by contrast, accompany the corrected symmetric-Strang implementation identified by their filenames.

## Citation, DOI, and license

`CITATION.cff` contains the package citation metadata. This ZIP does not assert a public DOI. No software license has been selected on behalf of both authors; see `LICENSE_STATUS.md` before redistribution or reuse. The absence of an explicit license does not constitute an open-source license.

## Package integrity

`MANIFEST_SHA256.csv` lists the included files and SHA-256 hashes; `DATA_CATALOG.csv` catalogs files under `data/`. After local changes, rebuild them with:

```bash
python tools/build_manifests.py
```

`tools/verify_release.py --code-data-only` checks the data, Python syntax, required post-review scripts, and SHA-256 hashes without requiring the manuscript. Running it without this option invokes the legacy full-release check, which requires `manuscript/` files absent from this ZIP and therefore will not pass for this partial archive.
