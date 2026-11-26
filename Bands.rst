Bands calculation
~~~~~~~~~~~~~~~~~~

To calculate the bands specify 'calculation.mode': 'bands'. There are two possibilities:

* Calculate the bands on a path. For this, specify: 

    - **bands.n_kpts**: Number of k-points along each path.
    - **bands.kpts"**: A list of k-points, which define the path along which the band structure is calculated.

        Example:

            ::
                
              "bands" : {
                  "n_kpts" : 50,
                  "kpts" : [[0.0, 0.0, 0.0],
                            [0.0, 0.0, 0.5],
                            [0.5, 0.5, 0.0],
                            [0.5, 0.5, 0.5]]
              },


* Calculate the bands on a 2d or 3d grid using the k_resolved mode. For this specify 'bands.mode': 'k_resolved' and other parameters in
  'calculation.k_resolved'.

