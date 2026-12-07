# OpenMX non-orthogonal PAO model (`openmx_pao`)

The `openmx_pao` model calculates the response directly from the Hamiltonian $`H(\mathbf{R})`$, the overlap $`S(\mathbf{R})`$ and the position matrix elements of an [OpenMX](https://www.openmx-square.org/) calculation, in OpenMX's basis of non-orthogonal pseudo-atomic orbitals (PAOs). No Wannierization is needed. All quantities (`cond`, `she`, `cisp`, `ohe`, `oree`, `spectrum`) and all formulas can be used.

OpenMX 3.9 and 4.0 are supported, with all spin treatments:
- without spin polarization;
- collinear spin polarization;
- non-collinear, with or without spin-orbit coupling.

## 1. OpenMX calculation

Add to the OpenMX input:

```
HS.fileout   on
```

OpenMX then writes `System.Name.scfout` at the end of the SCF. This file contains $`H`$, $`S`$, the position integrals, the Fermi level and a copy of the input file. Nothing else is needed. For the checks in section 4, `Band.dispersion on` (which writes the `.Band` file) is also useful.

## 2. Conversion

The converter needs Python 3 with numpy:

```
python3 python_scripts/openmx_scfout.py convert System.scfout -o System.pao.bin
```

The converter checks the data before writing the file and stops if a check fails:
- Hermiticity of $`H`$, $`S`$ and the position matrices;
- that the number of orbitals of each atom matches the basis;
- the smallest eigenvalue of $`S(\mathbf{k})`$.

It takes the basis of each species from the input file stored in the `.scfout`. You can override this with `--input System.dat` or `--basis Pt:s2p2d2f1`.

Then generate the model part of the linres input:

```
python3 python_scripts/openmx_scfout.py json System.pao.bin > model.json
```

This writes the `model` section, including `def_projections` with one projection per atom. Add a `calculation` section as for any other model.

## 3. Input

Example:

```
{
  "calculation": {
    "calc": "she",
    "nk": 100,
    "gammas": [0.01, 0.1],
    "fermi": 0.0,
    "formulas": [1, 2],
    "epsilon": 0.01
  },
  "model": {
    "model_type": "openmx_pao",
    "openmx_pao": {
      "pao_file": "Pt.pao.bin",
      "v_type": "full",
      "projection": "mulliken",
      "eig_method": "canonical"
    },
    "def_projections": [[1, 2, ..., 25, 26, 27, ..., 50]]
  }
}
```

The lattice vectors and atomic positions are read from the `.pao.bin` file. `model.lattice_vectors` is not needed. Energies (`fermi`, `gammas`, `omegas`) are in eV relative to the OpenMX Fermi level.

Keys in `model.openmx_pao`:

- **pao_file**: (Required) The file written by `openmx_scfout.py convert`.
- **v_type**: (Default `"full"`) How the velocity operator is calculated (see below).
    - `"full"`: Uses the position matrix elements calculated by OpenMX. This is the most accurate option. It corresponds to `f_type -1` of the Wannier model.
    - `"centres"`: Approximates the position matrix elements by the atomic positions. It corresponds to `f_type 2`.
    - `"dHdk"`: The velocity is computed from $`\partial H/\partial k`$ and $`\partial S/\partial k`$ only. It corresponds to `f_type 0`.
- **projection**: (Default `"mulliken"`) How the spin (and orbital moment) is projected on atoms when `calculation.projections` is used: `"mulliken"` or `"lowdin"`. In a non-orthogonal basis the projection on atoms is not unique, and the two give different results. The sum over all atoms is the same for both, and equal to the unprojected result.
- **eig_method**: (Default `"canonical"`) How the generalized eigenvalue problem $`HC = SCE`$ is solved.
    - `"canonical"`: Canonical orthogonalization, the same method as OpenMX uses, including OpenMX's treatment of nearly linearly dependent basis functions.
    - `"cholesky"`: Cholesky decomposition. This can be faster but may fail for an ill-conditioned overlap; it then falls back to the canonical method at that k-point.
- **s_cut**: (Default from the file, $`10^{-9}`$, as in OpenMX) Directions with an eigenvalue of $`S(\mathbf{k})`$ below this value are suppressed in the same way as OpenMX does.
- **fermi**: (Default from the file) The Fermi level in eV. All energies are relative to this value.

**def_projections** has the same meaning as for the other models. The orbital indices refer to the spinor basis. First come all orbitals with spin up, in OpenMX order, then all orbitals with spin down. Orbital $`i`$ and orbital $`i + n_{orb}`$ are therefore the two spin components of the same PAO. Each projection must contain both. The `json` command writes these lists for you.

## 4. Checks

```
python3 python_scripts/openmx_scfout.py info System.pao.bin
python3 python_scripts/openmx_scfout.py band System.pao.bin System.Band
python3 python_scripts/openmx_scfout.py moments System.pao.bin --nk 12 12 12 --temperature 300
python3 python_scripts/openmx_scfout.py eig System.pao.bin 0.0 0.0 0.5
```

- `info` prints the structure, basis, number of orbitals and lattice vectors, and the conditioning of the overlap.
- `band` compares the eigenvalues with the OpenMX `.Band` file at all its k-points. They should agree to about $`10^{-10}`$ eV.
- `moments` computes the Mulliken charges and spin moments of the atoms. Use the `scf.Kgrid` and `scf.ElectronicTemperature` of the OpenMX run. The results should agree with the Mulliken populations in the OpenMX `.out` file.
- `eig` prints the eigenvalues at one k-point (fractional coordinates).

The bands can also be calculated with linres itself (`"mode": "bands"`, see [Bands](https://github.com/zeleznyj/linres/wiki/Bands)).

At the end of a linres run, the model prints how many k-points had nearly linearly dependent basis functions, and the smallest overlap eigenvalue found.

## 5. Method

The basis functions are not orthogonal, so the Hamiltonian at each k-point is diagonalized as the generalized eigenvalue problem $`H(\mathbf{k})C = S(\mathbf{k})CE`$, with $`C^\dagger S C = 1`$.

All operators are defined by their matrix elements between basis functions, $`A_{ij}(\mathbf{k})`$. Their matrix elements between eigenstates are $`C^\dagger A C`$.

The velocity is

$$
\hbar v^a_{nm} = \left[C^\dagger\left(\partial_a H - \tfrac{1}{2}(E_n+E_m)\,\partial_a S\right)C\right]_{nm} + i(E_n-E_m)\left[C^\dagger \mathcal{X}^a C\right]_{nm},
$$

where $`\mathcal{X}^a`$ is the matrix of the position operator. Its form depends on `v_type`:
- `full`: computed from OpenMX's position integrals;
- `centres`: $`\tfrac{1}{2}(\tau_i+\tau_j)S_{ij}`$, where $`\tau`$ are the atomic positions;
- `dHdk`: zero.

The diagonal elements are always the band velocities $`\partial E_n/\hbar\partial k_a`$. For second-order formulas 22 and 23, the band curvature also includes the terms with $`\partial S/\partial k`$.

The spin operator is $`S\otimes\sigma`$ (as in the rest of the code, without the factor 1/2). The orbital moment (`ohe`, `oree`) is calculated in the atom-centred approximation, using the on-site matrices of $`L`$ for the real harmonics of OpenMX.

Products of operators, such as the spin current $`\{s, v\}/2`$, are calculated from the matrix elements between eigenstates. This is correct in a non-orthogonal basis; multiplying basis matrices directly would not be.

## 6. Notes and limitations

- **Projections:** in a non-orthogonal basis the projections on atoms (`calculation.projections` for `cisp`, `ohe`, `oree`) depend on the chosen convention (`projection`). The total (projection 0) does not.
- **Orbital moment:** it includes only the on-site, atom-centred part of $`L`$.
- **Position integrals:** OpenMX calculates them on its real-space grid. They are therefore slightly less accurate than $`H`$ and $`S`$ (relative error about $`10^{-5}`$). The converter symmetrizes them. This affects only `v_type: full`.
- **Basis size:** the PAO basis is usually larger than a Wannier basis (e.g. 2 × 25 spinor orbitals for Pt with s2p2d2f1, against 18 Wannier functions), so the calculation per k-point is slower. On the other hand, no Wannierization is needed, and the result does not depend on a choice of energy window or projections.
- **Validation:** for a closer comparison with OpenMX's optical conductivity (CDDF) and with the Wannier (CWF) model, see `docs/openmx/openmx_pao_validation.md` in the repository.

More technical documentation is in the repository:
- [docs/openmx/openmx_pao_model.md](https://github.com/zeleznyj/linres/blob/master/docs/openmx/openmx_pao_model.md): file format, conventions, implementation;
- [OPENMX.md](https://github.com/zeleznyj/linres/blob/master/OPENMX.md): comparison with the OpenMX Wannier (CWF) model `openmx`.
