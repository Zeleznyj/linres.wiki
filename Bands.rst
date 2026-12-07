Bands calculation
~~~~~~~~~~~~~~~~~~

To calculate the bands specify 'calculation.mode': 'bands'. The calculation section must still contain the keys required for a response
calculation (*calc*, *nk*, *gammas*, *fermi*, *formulas*, and e.g. *epsilon* for formula 1), although they are not used for the bands.
There are three possibilities:

* Calculate the bands on a path. For this, specify:

    - **bands.n_kpts**: Number of k-points along each segment of the path.
    - **bands.kpts**: A list of k-points (in fractional coordinates of the reciprocal lattice vectors), which define the path along which
      the band structure is calculated. Write the coordinates as decimal numbers (0.0, not 0).

        Example:

            ::

              "bands" : {
                  "n_kpts" : 50,
                  "kpts" : [[0.0, 0.0, 0.0],
                            [0.0, 0.0, 0.5],
                            [0.5, 0.5, 0.0],
                            [0.5, 0.5, 0.5]]
              },

    The bands are written to the file *bands.dat*. Each line contains the index of the k-point, the distance along the path, the
    Cartesian coordinates of the k-point (1/Angstrom) and the energy (eV); the k-points are separated by blank lines. Each segment includes
    its starting point but not its end point.

    - **bands.print_hamiltonian**: (default false) If true, the Hamiltonian matrix H(k) is also written to *bands.dat* before the
      energies of each k-point (for non-orthogonal models such as openmx_pao this is H(k) in the non-orthogonal basis).

* Calculate the bands on a 2d grid in the k_z = 0 plane (the plane of the first two reciprocal lattice vectors): specify
  **bands.3d**: true and **bands.n_kpts**, the number of k-points along each direction. The result is written to *bands3d.dat* (two
  fractional k-coordinates and the energy on each line).

* Calculate the bands on a 2d or 3d grid using the k_resolved mode. For this specify 'bands.mode': 'k_resolved' and other parameters in
  'calculation.k_resolved', see the `Input page <https://github.com/zeleznyj/linres/wiki/Input>`__.
