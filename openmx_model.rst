OpenMX model (closest Wannier functions)
=========================================

The ``openmx`` model reads the tight-binding Hamiltonian of the **closest Wannier functions (CWFs)** produced by
`OpenMX 4.0 <https://www.openmx-square.org/>`__ directly from the binary ``<System.Name>.CWF.Hop`` file. No Wannier90 run
and no modification of OpenMX are needed. Only **non-collinear** calculations (usually with spin-orbit coupling) are supported.

In the examples below the OpenMX ``System.Name`` is ``system``.

Files belonging to this model:

=====================================================  =================================================================
file                                                   purpose
=====================================================  =================================================================
``openmx_model.f90``                                   Fortran module ``openmx_model_mod`` (``model_type: "openmx"``)
``python_scripts/openmx_cwf.py``                       inspect ``.CWF.Hop``, generate the json model input, checks
``tests/openmx/test_openmx_model.f90``,                unit tests of the model
``tests/openmx/build_test.sh``
``tests/openmx/compare_outputs.py``                    python 3 comparison of linres outputs with reference outputs
``tests/files/Pt_omx``, ``tests/out_ref_openmx``       regression inputs and reference outputs
=====================================================  =================================================================

The file format, algorithms and tests are described in detail on the page
`OpenMX CWF model: code documentation <https://github.com/zeleznyj/linres/wiki/OpenMX_CWF_code>`__.

OpenMX results can also be used without Wannier functions, directly in the non-orthogonal PAO basis
(`openmx_pao model <https://github.com/zeleznyj/linres/wiki/OpenMX_PAO>`__):

.. list-table::
   :header-rows: 1

   * -
     - ``openmx`` (CWF)
     - ``openmx_pao``
   * - OpenMX output
     - ``.CWF.Hop`` (OpenMX 4.0, ``CWF.Calc on``)
     - ``.scfout`` (``HS.fileout on``, 3.9/4.0)
   * - spin
     - non-collinear only
     - collinear and non-collinear
   * - basis
     - orthogonal CWFs (energy window)
     - all PAOs, non-orthogonal
   * - velocity
     - f_type 0, 1, 2
     - full (position integrals), centres, dHdk
   * - R range
     - box of the size of ``scf.Kgrid``
     - true neighbour lists of the PAOs

Workflow
--------

1. **Run OpenMX** with the following settings:

   - ``scf.SpinPolarization NC`` and ``scf.SpinOrbit.Coupling on``.
   - An **odd** ``scf.Kgrid``. It also sets the size of the real-space box (R-box) of ``.CWF.Hop``, so a denser grid gives a
     better interpolation of the bands. Do not use an even grid (see `Placement of H(R)`_).
   - ``CWF.Calc on`` and ``CWF.Guiding.Orbitals AO``. The spin operator (needed for spin Hall effect, CISP and magnetic
     moments) is only available for AO guiding orbitals.
   - Useful for checks: ``CWF.Dis.vs.H on`` and ``Band.dispersion on`` (writes ``.Band`` and ``.CWF.Band``).
   - The CWF energy window must contain at least ``TNum_CWFs`` bands at every k-point (OpenMX stops otherwise).

   A dense ``scf.Kgrid`` does not require a new SCF: restart from a converged density (``scf.restart on``, new
   ``scf.Kgrid``, ``scf.maxIter 1``).

2. **Generate the model part of the input** with the python helper:

   ::

       python3 python_scripts/openmx_cwf.py json system.CWF.Hop --out system.out --f-type 2 > model.json

   This reads the Fermi level and atomic positions from the OpenMX output ``system.out`` and writes the ``model`` section,
   including one projection per atom. Then add a ``calculation`` section as for any other model.

3. **Check the CWF bands** against DFT before trusting the results (see `CWF quality`_), then run linres as usual:

   ::

       mpirun -n n_proc linres.x -i input.json > output

Input
-----

Example (one atom with 2 CWFs per guiding orbital; the values are placeholders):

::

    "model": {
      "model_type": "openmx",
      "openmx": {
        "hop_file": "system.CWF.Hop",
        "f_type": 2,
        "guiding": "AO",
        "fermi": -4.5,
        "positions": [[0.0, 0.0, 0.0]],
        "positions_unit": "ang"
      },
      "def_projections": [[1, 2, 3, 4, 5, 6, 7, 8]]
    }

The parameters must be present under an *openmx* keyword within the "model" section:

