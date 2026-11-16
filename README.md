# Ultra-compact twin stars with hybrid EoS from bosonic dark matter — data release

Data behind **I. A. Rather, S. L. Pitz and J. Schaffner-Bielich,
"Ultra-compact twin stars with hybrid equations of state from bosonic dark matter",
[arXiv:2609.03964](https://arxiv.org/abs/2609.03964)**, and behind the companion Letter
"Extreme Redshifts beyond the Causal Bound as a Signature of Dark Matter in Ultra-Compact
Hybrid Stars" (manuscript).

Compact stars with a strong first-order phase transition to quark matter and a second
fluid of self-interacting bosonic dark matter, solved with the two-fluid TOV equations.
Each run is a grid in the central pressures `(p^c_NM, p^c_DM)`: 80 x 30 points
(80 x 45 for `P10_E250_10__mb100_n40`). The number of rows can fall slightly below the
full grid, see the table below.

This release contains only the parameter combinations that appear in the two manuscripts.
An earlier version of the release held 53 combinations; the other 42 were removed and
remain in the git history.

## Layout

```
grids/      11 parameter combinations
  <combo>/two_fluid_full.dat    master table, 27 columns
  <combo>/z_metric_grid.npz     surface redshift, both definitions
COLUMNS.md  full column definitions
```

Combination names are `P<Pt>_E<deps>_<cs2>__mb<m_b>_n<n>`:

| field | meaning | values in this release |
|---|---|---|
| `Pt` | transition pressure, MeV/fm^3 | 10, 30, 100, 120 |
| `deps` | energy-density jump, MeV/fm^3 | 250, 400, 500, 600 |
| `cs2` | quark speed of sound squared | `10` = 1.0, `07` = 0.7 |
| `m_b` | boson mass, MeV | 100, 300, 1000 |
| `n` | self-interaction exponent | 4, 40 |

Everything in the manuscripts derives from `two_fluid_full.dat`. Mass-radius, tidal,
stability and redshift tables that appeared in the working tree are subsets of it and are
not duplicated here.

## Which combinations the manuscripts show

| combination | rows | Letter | long paper (current draft) |
|---|---|---|---|
| `P10_E250_10__mb300_n40` | 2397 | all figures | mass-radius, radial profiles, tidal deformability, compactness contour, redshift contour, redshift vs mass |
| `P30_E250_10__mb300_n40` | 2397 | | mass-radius, mass-gravitational-radius, compactness contour |
| `P100_E500_10__mb300_n40` | 2397 | | mass-radius |
| `P120_E600_10__mb300_n40` | 2397 | | mass-radius |
| `P120_E400_10__mb300_n40` | 2397 | | mass-gravitational-radius, tidal deformability |
| `P30_E250_10__mb1000_n4` | 2358 | | mass-radius |
| `P120_E400_10__mb1000_n4` | 2358 | | mass-radius, tidal deformability |
| `P10_E250_10__mb1000_n4` | 2358 | | tidal deformability |
| `P10_E250_10__mb300_n4` | 2385 | | redshift vs mass |
| `P30_E250_07__mb300_n40` | 2397 | | appendix, `c_QM^2 = 0.7` |
| `P10_E250_10__mb100_n40` | 3600 | | "ultimate twins" section |

## Equations of state

The underlying normal-matter and dark-matter EoS tables are **not** included in this
release; what is released are the two-fluid stellar models built from them.

**Dark matter** — self-interacting bosonic dark matter with a modified scalar potential,
the boson mass `m_b` and self-interaction exponent `n` being the free parameters. Defined in:

- S. L. Pitz and J. Schaffner-Bielich, *Generating ultracompact boson stars with modified
  scalar potentials*, Phys. Rev. D **108**, 103043 (2023),
  [arXiv:2308.01254](https://arxiv.org/abs/2308.01254),
  [doi:10.1103/PhysRevD.108.103043](https://doi.org/10.1103/PhysRevD.108.103043)
- S. L. Pitz and J. Schaffner-Bielich, *Generating ultracompact neutron stars with bosonic
  dark matter*, Phys. Rev. D **111**, 043050 (2025),
  [arXiv:2408.13157](https://arxiv.org/abs/2408.13157),
  [doi:10.1103/PhysRevD.111.043050](https://doi.org/10.1103/PhysRevD.111.043050)

building on the self-interacting boson star of M. Colpi, S. L. Shapiro and I. Wasserman,
Phys. Rev. Lett. **57**, 2485 (1986),
[doi:10.1103/PhysRevLett.57.2485](https://doi.org/10.1103/PhysRevLett.57.2485).

**Normal matter** — a piecewise polytrope matched to a constant-speed-of-sound quark phase
at the transition pressure `P_t` with an energy-density jump `deps`, following
A. Kurkela, E. S. Fraga, J. Schaffner-Bielich and A. Vuorinen, Astrophys. J. **789**, 127
(2014), [arXiv:1402.6618](https://arxiv.org/abs/1402.6618),
[doi:10.1088/0004-637X/789/2/127](https://doi.org/10.1088/0004-637X/789/2/127).

The EoS tables are available from the authors on request.

## Surface redshift — which column to use

Two definitions are provided, and they are **not** interchangeable.

**`z_met`** (column 27 of `two_fluid_full.dat`, and `z_met` in the `.npz`) — the
redshift of photons emitted at the normal-matter surface, as measured at infinity:

```
z_met = exp(-Phi(R_NM)) - 1,    Phi(R_grav) = (1/2) ln(1 - 2 M_tot / R_grav)
```

with `Phi` integrated inward from `R_grav` through the dark-matter distribution. This is
the definition used in the Letter and in the current draft of the long paper. **Use this
column.**

**`z_NM_surf`** (column 15, and `z_nm` in the `.npz`) — the vacuum formula

```
z_surf = [1 - 2 M(r <= R_NM) / R_NM]^(-1/2) - 1
```

counts only the mass enclosed by the normal-matter surface. It is valid only where the
exterior of `R_NM` is empty. These are the values plotted in the redshift figures of the
earlier release of this data (October 2026), and they are kept unchanged for comparison.

For a **dark-matter core** (`R_DM <= R_NM`) the exterior is empty, and the two agree to
machine precision (checked on all 11 grids of this release). For a **dark-matter halo**
(`R_DM > R_NM`) the region above the emitting surface is not vacuum, and only `z_met` is
the redshift a distant observer measures.

The difference is large. For `P10_E250_10__mb300_n40`, over stable configurations:

| class | `z_nm` | `z_met` |
|---|---|---|
| DM core | 0.002 – 0.808 | 0.002 – 0.808 |
| DM halo | 0.017 – 0.771 | 0.051 – 3.468 |

Column 27 was appended to the files of the earlier release from the corresponding
`z_metric_grid.npz`, which is aligned row-for-row with the table; columns 1–26 are
unchanged.

For very extended dark-matter halos (`m_b = 100 MeV`), `z_met` becomes very large: the
maximum over stable configurations of `P10_E250_10__mb100_n40` is 53. Treat such
configurations with care.

## Stability

Use `stable_jac` (column 25), the sign of the 2x2 particle-number Jacobian determinant.
The single-fluid turning point `dM/dp^c > 0` is not the stability boundary for two
gravitationally coupled fluids; `stable_hippert` (column 24, `dM/dN_B > 0`) is provided
for comparison.

Quoted for the earlier 53-combination release: the branch termination moves by up to
+0.31 M_sun (two-fluid more restrictive) and down to -0.45 M_sun (less restrictive) for
`m_b` = 300–1000 MeV. For `m_b` = 100 MeV, where the dark matter forms a very extended
halo, the spread is far larger and the two criteria are not comparable in any simple way.

## Loading

```python
import numpy as np

a = np.genfromtxt("grids/P10_E250_10__mb300_n40/two_fluid_full.dat", comments="#")
M, R_NM, f_DM, Lam = a[:, 5], a[:, 9], a[:, 11], a[:, 16]
stable = a[:, 24] > 0                      # two-fluid criterion
z_observable = a[:, 26]                    # z_met, column 27
```

## Citation

If you use this data, please cite the paper (see `CITATION.cff`).

## License

[CC BY 4.0](LICENSE).
