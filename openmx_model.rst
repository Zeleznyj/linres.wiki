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

The first part of this page is the user guide. The file format and the code are described at the end, in `Implementation`_.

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
     better interpolation of the bands. Do not use an even grid: the Hamiltonian is then
     incomplete (see `Placement of H(R)`_).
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
  so the Hamiltonian is incomplete and "shortest" cannot repair it. linres prints a warning in this case.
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

The script can also be imported in python (``read_hop``, ``parse_out``, ``hk``, ``orbital_labels``, ``def_projections``,
``write_hop``). ``parse_out`` reads the Fermi level and the positions from the OpenMX output, and ``hk`` gives H(k) in eV at a
fractional k-point.

Tests
-----

Unit tests (after building linres with FoBiS):

::

    tests/openmx/build_test.sh
    mpirun -np 2 tests/openmx/test_openmx_model.x -i input.json

``input.json`` can be any linres input with an OpenMX model section. The test prints the eigenvalues at 4 fixed fractional
k-points and checks:

- ``create_vk`` against central finite differences of H(k) (f_type 0 and 1), and its Hermiticity;
- for any f_type, that the trace of v over each degenerate subspace equals the finite-difference derivative of the band energies;
- ``create_vk_dk`` against finite differences of v (f_type 0 and 1);
- the Pauli algebra σ_iσ_j = δ_ij + iε_ijkσ_k, and the Hermiticity of σ;
- that the sum of the projected σ equals the total (only if ``def_projections`` is given).

Checks against OpenMX: compare the eigenvalues with those of the OpenMX program ``analysis_cwf_noncol`` (``openmx_cwf.py eig`` or
the unit test), and H(R) with ``.CWF.Dis_vs_H`` (``openmx_cwf.py check --dis``).

Regression tests (a small model with a 5×5×5 R-box; SHE with both placements, conductivity, CISP and conductivity(ω)).
Because the box is cut, this model is not physical. It is only used to detect changes in the results:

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
- The spin operator is only available for AO guiding orbitals. It assumes that every CWF has a pure spin along the OpenMX z axis;
  the small spin mixing caused by spin-orbit coupling is ignored.
- MO guiding is not supported. In an MO file the ``Num_CWFs`` entries are groups of atoms and the counts can be odd; the code stops
  if a count is odd. If all the counts happen to be even, the file is read without an error, but the spin labels are meaningless.
- CWF centres are approximated by the atomic positions (exact for one atom per cell).
- ``create_vk_dk`` (needed by the second-order Boltzmann formulas) is not implemented for f_type 2.
- The name of the input file passed with ``-i`` can be at most 32 characters (a general linres limit).

Implementation
--------------

This part describes the file format and the code of ``openmx_model.f90``. It is not needed for running calculations.

The ``.CWF.Hop`` file
~~~~~~~~~~~~~~~~~~~~~

Binary, native endianness, written by OpenMX's ``Band_DFT_NonCol_CWF.c``. The four blocks follow
each other with nothing between them:

::

    int32       atomnum, SpinP_switch, N1, N2, N3, TNum_CWFs
    int32       Num_CWFs[atomnum]
    float64     tv[3][3]
    complex128  Hop[N1][N2][N3][TNum_CWFs*TNum_CWFs]


.. list-table::
   :header-rows: 1

   * - field
     - meaning
     - stored in
   * - ``atomnum``
     - atoms in the unit cell
     - ``n_atoms``
   * - ``SpinP_switch``
     - must be 3
     - checked only
   * - ``N1, N2, N3``
     - R-box size (= OpenMX ``scf.Kgrid``)
     - ``ncell``
   * - ``TNum_CWFs``
     - number of CWFs, spin included = matrix size
     - ``n_orb``
   * - ``Num_CWFs``
     - CWFs per atom (2 × guiding orbitals), in OpenMX atom order; must add up to ``TNum_CWFs``
     - ``num_cwfs``
   * - ``tv``
     - lattice vectors in Bohr, row ``i`` = a_i
     - ``latt_vecs`` (Å, column ``i`` = a_i)
   * - ``Hop``
     - H(R), one complex matrix per R, Hartree
     - ``Hr`` (eV)


How ``Hop`` is laid out:

- The matrices come in loop order ``n1`` (slowest), ``n2``, ``n3`` (fastest). Box index → lattice vector:
  ``R = (n1 − (N1−1)/2, n2 − (N2−1)/2, n3 − (N3−1)/2)``, using integer division as in C.
- Inside one matrix the storage is column-major: element (i, j) is at offset ``j*TNum_CWFs + i``. Read into a
  Fortran ``buf(n,n)``, this gives ``buf(i,j)`` directly.
- ``Hop(R)(i,j) = <w_i,0|H|w_j,R>``. linres uses ``H(k) = Σ_R exp(i k·R) H(R)``. With the default
  placement ``"box"`` all degeneracy weights are 1 (no Wigner–Seitz weights). With ``"shortest"``
  every R is moved to its shortest images first (see `Placement of H(R)`_).