- **hop_file**: (Required) Path to the ``.CWF.Hop`` file.
- **f_type**: (Required) Defines how the velocity operator is calculated, with the same meaning as for the Wannier model:

    - 0: v = (1/ħ) dH/dk, without the Wannier centres.
    - 1: the Wannier centres are included in the phase of H(k).
    - 2: tight-binding velocity with the Wannier centres.

  f_type 1 and 2 give the same physical results. With one atom per unit cell all three options are identical.
- **positions**: (Required for f_type 1 and 2) Atomic positions, one row per atom, in the order of the OpenMX input.
  The centre of each CWF is taken as the position of the atom it belongs to.
- **positions_unit**: (default "ang") Unit of the positions: "ang" (Ångström), "a.u." (Bohr) or "frac" (fractional
  coordinates of the lattice vectors).
- **fermi**: (Optional) Fermi level in eV (``ChemP`` from the OpenMX output). If given, energies are shifted so that the
  Fermi level is at 0, and the ``fermi`` values in the ``calculation`` section are relative to it.
- **guiding**: (default "AO") The OpenMX guiding orbitals: "AO", "HO" or "MO". The spin operator is only built for "AO".
- **placement**: (default "box") Where each H(R) is placed in real space: "box" (as written by OpenMX) or "shortest" (at the
  shortest equivalent lattice vectors). See `Placement of H(R)`_.

In addition, in the "model" section:

- **def_projections**: (Optional) Lists of CWF indices (1-based) used for projections, normally one list per atom. Each list must
  contain both spin partners of each orbital (the code stops otherwise). ``openmx_cwf.py json`` generates them.
- **lattice_vectors** is not needed: the lattice vectors are read from the ``.CWF.Hop`` file.

Placement of H(R)
-----------------

``placement`` decides which lattice vector R each matrix H(R) of the ``.CWF.Hop`` file belongs to. It does not choose k-points: the
k-points of the linres calculation are set by ``calculation.nk``, and those of the OpenMX calculation by ``scf.Kgrid``.

**Why there is a choice.** OpenMX calculates H(R) from H(k) on the N1×N2×N3 grid ``scf.Kgrid``. On this grid the vectors R and
R + (N1·t1, N2·t2, N3·t3), with integer t, have the same phase exp(ik·R). They are *images* of each other, and the grid cannot
distinguish them. The file therefore contains one matrix for each set of images, and one of them has to be chosen to calculate H(k)
at other k-points.

**Options:**

- **"box"** (default): the OpenMX choice. Each component of R runs from −(N−1)/2 to (N−1)/2 in units of the lattice vectors, and
  every H(R) has weight 1. This is the Hamiltonian that OpenMX itself uses for ``.CWF.Band``.
- **"shortest"**: each H(R) is moved to its shortest image. If n images are equally short (within 1e-6 Å), each of them gets
  H(R)/n. This is the Wigner–Seitz construction, as in the ``_hr.dat`` file of Wannier90.

To use the shortest images, add the key to the *openmx* section. Without the key, "box" is used:

::

    "openmx": {
      "hop_file": "system.CWF.Hop",
      "f_type": 2,
      "placement": "shortest",
      ...
    }

**What changes:**

- At the k-points of the ``scf.Kgrid`` grid both options give the same H(k). They differ only between these points, so the
  difference is an interpolation error. It gets smaller with a denser ``scf.Kgrid``.
- For a cell with orthogonal lattice vectors and an odd grid, the box vectors already are the shortest ones and both options are identical.
- For non-orthogonal lattice vectors (primitive fcc, bcc, hexagonal, ...) the box is a skewed cell. Some matrix elements are then
  placed at a long R although a shorter image exists. For example, in the fcc Pt test with a 5×5×5 box, 20 of the 125 vectors
  are moved, and after splitting the equally short images there are 165 vectors.

**Which one to use:** keep "box" to stay consistent with OpenMX. "shortest" is worth trying for non-orthogonal lattice vectors: Wannier
Hamiltonians normally decay with distance, so short vectors usually interpolate better, and the result keeps the symmetry of the
lattice between the grid points. If the two options give clearly different results, ``scf.Kgrid`` is too coarse. Increase it
rather than relying on either option.

**Notes:**

- With "shortest" the output contains the line ``placement: shortest images ( ... R vectors)``. With "box" no such line is printed.
- The length is that of the lattice vector R. The positions of the atoms in the cell are not included (Wannier90 can include them with
  ``use_ws_distance``), so for several atoms per cell the distance between the two orbitals is not always the shortest one.
