Input format
=============

The input is given in json format and contains several sections.

Calculation parameters
-----------------------

All calculation parameters are grouped together in a section "calculation", like this:

::

    "calculation": {
        "calc": "cond",
        "nk": 100,
        ...
    }

The individual keywords are:

- **calc**: (Required) Defines quantity to be calculated.
    - "cond": conductivity. The response of the current, A = -e v.
    - "she" : spin conductivity (spin Hall effect). The response of the spin current {s, v}/2; the result is a rank-3 tensor (spin direction, current direction and electric-field direction).
    - "cisp" : current-induced spin-polarization. The response of the spin s, can be projected on atoms (see *projections*).
    - "ohe" : orbital Hall effect. The same as "she", with the orbital angular momentum L in place of the spin.
    - "oree" : orbital Rashba-Edelstein effect. The response of the orbital angular momentum L, i.e. the orbital analogue of "cisp".
    - "spectrum" : not a response. Calculates the spectral function sum_n (gamma/pi) / ((E_F - E_nk)^2 + gamma^2), with E_F the energy given in *fermi* (normalized by the number of bands, arbitrary units) for each Fermi level and gamma. Mainly useful in the k-resolved mode, where it gives a band structure broadened by gamma, e.g. for comparison with ARPES. The formula is not used, but some formula has to be specified.

  "ohe" and "oree" need the matrix of the orbital angular momentum. This is implemented for the "fplo", "openmx_pao" and "wann" models
  (for "wann", the orbital characters of the Wannier functions are needed, see *orbitals* below).

- **mode**: Specifies the type of calculation:
    - "response" (default): normal calculation, which evaluates a response, i.e. an integrated quantity
    - "k_resolved": outputs the result on a grid of k-points, see `here <https://github.com/zeleznyj/linres/wiki/k_resolved>`__.
    - "bands": Calculates the bands, either on a path or on a grid in the same way as in k_resolved, see `here <https://github.com/zeleznyj/linres/wiki/Bands>`__.

- **nk**: (Required) Number of k-points. Acceptable formats:
    - A number of k-points to be used for all three directions:

        ::

            "nk": 50

        or

        ::

            "nk": [50]

    - Numbers of k-points along all three directions:

        ::

            "nk" : [50,50,50]

- **gammas**: (Required) Gamma values for the Kubo formula, in eV. Acceptable format:
    - One gamma value:

        ::

           "gammas" : 0.1


    - A list of gamma values:

        ::

           "gammas" : [0.001,0.01,0.1]

    - Specify the minimum and maximum gamma value and the total number of gamma values:

        ::

            "gammas" : {
                "min": 0.001,
                "max": 0.1,
                "n": 5
            }
- **fermi**: (Required) Fermi levels, in eV. Acceptable format:
    - One Fermi level:

        ::

            "fermi": 0.5

    - A list of Fermi levels:

        ::

            "fermi": [0.2, 0.3, 0.4]

    - Define a central Fermi level, a range around this level and number of Fermi levels to be taken:

        ::

            "fermi": {
                "Ef": 0.5,
                "dE": 0.2,
                "n": 5
            },

        In this example, the Fermi levels [0.3,0.4,0.5,0.6,0.7] would be taken.  Note that if an even number of Fermi levels is requested, then the number of Fermi levels is increased by one so that Ef is in the list of Fermi levels.

- **formulas**: (Required) A list of formulas to be calculated. The formulas are specified by their label, as specified `here
  <https://github.com/zeleznyj/linres/wiki/Kubo>`__.

  - Define either one formula

        ::

            "formulas": 1

  - Or a list of formulas

        ::

            "formulas": [1,2]

- **projections**: (default=0) A list of atoms on which the spin-matrix is projected. 0 means no projection is done. Used for CISP calculations. When used also *def_projections* key must be defined (in the model section). Example:

    ::

        "projections": [0,1,2,3]

  With the *def_projections* example below, orbitals 1-4 belong to atom 1, orbitals 5-8 to atom 2 and orbitals 9,10 to atom 3.

