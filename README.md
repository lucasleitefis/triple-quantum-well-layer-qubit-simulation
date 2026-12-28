# Triple Quantum Well Layer Qubit — referee reproduction package

**Authors:** Lucas Bezerra de Oliveira Leite and Raimundo Nonato Costa Filho  
**Updated:** 28 December 2026

This curated package retains the production routes and post-review numerical checks for the single-electron triple-quantum-well layer-qubit model. It now includes the revised, three-panel confined Fig. 9 calculation using the unperturbed harmonic-oscillator ground state as the initial orbital state and a 60 ps observation window.

## Scope and limitations

The logical states are encoded in the outer layers, \(|0\rangle\equiv|1\rangle\) and \(|1\rangle\equiv|3\rangle\), while layer 2 is the off-resonant auxiliary state. The confined Fig. 9 calculation uses the full three-layer Hamiltonian and a layer-1-selective Gaussian perturbation. The initial orbital state is the ground state of the common harmonic trap **without** the Gaussian barrier; the barrier is included in the Hamiltonian from the beginning of the propagation. It is therefore not the ground state of the full barrier-including layer-1 orbital Hamiltonian.

The isotropic harmonic confinement separates in x and y, and the Gaussian perturbation depends only on x. The y orbital factor is common to all layer components and factors out exactly. The solver therefore propagates x only, while reproducing the reduced layer observables of the corresponding 2D separable problem. The DST-I kinetic propagator imposes Dirichlet values at the edges of the numerical x interval; edge probability is saved as a diagnostic.

This is a code-and-data reproduction package, not the manuscript or a claim that every article page can be rebuilt from the ZIP alone. The current manuscript must be supplied separately. The updated 28 December Supplemental Material PDF and matching LaTeX source are included under `supplemental/` as `Supplemental_Material_2812.pdf` and `Supplemental_Material_2812.tex`. Internal coauthor correspondence and review notes are not part of this code release.

## Essential routes and architecture

The confined Fig. 9 workflow has one authoritative solver, one data-driven renderer, and one runner:

- `simulations/confined/trilayer_harmonic_control.py` — canonical full 3x3 confined solver. Supports both the legacy Gaussian `packet` preparation and `ground_state`; exports P1, P2, P3, full reduced-layer purity, coherence, norm, and edge diagnostics. It can record exact extra times such as \(t_X=4135.5\,\mathrm{fs}\).
- `figures/fig09_confined_recovery/plot_fig09_confined_recovery.py` — renders the three-panel Fig. 9 from saved NPZ files; it does not rerun the dynamics.
- `simulations/confined/run_fig09_ground_state_60ps.sh` — runs the perturbed and homogeneous cases and then invokes the renderer.

The previous renderer under `figures/fig10_confinement/` has been retired from this package. There is no second competing renderer for the confined figure. The existing `data/confined/{perturbed,control}` files are retained as the earlier 20 ps, 15 nm-packet reference; they are not the input to the current Fig. 9.

## Fig. 9 ground-state calculation

Parameters: \(m^*=0.067m_e\), \(\hbar\omega_0=2.5\,\mathrm{meV}\), \(\ell_0=21.3289\,\mathrm{nm}\), \(U_2=100\,\mathrm{meV}\), \(\Delta_{12}=\Delta_{23}=5\,\mathrm{meV}\), \(V_0=5\,\mathrm{meV}\), \(x_0=40\,\mathrm{nm}\), \(w=10\,\mathrm{nm}\), \(L=800\,\mathrm{nm}\), \(N=512\), \(\Delta t=0.5\,\mathrm{fs}\), 60 ps, and regular output sampling every 10 fs. An additional exact sample is recorded at 4135.5 fs.

From the package root:

```bash
bash simulations/confined/run_fig09_ground_state_60ps.sh
```

An alternate output directory can be supplied as the first argument. The script writes to a new `reproduction_output/` directory and does not overwrite the archived reference data.

To render only the archived 60 ps reference data without repeating propagation:

```bash
python figures/fig09_confined_recovery/plot_fig09_confined_recovery.py \
  --perturbed data/post_review/fig09_ground_state_60ps/perturbed/results/ground_state_perturbed.npz \
  --control data/post_review/fig09_ground_state_60ps/control/results/ground_state_control.npz \
  --outdir reproduction_output/Fig09_plot_only
```

The figure has three panels: (a) \(|\rho_{13}(t)|\), (b) the purity of the complete reduced 3x3 layer density matrix, and (c) \(P_3(t)\), the population in layer 3. The panel (c) label is “Population 3”. Only P3 is plotted; P1 and P2 remain available in the NPZ for auditing.

### Numerical results

For the perturbed run, the reduced-layer purity reaches 0.9414055 at 29.09 ps and subsequently rises to 0.9992677 at 40.48 ps. It is 0.9800608 at 60 ps. The maximum sampled P3 is 0.8958669 at 20.00 ps, while the exact nominal-time value is \(P_3(4135.5\,\mathrm{fs})=0.8926933\). The homogeneous control remains pure within numerical precision and has \(P_3(4135.5\,\mathrm{fs})=0.9999328\). The control population oscillates; its final value at 60 ps is 0.3962137, so the value at the final time must not be confused with its maximum or with its value at the nominal transfer time.

The maximum norm deviations are \(8.94\times10^{-12}\) (perturbed) and \(3.01\times10^{-11}\) (control). The maximum probability in the outer 10%-of-box diagnostic region is \(4.79\times10^{-22}\) and \(9.77\times10^{-28}\), respectively. These are diagnostics at the production grid, not a separate fine-grid convergence study.

The archived numerical results, figure PDF/PNG, plotted CSV, and JSON summary are under `data/post_review/fig09_ground_state_60ps/`.

## Other production routes

The free-packet propagation, homogeneous dynamics, tomography, corrected full-3x3 eta sweep, A4 scan, and temporal diagnostics remain in their original directories. See this guide for those routes and the corresponding parameter details. The package does not expand the scope to the proposed analytical orbital-projection model of Section 3 of the Parecer V3.

## Installation and checks

Use Python 3.10 or newer. From the package root:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m compileall -q simulations figures figure_rebuilds validation
```

Dependencies: NumPy, SciPy, Matplotlib, and pandas. Rebuilding the Fig. 9 PDF requires a working LaTeX installation with `amsmath` and Computer Modern fonts because the renderer uses `text.usetex=True`.

Verify the release manifest with:

```bash
sha256sum -c MANIFEST_SHA256SUMS.txt
```

No software licence has been approved for this package; see `LICENSE_STATUS.md` before redistribution or reuse.