- Use an odd ``scf.Kgrid`` with both options. For an even N, OpenMX 4.0 fills only N−1 of the N values of R along that direction,
  so the Hamiltonian is incomplete and "shortest" cannot repair it. The warning about an even grid is printed only for "box".
- ``openmx_cwf.py`` (``eig``, ``check``, ...) always uses the OpenMX box.

Conventions
-----------

- H(k) = Σ_R exp(ik·R) H(R), with H(R)_ij = <w_i,0|H|w_j,R>. With the default placement "box" all weights are 1; for "shortest"
  see `Placement of H(R)`_.
- Units are converted with the constants of OpenMX (27.2113845 eV/Hartree, 0.529177249 Å/Bohr), so energies agree with
  the OpenMX outputs to machine precision.
- Spin: with AO guiding, the CWFs of each atom are ordered as [N orbitals spin-up, the same N orbitals spin-down] along the
  **global z axis** of OpenMX. The spin operator is built from Pauli matrices between these spin partners (no factor 1/2,
  as in the other models). This assumes that each CWF has a pure spin character, which is an approximation when spin-orbit
  coupling is present: OpenMX does not write the spinor content of the CWFs.
- The spin Hall calculation always uses the spin of the whole cell; projections are used by CISP and ``mag_moms.x``.

CWF quality
-----------

OpenMX CWFs have no frozen window, so they are not guaranteed to reproduce the DFT bands in the energy range of interest.
Always compare the CWF bands (``system.CWF.Band``) with the DFT bands (``system.Band``), for example in the window
[E_F−10, E_F+5] eV. Both files are written by OpenMX with ``Band.dispersion on``.

On the SCF k-grid the difference shows the quality of the CWF construction (energy window, guiding orbitals). Off the grid
it also contains the interpolation error, which decreases with a denser ``scf.Kgrid`` (larger R-box).

Python helper ``openmx_cwf.py``
-------------------------------

.. list-table::
   :header-rows: 1

   * - command
     - purpose
   * - ``info system.CWF.Hop``
     - header, CWFs per atom, lattice vectors, R-box, on-site energies, decay of max \|H(R)\| with \|R\|
   * - ``json system.CWF.Hop --out system.out [--f-type 2]``
     - writes the linres ``model`` section
   * - ``check system.CWF.Hop [--dis system.CWF.Dis_vs_H] [--out system.out]``
     - Hermiticity H(−R) = H(R)† and agreement with OpenMX's ``Dis_vs_H`` output
   * - ``eig system.CWF.Hop --k kx ky kz [--out system.out] [--hartree]``
     - eigenvalues at a fractional k-point
   * - ``truncate system.CWF.Hop new.CWF.Hop --ncell 5 5 5``
     - cut the R-box to a smaller centred box

The script can also be imported in python (``read_hop``, ``parse_out``, ``hk``, ``def_projections``, ``write_hop``).

Tests
-----

Unit tests (after building linres with FoBiS):

::

    tests/openmx/build_test.sh
    mpirun -np 2 tests/openmx/test_openmx_model.x -i input.json

These check the velocity against finite differences of H(k), Hellmann–Feynman traces, ``create_vk_dk``, the Pauli algebra
of the spin operator, and that the atom projections of the spin add up to the total.

Regression tests (a small model with a 5×5×5 R-box; SHE with both placements, conductivity, CISP and conductivity(ω)):

::

    cd tests && NPROC=4 ./run_tests.sh Pt_omx
    python3 openmx/compare_outputs.py test_run out_ref_openmx

``NPROC`` sets the number of MPI processes in ``run_tests.sh`` (default 6). ``compare_outputs.py`` prints the relative
difference per file (OK below 1e-6).

Performance
-----------

H(k) and dH/dk are computed in one matrix product over half of the R-box (using H(−R) = H(R)†), and the velocity reuses
the dH/dk computed by the preceding ``create_Hk`` call at the same k. The cost per k-point is limited by memory bandwidth
and is proportional to the size of the R-box.

Limitations
-----------

- Non-collinear calculations only (no collinear or non-spin-polarized ``.CWF.Hop``).
- The spin operator is only available for AO guiding orbitals and assumes pure-spin CWFs.
- CWF centres are approximated by the atomic positions (exact for one atom per cell).
- ``create_vk_dk`` (needed by the second-order Boltzmann formulas) is not implemented for f_type 2.