- **epsilon**: (Required for formula 1) Epsilon value (in eV) to be used for delta function broadening in formula 1.
- **temperature**: (Required for formulas 3 and 21) The temperature in K, used in the Fermi-Dirac distribution.
- **omegas**: (Required for formulas 101-104) The frequencies hbar*omega (in eV) for the optical conductivity. Acceptable formats are as for *gammas*: one number, a list, or

    ::

        "omegas": {
            "min": 0.5,
            "max": 5.0,
            "n": 10
        }

  The frequencies must be positive.

- **axis**: (Optional) Defines a rotated Cartesian coordinate system in which the response tensor is calculated, by giving its x and z axes (y is z × x). The two vectors must be orthogonal; they are normalized by the code. All vector operators (velocity, spin, orbital momentum) and thus all indices of the result refer to the new axes. Example:

    ::

        "axis": {
            "x": [1, 1, 0],
            "z": [0, 0, 1]
        }

- **zero_cutoff**: (default=1000) A numerical threshold. Two energies E_n, E_m are treated as degenerate when \|E_n - E_m\| / \|E_n + E_m\| is smaller than *zero_cutoff* times the machine precision (about 2e-16), and such pairs are skipped in the formulas that contain 1/(E_n - E_m). It is also the smallest allowed hbar*omega (relative to the machine precision) in formulas 101 and 102. Normally it does not need to be changed.
- **adaptive**: (Optional, since version 0.7.0) Turns on adaptive integration: the *nk* grid is refined only in the parts of the Brillouin zone where it is needed. Without this key the uniform *nk* grid is used, as before. It is useful mainly for the interband formulas (11, 12, 101-104) with small gammas. For larger gammas, and for the Fermi surface formulas (1, 2, 3, 21-23), a uniform grid is the better choice. Example:

    ::

        "nk": 72,
        "adaptive": { "tol": 1e-3 }

  *nk* is then the starting grid. It must be even and at least 8 in all directions, and it still has to roughly resolve the bands. Two-dimensional grids such as [100,100,1] are therefore not supported. All the parameters are optional (use ``"adaptive": {}`` for the defaults):

    * **tol**: (default=1e-3) Relative tolerance. This is a statistical estimate, the true error can be several times larger.
    * **max_level**: (default=5) Maximum number of refinement levels, each of them halves the k-spacing. With 0 the uniform grid is used, but its difference from the *nk*/2 grid is also printed, which is a simple convergence check.
    * **max_kpts**: (default=30 times the number of points of the *nk* grid) Limit for the total number of k-points, -1 means no limit. A warning is printed if the tolerance was not reached because of this limit.
    * **formulas**: (default=the interband formulas) List of the formulas that control the refinement. The other formulas are evaluated on the same k-points.

  The estimated errors are printed in the output before the results. Adaptive integration is only used in the "response" mode.

- **k_resolved**: Input for printing out the k_resolved calculation. When 'mode': 'k_resolved' this outputs the k-resolved response formula. When 'mode': 'bands' and 'bands.mode' = 'k_resolved' this outputs the bands. So far, there are two modes implemented. It is possible to print the result on a 2d k mesh (plane) or on a 3d mesh. The number of k-points is specified with the normal nk parameter. The possible parameters are:
    * **dimension**: (default=3) 2 for 2d, 3 for 3d
    * **output_file**: (default='k_resolved') the name of the output file. Two files will be created one will have .out appended to the name, which contains the actual data in stream i/o format. The other ends with .spec, which contains some description of the data. By default, files k_resolved.out and k_resolved.spec are created.
    * **normal**: For 2d mode. The normal direction of the plane. 1 means 'x', 2 means 'y', 3 means 'z'.
    * **k_fixed**: For 2d mode. The value of k along the normal direction. For example, if the plane is xy (so that the normal is along z), then this value specifies the k_z value for the plane. This is in fractional coordinates with respect to the reciprocal lattice vectors.

    ::

        "k_resolved": {
            "output_file": "k_resolved",
            "dimension": 2,
            "normal": 2,
            "k_fixed": 0.25
        }