- CWF order: atom by atom. Within an atom: N orbitals with spin ↑, then the same N orbitals with spin ↓.

Checks in ``read_hop``:

- The header values must be reasonable. If they are not (wrong endianness or format), the run stops.
- File size must be ``24 + 4·atomnum + 72 + 16·TNum_CWFs²·N1·N2·N3`` bytes. This catches a file
  that is cut short (OpenMX stopped, interrupted copy) and a file whose layout differs from the
  one above (e.g. a different OpenMX version).
- ``sum(Num_CWFs) == TNum_CWFs``.

Unit conversion uses OpenMX's own constants (``openmx_common.h``), which are private to the module:
``1 Ha = 27.2113845 eV`` and ``1 Bohr = 0.529177249 Å``. With them, energies match the OpenMX output
exactly. The CODATA values in ``constants.f90`` would give a mismatch of about 1e-7 relative.

Module ``openmx_model_mod``
~~~~~~~~~~~~~~~~~~~~~~~~~~~

``type, extends(gen_model) :: openmx_model`` implements the generic model interface.

Public procedures
^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1

   * - procedure
     - what it does
   * - ``init``
     - Calls ``read_openmx_input``. On rank 0 calls ``read_hop``, then ``bcast_data``. Converts positions to Å, calls ``setup_orbitals``, then ``place_shortest_images`` if ``placement`` is ``"shortest"``, builds Cartesian R, shifts E_F, calls ``build_half_box``. Rank 0 prints a summary.
   * - ``create_Hk(k, Hk)``
     - Full Hermitian H(k) in eV, with k Cartesian in 1/Å. Computes dH/dk in the same pass and caches both.
   * - ``create_vk(k, vk, ind)``
     - Velocity in Å/s for the selected ``f_type``. If ``ind`` is given, only that component is filled. Reuses the cached dH/dk when k is unchanged.
   * - ``create_vk_dk(k, vk_dk)``
     - ``(1/ħ²) ∂²H/∂k_i∂k_j``, used by the Boltzmann formulas. Implemented for f_type 0 and 1; stops for 2.
   * - ``create_smat(k, smat, atom)``
     - Pauli matrices σ_x, σ_y, σ_z (no ½) in the CWF basis. If ``atom`` is absent or 0: whole cell. If ``atom > 0``: restricted to projection number ``atom``.
   * - ``def_projs(projs)``
     - Stores ``model.def_projections``, after checking the index range and that spin partners are present.
   * - ``get_latt_vecs(latt_vecs)``
     - Lattice vectors in Å, stored as columns.


Private helpers
^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1

   * - helper
     - what it does
   * - ``read_openmx_input``
     - reads and validates the ``model.openmx.*`` keys
   * - ``read_hop``
     - reads and checks the binary file (rank 0 only)
   * - ``fatal(msg)``
     - prints the error and calls ``mpi_abort``, because the other ranks are waiting in a broadcast
   * - ``bcast_data``
     - sends the header, ``num_cwfs``, R list, lattice vectors and H(R) to all ranks
   * - ``setup_orbitals``
     - fills ``orb_atom``, ``orb_spin``, ``orb_partner`` and ``centers`` for every CWF
   * - ``place_shortest_images``
     - only for ``placement: "shortest"``: replaces ``rpts``, ``Hr`` and ``n_r`` by the shortest images with weights 1/n
   * - ``shortest_images``
     - the shortest vectors among R + N·t for one R
   * - ``find_partners``
     - index of −R for every R, with a lookup table; works for both placements
   * - ``build_half_box``
     - reduces the R-box using H(−R) = H(R)† and frees the full ``Hr``
   * - ``fourier_H0(k, nder, res)``
     - H(k) and its derivatives in one ZGEMM
   * - ``update_cache(k)``
     - calls ``fourier_H0`` with ``nder = 1`` unless k equals ``cache_k``


Main data members
^^^^^^^^^^^^^^^^^

.. list-table::
   :header-rows: 1

   * - member
     - content
   * - ``n_atoms``, ``n_orb``, ``ncell``, ``n_r``
     - sizes from the header (``n_r = N1·N2·N3``; larger after ``place_shortest_images``)
   * - ``num_cwfs(n_atoms)``
     - CWFs per atom
   * - ``rpts(3,n_r)``, ``rcart(3,n_r)``
     - R in lattice units and in Å
   * - ``Hr(n_r,n,n)``
     - full H(R) in eV; exists only during ``init``
   * - ``n_rh``, ``rcart_h``, ``Hh(n_rh,n,n)``
     - the half R-box that is actually used
   * - ``cache_k``, ``cache_H0``, ``cache_dH0``, ``cache_valid``
     - H0(k) and dH0/dk for the last k
   * - ``pos``, ``centers``, ``orb_atom``, ``orb_spin``, ``orb_partner``
     - positions and per-CWF labels
   * - ``projs``, ``projs_defined``
     - stored projections


