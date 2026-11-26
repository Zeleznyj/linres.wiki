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
    - "cond": conductivity
    - "she" : spin conductivity.
    - "cisp" : current-induced spin-polarization
- **mode**: Specifies the type of calculation:
    - "response" (default): normal calculation, which evaluates a response, i.e. an integrated quantity
    - "k-resolved": outputs the result on a grid of k-points
    - "bands": Calculates the bands, either on a path or on a grid using in the same way as in k-resolved. 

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

- **gammas**: (Required) Gamma values for the Kubo formula. Acceptable format:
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
- **fermi**: (Required) Fermi values. Acceptable format:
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
  <https://bitbucket.org/zeleznyj/wannier-linear-response/wiki/Kubo>`__. 
  - Define either one formula

        ::

            "formulas": 1

  - Or a list of formulas

        ::

            "formulas": [1,2]



- **lattice_scale**: (default=1) A number by which all of the lattice vectors are scaled.
- **projections**: (default=0) A list of atoms on which the spin-matrix is projected. 0 means no projection is done. Used for CISP calculations. When used also *def_projections* key must be defined. Example:

    ::

        "projections": [0,1,2,3]



  In this example, orbitals 1-4 belong to atom 1, orbitals 5-8 to atom 2 and orbitals 9,10 to atom 3.

- **epsilon**: (Required for formula 1 calculation) Epsilon value to be used for delta function broadening in formula1 1.
- **k_resolved**: Input for printing out the k_resolved calculation. When 'mode': 'k_resolved this outputs the k-resolved response formula. When 'mode': 'bands' and 'bands.mode' = 'k_resolved' this outputs the bands. So far, there are two modes implemented. It is possible to print the result on a 2d k mesh (plane) or on a 3d mesh. The number of k-points is specified with the normal nk parameter. The possible parameters are:
    * **dimension**: 2 for 2d, 3 for 3d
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

- **model_type**: (Required) Defines whether Wannier Hamiltonian or a tight-binding Hamiltonian is used.
    - "wann": Uses Hamiltonian produced by Wannier90.
    - "fplo": Uses Hamiltonian produced by FPLO.
    - "tb" : Uses Hamiltonian produced by the tight-binding code.

- **lattice_vectors**: (Required in the wann mode, not used in the fplo mode.) The lattice vectors, given as an array of the three vectors:

    ::
        
        "lattice_vectors": 
                   [[-2.825806,   0.000000,   2.825806],
                    [ 0.000000,   2.825806,   2.825806],
                    [-2.825806,   2.825806,   0.000000]]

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

- **f_type**: (Required) A parameter, which defines how the Fourrier transformation is done.

- **s_type**: (Required) A parameter, which defines how the spin matrix is calculated. The following options are implemented.

    - "0": This assumes that the first half of the Wannier functions are the spin-up eigenstates of sigma_z and the second half are the spin-dn eigenstates. This is approximately true when using VASP to generate the initial projections.
    - "1": This is similar to the previous but it assumes that the wannier functions with odd number are spin-up eignestates and the ones with the even number are spin-dn eigenstates. This is approximately true when using Quantum Espresso.
    - "-1": This uses the full spin-matrix in the wannier basis. To generate this matrix, use the code avaiable here:

- **s_rot_angle**: (Default=0) Defines an angle by which the spin-matrix is rotated. This is useful if your initial Wannier projections were not eigenstates of sigma_z, but of a different spin matrix.
- **s_rot_axis**: (Default=[0,0,0]) Defines an axis along which the spin-matrix is rotated. 
- **centers**: (Required if f_type > 0): A list of wannier centers. This is used when f_type is > 0 to get correct velocity operator. Can be produced by python script *wann_pos.py* like so:

    ::

        python wann_pos.py wannier_prefix --print-pos --output-file output_file

    In this way the wannier centers are printed in an output file. Alternatively you can specify input file using input-file keyword and then the centers will be inserted directly in the input file. Note, however, that then the formating will be changed somewhat since the python script loads up the whole input file and then prints it again.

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

Bands.x input
--------------

The following keyword define the input for bands.x program. They must be present in the main input file under a *bands* keyword.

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

This includes also the bands.x input.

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