Model input
--------------

This section contains paramters that define the model:

    ::

        "model": {
            "model_type": "wann",
            "lattice_vectors":
                [[...
            ...
        }

- **model_type**: (Required) Defines which model (which type of Hamiltonian) is used.
    - "wann": Uses Hamiltonian produced by Wannier90.
    - "fplo": Uses Hamiltonian produced by FPLO.
    - "openmx": Uses the closest Wannier functions Hamiltonian produced by OpenMX, see below.
    - "openmx_pao": Uses the Hamiltonian and overlap of an OpenMX calculation in the non-orthogonal PAO basis, see `here <https://github.com/zeleznyj/linres/wiki/OpenMX_PAO>`__.
    - "tb" : Uses Hamiltonian produced by the tight-binding code, see `here <https://github.com/zeleznyj/linres/wiki/tb_model>`__.
    - "Rashba" : A model with parabolic bands and Rashba and Dresselhaus spin-orbit coupling, see `here <https://github.com/zeleznyj/linres/wiki/Rashba_model>`__.

- **lattice_vectors**: (Required for the "wann" model, unless a .nnkp file is present (see below), and for the "Rashba" model. Not used for "fplo", "openmx", "openmx_pao" and "tb", which take the lattice vectors from their own input files.) The lattice vectors, given as an array of the three vectors:

    ::

        "lattice_vectors":
                   [[-2.825806,   0.000000,   2.825806],
                    [ 0.000000,   2.825806,   2.825806],
                    [-2.825806,   2.825806,   0.000000]]

- **lattice_unit**: (default="ang") The unit of the lattice vectors: "ang" (Angstrom) or "a.u." (Bohr).

- **lattice_scale**: If specified, the lattice vectors are scaled by this number.

    ::

        "lattice_scale": 0.5

- **def_projections**: For each atom, a list of orbitals which correspond to the given atom. Example:

  ::

       "def_projections": [[1,2,3,4],
                           [5,6,7,8],
                           [9,10]]

Wannier input
~~~~~~~~~~~~~~

Input parameters, which are needed when the wannier90 mode is used. They must all be present under a *wann* keyword within the "model" section.

- **prefix**: (Required) The prefix defines the name of the Wannier Hamiltonian, i.e. the Hamiltonian is named *prefix_hr.dat*.

  If the file *prefix.nnkp* (written by wannier90) is present, the lattice vectors, the Wannier centers and the orbital characters of the
  Wannier functions are read from it, and the *lattice_vectors*, *centers* and *orbitals* keys are not needed.

- **f_type**: (Required) Defines how the Fourier transformation is done and how the velocity operator is calculated.

    - 0: H(k) = sum_R exp(ik·R) H(R) and the velocity is the k-derivative of H(k). This neglects the positions of the Wannier functions within the unit cell.
    - 1: The Fourier transformation includes the positions of the Wannier functions r_n: H_nm(k) = sum_R exp(ik·(R + r_m - r_n)) H_nm(R), and the velocity is its k-derivative. Requires *centers*.
    - 2: The standard Fourier transformation (as in 0), but the velocity includes the positions: v_nm(k) = (1/hbar) sum_R exp(ik·R) i(R + r_m - r_n) H_nm(R). Gives the same results as 1. Requires *centers*.
    - -1: The velocity is calculated from the commutator [H, x] in the Wannier basis, using the full position matrix, which is read from the file *xmat_wann.dat*.
    - -2: As -1, but only position matrix elements between Wannier functions at most 2 unit cells apart (in each direction) are included. Faster, and normally gives results very close to -1.
    - -3: As -1, but only the diagonal elements of the position matrix are included. Gives results very close to 1 and 2.
    - -4: As -1, but only position matrix elements within the first unit cell are included.

  The files *xmat_wann.dat* (for f_type < 0) and *smat_wann.dat* (for s_type = -1, see below) are written by two small programs in a fork
  of wannier90: `github.com/Zeleznyj/wannier90 <https://github.com/Zeleznyj/wannier90>`__, branch master, commit
  `fd0bab5 <https://github.com/Zeleznyj/wannier90/commit/fd0bab509e1368e33f864427dc3ef09599f82e56>`__ (based on wannier90 2.1). Compile
  them in the fork with ``make x_matrix`` and ``make s_matrix`` (after configuring wannier90 as usual), and run them in the directory of the
  wannier90 calculation:

  ::

      x_matrix.x seedname     # writes xmat_wann.dat, the position matrix (postw90 AA_R)
      s_matrix.x seedname     # writes smat_wann.dat, the spin matrix (postw90 SS_R)

  They use the postw90 routines and need the same files as postw90: *seedname.chk* and *seedname.mmn* for the position matrix,
  *seedname.spn* for the spin matrix. The matrices are written on the same R-vector list as *seedname_hr.dat*. Run linres in the same
  directory (the file names are fixed). This has not been used for a long time.

- **s_type**: (Required) A parameter, which defines how the spin matrix is calculated. The following options are implemented.

    - 0: This assumes that the first half of the Wannier functions are the spin-up eigenstates of sigma_z and the second half are the spin-dn eigenstates. This is approximately true when using VASP to generate the initial projections.
    - 1: This is similar to the previous but it assumes that the wannier functions with odd number are spin-up eignestates and the ones with the even number are spin-dn eigenstates. This is approximately true when using Quantum Espresso.
    - -1: This uses the full spin-matrix in the wannier basis, which is read from the file *smat_wann.dat* (see *f_type* above for how to produce it).

- **s_rot_angle**: (Default=0) Defines an angle by which the spin-matrix is rotated. This is useful if your initial Wannier projections were not eigenstates of sigma_z, but of a different spin matrix.
- **s_rot_axis**: (Default=[0,0,0]) Defines an axis along which the spin-matrix is rotated.
- **centers**: (Required if f_type > 0, unless a .nnkp file is present): A list of wannier centers. This is used when f_type is > 0 to get correct velocity operator. Can be produced by python script *wann_pos.py* like so:

    ::

        python wann_pos.py wannier_prefix --print-pos --output-file output_file

    In this way the wannier centers are printed in an output file. Alternatively you can specify input file using input-file keyword and then the centers will be inserted directly in the input file. Note, however, that then the formating will be changed somewhat since the python script loads up the whole input file and then prints it again.

- **centers_unit**: (default="ang") The unit of the *centers*: "ang" or "a.u.".
- **orbitals**: (Needed for "ohe" and "oree" if there is no .nnkp file) The orbital quantum number l of each group of Wannier functions,
  in the order of the Wannier functions, without spin. For example, [0, 1, 2] means one s, three p and five d Wannier functions per spin.
  The spin ordering is taken from *s_type*.

Example:

    ::

          "wann" : {
              "prefix" : "gaas",
              "f_type" : 2,
              "s_type" : 1,
              "s_rot_angle" : 0.5,
              "s_rot_axis": [0,0,1],
              "centers": [[-0.148198, -1.561101, -1.561101],
                          [-0.148198, -1.561101, -1.561101],
                          [-0.148198, 0.148198, 0.148198],
                          [-0.148198, 0.148198, 0.148198],
                          [1.561101, -1.561101, 0.148198],
                          [1.561101, -1.561101, 0.148198],
                          [1.561101, 0.148198, -1.561101],
                          [1.561101, 0.148198, -1.561101]]

          }


FPLO input
~~~~~~~~~~~

Input parameters, which are needed when the FPLO mode is used. They must all be present under a *fplo* keyword within the "model" section.

- **quantization_axis**: (default [0,0,1]) The quantization axis used by FPLO. This is not written in the +hamdata file and thus has to be specified
  separately.
- **hamiltonian_file**: The file that contains the Hamiltonian. Normally this is the +hamdata file.

OpenMX closest Wannier functions input
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The "openmx" model reads the file *System.CWF.Hop* written by OpenMX 4.0 for a non-collinear calculation with ``CWF.Calc on``. The
model section can be generated with ``python3 python_scripts/openmx_cwf.py json System.CWF.Hop --out System.out --f-type 2``. See
`here <https://github.com/zeleznyj/linres/wiki/openmx_model>`__ for the required OpenMX settings and a full description. The parameters are given under an *openmx* keyword within the
"model" section:

- **hop_file**: (Required) The *.CWF.Hop* file.
- **f_type**: (Required) How the velocity is calculated: 0 = k-derivative of H(k), 1 = centers included in the Fourier transformation, 2 = velocity with the centers (as f_type 0, 1, 2 of the Wannier model).
- **positions**: (Required for f_type 1 and 2) The atomic positions, one row per atom. The center of each closest Wannier function is taken as the position of its atom.
- **positions_unit**: (default="ang") "ang", "a.u." or "frac" (fractional coordinates).
- **fermi**: The Fermi level in eV. If given, the energies are shifted so that the Fermi level is zero.
- **guiding**: (default="AO") The guiding functions used by OpenMX: "AO", "HO" or "MO". The spin operator is only available for "AO".
- **placement**: (default="box") Where each H(R) is placed in real space: "box" = as written by OpenMX, "shortest" = at its shortest equivalent lattice vectors. See `here <https://github.com/zeleznyj/linres/wiki/openmx_model#placement-of-hr>`__.

The lattice vectors are taken from the *.CWF.Hop* file.

OpenMX PAO input
~~~~~~~~~~~~~~~~~

See `here <https://github.com/zeleznyj/linres/wiki/OpenMX_PAO>`__.

Rashba model input
~~~~~~~~~~~~~~~~~~~

See `here <https://github.com/zeleznyj/linres/wiki/Rashba_model>`__.

Bands input
--------------

The input for the bands calculation (``"mode": "bands"``) is given under a *bands* keyword in the main input file, see
`here <https://github.com/zeleznyj/linres/wiki/Bands>`__.


Example of the input file for the FPLO mode
---------------------------------------------

::

    {
      "calculation" : {
          "calc" : "cisp",
          "nk" : 100,
          "gammas" : [0.1, 0.5],
          "fermi": [-0.5, -1.0, -1.5],
          "formulas" : [1,2],
          "epsilon" : 0.01,
          "projections" : [0,1,2]
      },
    "model": {
        "model_type": "fplo",
        "fplo": {
          "quantization_axis": [ 0, 0, 1 ],
          "hamiltonian_file": "+hamdata"
        }

    }




Example of the input file for the wannier mode
------------------------------------------------

This includes also the input for a bands calculation (which is only used with ``"mode": "bands"``).

::

    {
      "calculation" : {
          "calc" : "cisp",
          "nk" : 100,
          "gammas" : [0.1, 0.5],
          "fermi": [-0.5, -1.0, -1.5],
          "formulas" : [1,2],
          "epsilon" : 0.01,
          "projections" : [0,1,2]
      },

      "bands" : {
          "n_kpts" : 50,
          "kpts" : [[0.0, 0.0, 0.0],
                    [0.0, 0.0, 0.5],
                    [0.5, 0.5, 0.0],
                    [0.5, 0.5, 0.5]]
      },

      "model" : {
          "lattice_vectors" : [[ 0.0, 5.338476303106892, 5.338476303106892],
                                [ 5.338476303106892, 0.0, 5.338476303106892],
                                [ 5.338476303106892, 5.338476303106892, 0.0]],
          "lattice_scale" : 0.52918,
          "def_projections" : [[1,2,3,4,5,6,7,8],
                               [9,10,11,12,13,14,15,16]],
          "model_type" : "wann",
          "wann" : {
              "prefix" : "wannier90",
              "f_type" : 2,
              "s_type" : 1,
              "centers" :
                  [[0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.000000000000000E+000,        0.000000000000000E+000,        0.000000000000000E+000],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001],
                   [0.141250744503905E+001,        0.141250744503905E+001,        0.141250744503905E+001]]
          }
      }
    }