Orbital labels (``setup_orbitals``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

For atom ``a`` with ``num_cwfs(a) = 2N``, the CWFs ``off+1 … off+N`` are labelled spin ↑ and ``off+N+1 … off+2N``
spin ↓. ``orb_partner`` links each CWF to the same orbital with the other spin (``o ± N``). An odd
``num_cwfs(a)`` stops the run. ``centers(:,o)`` is set to the position of the atom that owns CWF ``o``, or
to zero if no positions were given.

Spin operator and projections (``create_smat``, ``def_projs``)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``create_smat`` builds σ from the labels alone. It does not depend on k:

- σ_z: ``+1`` on ↑ CWFs, ``−1`` on ↓ CWFs (diagonal).
- σ_x: ``1`` between each ↑ CWF and its partner.
- σ_y: ``−i`` at (↑, ↓) and ``+i`` at (↓, ↑).

When a projection is selected, only rows and columns of CWFs in that list are filled; everything else is zero.
``def_projs`` requires each list to contain both partners, so that the σ_x and σ_y elements of an
orbital are never split between the list and the rest. With one list per atom, this holds automatically.

The spin operator is used by SHE (always the whole cell), CISP (per projection) and ``mag_moms.f90``
(per projection).

Fourier transform (``build_half_box``, ``fourier_H0``, cache)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**Half box.** ``build_half_box`` keeps R = 0 and, from each (R, −R) pair, the R whose first non-zero
component is positive. R vectors without a −R partner (only possible in an even box) are also kept. It stores

::

    Hh(r) = w_r · H(R_r),   w_r = ½ for R = 0 and for R without partner, otherwise 1
    X = Σ_r exp(i k·R_r) Hh(r),   H(k) = X + X†


Before freeing ``Hr``, it compares every kept pair and warns if ``max |H(−R) − H(R)†| > 1e-8 eV``.
This halves both the memory and the work per k-point.

**One ZGEMM.** ``fourier_H0`` builds a phase matrix ``P(n_rh, nc)``:

.. list-table::
   :header-rows: 1

   * - columns
     - factor
     - result
   * - 1
     - ``exp(i k·R)``
     - H0(k)
   * - 2–4 (``nder ≥ 1``)
     - ``i R_j exp(i k·R)``
     - ∂H0/∂k_x, y, z
   * - 5–10 (``nder = 2``)
     - ``−R_a R_b exp(i k·R)``
     - ∂²H0/∂k_a∂k_b, ab = xx, yy, zz, xy, xz, yz


``C = Hhᵀ · P`` (one ``zgemm`` over all n² matrix elements). Each column is then completed as ``C + C†``. This way H(R) is
read from memory once per k-point. That memory read is what limits the speed.

**Cache.** ``create_Hk`` calls ``update_cache`` (``nder = 1``). ``create_vk`` with the same k uses only
the cached values. ``create_vk_dk`` always calls ``fourier_H0`` with ``nder = 2``, without the cache.

Velocity (``f_type``)
^^^^^^^^^^^^^^^^^^^^^

The same conventions as ``wann_model.f90``. Here Δ = c_m − c_n is the difference of the orbital centres.

.. list-table::
   :header-rows: 1

   * - f_type
     - H(k) returned by ``create_Hk``
     - v(k) returned by ``create_vk``
   * - 0
     - ``H0``
     - ``(1/ħ) ∂H0/∂k``
   * - 1
     - ``exp(i k·Δ) H0_nm``
     - ``(1/ħ) exp(i k·Δ) (∂H0/∂k + iΔ H0)_nm``
   * - 2
     - ``H0``
     - ``(1/ħ) (∂H0/∂k + iΔ H0)_nm``


With one atom per cell, Δ = 0 and all three are identical.

Units and MPI
^^^^^^^^^^^^^

- k: Cartesian, 1/Å. Energy: eV. Velocity: Å/s (``hbar`` from ``constants.f90``). σ has no factor ½.
- Only rank 0 reads the file. After ``build_half_box`` every rank holds ``Hh``, about
  ``16 · n_orb² · n_r / 2`` bytes.

Integration into linres
~~~~~~~~~~~~~~~~~~~~~~~

- ``input.f90``: ``'openmx'`` is a valid ``model_type``.
- ``linres.f90``, ``mag_moms.f90``: ``use openmx_model_mod`` and an ``allocate(openmx_model::model)`` branch.
  ``mag_moms.f90`` gets the lattice vectors from ``model%get_latt_vecs``, so it works without
  ``model.lattice_vectors``.
- ``makefile``: ``openmx_model.o`` is in ``objects``. FoBiS finds the module automatically.
- ``tests/run_tests.sh``: ``Pt_omx`` section; ``NPROC`` sets the number of MPI processes (default 6).
